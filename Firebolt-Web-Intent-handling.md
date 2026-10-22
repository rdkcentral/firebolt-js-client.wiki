## Handling application intents across lifecycle transitions

Applications may receive navigation or action requests while they are running. When the application can also be frozen, intent handling must account for periods where JavaScript execution is suspended.

For applications using Firebolt Actions, two mechanisms are available:

- `Actions.intent()` retrieves the current intent and its associated `intentId`.
- `Actions.onIntent()` asynchronously notifies the application when a new intent is delivered while the application is running.

The application should use both mechanisms.

> [!IMPORTANT]
> An application must request `Actions.intent()`:
>
> 1. during initial application startup; and
> 2. whenever the page resumes from the `frozen` state.
>
> `Actions.onIntent()` should remain registered to handle intents delivered asynchronously while the application is running.

### Why both mechanisms are required

When the application is actively executing JavaScript, an incoming intent can be handled through `Actions.onIntent()`.

```text
Application Running
        │
        │ Actions.onIntent()
        ▼
   Receive Intent
        │
        ▼
   Process Intent
```

A frozen page is different.

While the page is frozen, JavaScript execution is suspended. The application must therefore not depend exclusively on an asynchronous callback being processed during that period.

When execution resumes, the application requests the current intent using `Actions.intent()`.

```text
                    ┌─────────────────┐
                    │   Application   │
                    │     Running     │
                    └────────┬────────┘
                             │
                             │ freeze
                             ▼
                    ┌─────────────────┐
                    │     Frozen      │
                    │                 │
                    │ JavaScript      │
                    │ suspended       │
                    └────────┬────────┘
                             │
                             │ resume
                             ▼
                    ┌─────────────────┐
                    │ Actions.intent()│
                    └────────┬────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │ Process current │
                    │ intent if new   │
                    └─────────────────┘
```

This gives the application two complementary intent-delivery paths:

```text
Initial Load
     │
     ▼
Actions.intent()
     │
     ▼
Process current intent
     │
     ├─────────────────────────────┐
     │                             │
     │ Actions.onIntent()          │ freeze
     ▼                             ▼
Process new intent              Frozen
                                   │
                                   │ resume
                                   ▼
                              Actions.intent()
                                   │
                                   ▼
                              Process intent
                              if not already
                              processed
```

## Request the intent during initial load

The application should register its asynchronous intent listener early during initialization and then request the current intent.

```ts
async function initializeApplication(): Promise<void> {
  registerIntentListener();

  const currentIntent = await Actions.intent();

  handleIntent(currentIntent);
}
```

Registering the listener before requesting the current intent reduces the window in which intent delivery and initial intent retrieval could overlap.

The application must still tolerate the same intent being observed through both paths.

## Listen for asynchronous intents

While the application is executing normally, use `Actions.onIntent()` to receive newly delivered intents.

```ts
function registerIntentListener(): void {
  Actions.onIntent((intent) => {
    handleIntent(intent);
  });
}
```

The exact subscription lifecycle should follow the Firebolt SDK API being used by the application.

The important application behavior is:

```text
Actions.onIntent()
       │
       ▼
Check intentId
       │
       ├── already processed ──► Ignore
       │
       └── new ────────────────► Process
```

## Request the current intent after resume

When the page resumes from the frozen state, the application should request the current intent again.

```ts
document.addEventListener('resume', async () => {
  restoreTransientResources();
  reopenRequiredConnections();
  refreshExpiringData();

  await refreshIntent();
});
```

The intent refresh can be implemented as:

```ts
async function refreshIntent(): Promise<void> {
  const currentIntent = await Actions.intent();

  handleIntent(currentIntent);
}
```

This should specifically be associated with recovery from `frozen`.

It is not necessary to request the current intent for every `visibilitychange` unless the application's lifecycle requirements define that behavior.

```text
visibilitychange -> visible
        │
        └── Do not automatically request intent

resume from frozen
        │
        └── Request Actions.intent()
```

This keeps ordinary visibility transitions separate from recovery after JavaScript execution has been suspended.

## Deduplicate intents using intentId

Because an intent may potentially be observed through both `Actions.intent()` and `Actions.onIntent()`, intent processing must be idempotent.

The `intentId` provides the application with an identifier that can be used to determine whether the intent has already been processed.

```ts
let lastProcessedIntentId: string | undefined;

function handleIntent(
  receivedIntent: {
    intentId: string;
    intent: unknown;
  },
): void {
  if (
    receivedIntent.intentId ===
    lastProcessedIntentId
  ) {
    return;
  }

  lastProcessedIntentId =
    receivedIntent.intentId;

  processIntent(receivedIntent.intent);
}
```

For applications that need stronger protection against duplicate processing, keep a bounded collection of recently processed intent IDs rather than only the most recent ID.

```ts
const processedIntentIds = new Set<string>();

function handleIntent(
  receivedIntent: {
    intentId: string;
    intent: unknown;
  },
): void {
  if (
    processedIntentIds.has(
      receivedIntent.intentId,
    )
  ) {
    return;
  }

  processedIntentIds.add(
    receivedIntent.intentId,
  );

  processIntent(receivedIntent.intent);
}
```



## Avoid concurrent intent processing

The application should also consider that `Actions.intent()` and `Actions.onIntent()` are independent asynchronous paths.

For example:

```text
resume
  │
  └── Actions.intent() ─────────────┐
                                    │
Actions.onIntent() ─────────────────┤
                                    ▼
                              Intent Handler
```

Both paths should converge on the same intent-processing function.

```ts
type ReceivedIntent = {
  intentId: string;
  intent: unknown;
};

const processedIntentIds = new Set<string>();

async function handleIntent(
  receivedIntent: ReceivedIntent,
): Promise<void> {
  if (
    processedIntentIds.has(
      receivedIntent.intentId,
    )
  ) {
    return;
  }

  processedIntentIds.add(
    receivedIntent.intentId,
  );

  await processIntent(
    receivedIntent.intent,
  );
}
```

If intent processing changes application navigation or other shared state, processing should be serialized so that two intents cannot mutate that state concurrently.

```ts
let intentProcessing =
  Promise.resolve();

function enqueueIntent(
  receivedIntent: ReceivedIntent,
): void {
  intentProcessing =
    intentProcessing
      .then(() =>
        handleIntent(receivedIntent),
      )
      .catch((error) => {
        console.error(
          'Intent processing failed',
          error,
        );
      });
}
```

Both intent sources then use the same queue.

```ts
Actions.onIntent((intent) => {
  enqueueIntent(intent);
});
```

And:

```ts
async function refreshIntent(): Promise<void> {
  const currentIntent = await Actions.intent();

  enqueueIntent(currentIntent);
}
```

## Integrating intents with the lifecycle manager

Intent recovery should be part of the application's resume processing rather than implemented as an unrelated lifecycle listener.

```ts
export const applicationResources: ApplicationResources = {
  persistState() {
    navigationState.persist();
    playbackState.persist();
  },

  stopInvisibleWork() {
    renderer.stop();
    polling.stop();
    animations.pause();
  },

  resumeVisibleWork() {
    renderer.start();
    polling.start();
    animations.resume();
  },

  prepareForFreeze() {
    renderer.stop();
    polling.stop();
    connections.closeNonessential();
    storage.close();
    resourceCache.clearTransient();
  },

  releaseTransientResources() {
    images.releaseOffscreen();
    renderer.releaseTransientResources();
    resourceCache.clearTransient();
  },

  restoreTransientResources() {
    storage.open();
    renderer.restoreTransientResources();
    connections.openRequired();
  },

  async validateState() {
    authentication.refreshIfRequired();
    content.refreshIfStale();

    await refreshIntent();
  },
};
```

The resulting lifecycle becomes:

```text
Application Load
      │
      ├── Register Actions.onIntent()
      │
      └── Actions.intent()
               │
               ▼
          Process Intent


Application Running
      │
      └── Actions.onIntent()
               │
               ▼
          Process Intent


Application Frozen
      │
      │ resume
      ▼
Restore Resources
      │
      ▼
Validate State
      │
      ▼
Actions.intent()
      │
      ▼
Check intentId
      │
      ▼
Process if New
```

## Intent handling requirements

A lifecycle-aware application using Firebolt Actions should:

1. Register `Actions.onIntent()` during application initialization.
2. Request the current intent using `Actions.intent()` during initial startup.
3. Route synchronous retrieval and asynchronous delivery through the same intent handler.
4. Track `intentId` to avoid processing the same intent more than once.
5. Continue listening to `Actions.onIntent()` while the application is running.
6. Treat the frozen state as a period in which JavaScript execution cannot be relied upon.
7. Request `Actions.intent()` after the page resumes from `frozen`.
8. Revalidate the intent before returning to normal application operation.
9. Keep intent processing idempotent.
10. Serialize intent processing when multiple intents could otherwise update shared application state concurrently.
11. Keep any intent-ID history bounded to avoid unbounded memory growth.
12. Do not depend exclusively on `Actions.onIntent()` for recovering intent state after a frozen period.

> [!IMPORTANT]
> `Actions.onIntent()` handles asynchronous intent delivery while the application is executing.
>
> `Actions.intent()` establishes the current intent state during startup and again after execution resumes from `frozen`.
>
> Applications should use `intentId` to ensure these two delivery paths do not cause the same intent to be processed more than once.