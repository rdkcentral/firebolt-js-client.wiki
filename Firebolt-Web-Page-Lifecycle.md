---
title: Page Lifecycle and Resource Management
description: Guidance for writing web applications that respond to page lifecycle transitions and manage resources while inactive.
outline: deep
---

# Page Lifecycle and Resource Management

Web applications must not assume that a page will remain continuously active after it has loaded.

A user agent may hide, freeze, discard, or terminate a page as the page moves away from active use or system resources become constrained. Applications should respond to observable lifecycle transitions by:

- stopping work that is no longer required;
- persisting the state required to restore the application;
- releasing transient resources that can be recreated;
- resuming safely when the page becomes active again;
- tolerating termination or discard without receiving a final callback.

> [!IMPORTANT]
> Do not rely on the `unload` event to save application state or release resources.
>
> Treat the transition to `hidden` as an important lifecycle boundary because it may be the last state change the application can reliably observe.

## Page lifecycle states

The Page Lifecycle model describes the following application states.

### Active

The page is visible and has input focus.

While active, the application may:

- accept user input;
- update the visible interface;
- run animations;
- render frames;
- perform work required for the current user experience.

Applications should still avoid unnecessary main-thread work that could delay user input or rendering.

### Passive

The page is visible but does not have input focus.

While passive, the application should:

- keep the visible interface current;
- continue required rendering;
- reduce or defer nonessential work;
- persist unsaved application state when appropriate.

### Hidden

The page is not visible to the user.

A page can become hidden when the user navigates away, switches applications, changes tabs, minimizes the browser, or otherwise removes the page from view.

When entering the hidden state, the application should:

- persist recoverable application state;
- stop rendering work that cannot be seen;
- cancel animation frame callbacks;
- pause nonessential animations;
- stop unnecessary timers and polling;
- reduce network activity;
- release transient resources where practical.

The application must not assume that it will receive another lifecycle event after becoming hidden.

### Frozen

The browser has suspended freezable tasks associated with the page.

While frozen:

- JavaScript timers may not run;
- network callbacks may not execute;
- queued tasks may remain suspended;
- the page may later be resumed;
- the page may be discarded without receiving another callback.

Before or while entering the frozen state, the application should:

- persist state required for recovery;
- stop network polling;
- close nonessential connections;
- release Web Locks;
- close resources that could prevent safe suspension;
- release large transient resources that can be recreated.

### Discarded

The user agent has removed the page from memory to reclaim resources.

No JavaScript runs when a page is discarded. The application does not receive a discard event in which it can perform cleanup.

If the user returns to the page, the browser reloads it. Where supported, the new page can inspect `document.wasDiscarded` to determine whether the previous page instance was discarded.

Applications must prepare for discard during an earlier observable state, such as `hidden` or `frozen`.

### Terminated

The page has begun unloading and is being removed from memory.

No new work should be started while the page is terminating. In-progress work may not finish.

Applications must not depend on the transition to `terminated` for critical state persistence or resource cleanup.

## State transition overview

```text
                   focus
             ┌──────────────┐
             │              ▼
        ┌──────────┐   ┌──────────┐
        │ Passive  │   │  Active  │
        └────┬─────┘   └────┬─────┘
             ▲              │
             └──── blur ────┘
             │
             │ visibilitychange
             ▼
        ┌──────────┐
        │  Hidden  │
        └────┬─────┘
             │
             │ freeze
             ▼
        ┌──────────┐
        │  Frozen  │
        └────┬─────┘
             │
             │ may occur without
             │ another callback
             ▼
        ┌───────────┐
        │ Discarded │
        └───────────┘
```

A hidden page may also transition to the terminated state through `pagehide`.

## Lifecycle events

Applications should observe the following browser events:

| Event | Purpose |
| --- | --- |
| `focus` | Detect when the page receives input focus. |
| `blur` | Detect when the page loses input focus. |
| `visibilitychange` | Detect transitions between visible and hidden states. |
| `freeze` | Detect when the page is being frozen, where supported. |
| `resume` | Detect when a frozen page resumes, where supported. |
| `pagehide` | Detect navigation away from the page or entry into the back-forward cache. |
| `pageshow` | Detect initial display or restoration from the back-forward cache. |

> [!NOTE]
> Browser support for `freeze`, `resume`, and `document.wasDiscarded` varies.
>
> Applications must use feature detection and must continue to support the portable `visibilitychange`, `pagehide`, and `pageshow` events.

## Determining the current state

The active, passive, and hidden states can be derived from `document.visibilityState` and `document.hasFocus()`.

```ts
export type PageState =
  | 'active'
  | 'passive'
  | 'hidden'
  | 'frozen'
  | 'terminated';

export function getPageState(): PageState {
  if (document.visibilityState === 'hidden') {
    return 'hidden';
  }

  if (document.hasFocus()) {
    return 'active';
  }

  return 'passive';
}
```

The frozen and terminated states cannot be determined by querying the document after the transition. They must be observed while processing the corresponding lifecycle event.

## Registering lifecycle listeners

Lifecycle event listeners should be registered when the application initializes.

Use capture-phase listeners because page lifecycle events do not all have the same target and some of them do not bubble.

```ts
const listenerOptions: AddEventListenerOptions = {
  capture: true,
};

function handleObservableStateChange(): void {
  transitionTo(getPageState());
}

window.addEventListener(
  'focus',
  handleObservableStateChange,
  listenerOptions,
);

window.addEventListener(
  'blur',
  handleObservableStateChange,
  listenerOptions,
);

document.addEventListener(
  'visibilitychange',
  handleObservableStateChange,
  listenerOptions,
);

window.addEventListener(
  'pageshow',
  handleObservableStateChange,
  listenerOptions,
);

document.addEventListener(
  'freeze',
  () => transitionTo('frozen'),
  listenerOptions,
);

document.addEventListener(
  'resume',
  () => transitionTo(getPageState()),
  listenerOptions,
);

window.addEventListener(
  'pagehide',
  (event: PageTransitionEvent) => {
    transitionTo(
      event.persisted ? 'frozen' : 'terminated',
    );
  },
  listenerOptions,
);
```

## Handling lifecycle transitions

Lifecycle handling should be centralized rather than distributed across unrelated application components.

```ts
let currentState: PageState = getPageState();

function transitionTo(nextState: PageState): void {
  if (nextState === currentState) {
    return;
  }

  const previousState = currentState;
  currentState = nextState;

  console.info(
    `Page lifecycle: ${previousState} -> ${nextState}`,
  );

  handleLifecycleChange(previousState, nextState);
}
```

The transition handler should delegate application-specific work to a resource manager.

```ts
function handleLifecycleChange(
  previousState: PageState,
  nextState: PageState,
): void {
  switch (nextState) {
    case 'active':
      applicationResources.activate(previousState);
      break;

    case 'passive':
      applicationResources.reduceNonEssentialWork();
      break;

    case 'hidden':
      applicationResources.persistState();
      applicationResources.stopInvisibleWork();
      applicationResources.releaseTransientResources();
      break;

    case 'frozen':
      applicationResources.persistState();
      applicationResources.prepareForFreeze();
      break;

    case 'terminated':
      // Do not start asynchronous or critical cleanup here.
      break;
  }
}
```

Lifecycle operations should be idempotent. Calling an operation more than once must not register duplicate listeners, create duplicate connections, or attempt to release an already released resource.

## Handling the hidden state

The transition to `hidden` is an important resource-management boundary.

```ts
document.addEventListener('visibilitychange', () => {
  if (document.visibilityState === 'hidden') {
    persistApplicationState();
    stopRendering();
    stopPolling();
    pauseAnimations();
    releaseTransientResources();
  } else {
    restoreTransientResources();
    resumeRendering();
  }
});
```

When entering the hidden state, the application should perform only short, bounded operations.

Do not begin expensive asynchronous work with the expectation that it will finish after the page becomes hidden.

### Stop rendering

An application must not continue an unrestricted `requestAnimationFrame` loop while its interface is not visible.

```ts
let animationFrameId: number | undefined;

function renderFrame(): void {
  render();

  animationFrameId = requestAnimationFrame(renderFrame);
}

export function startRendering(): void {
  if (animationFrameId !== undefined) {
    return;
  }

  animationFrameId = requestAnimationFrame(renderFrame);
}

export function stopRendering(): void {
  if (animationFrameId === undefined) {
    return;
  }

  cancelAnimationFrame(animationFrameId);
  animationFrameId = undefined;
}
```

### Stop timers and polling

```ts
let pollingTimer: number | undefined;

export function startPolling(): void {
  if (pollingTimer !== undefined) {
    return;
  }

  pollingTimer = window.setInterval(() => {
    refreshApplicationData();
  }, 30_000);
}

export function stopPolling(): void {
  if (pollingTimer === undefined) {
    return;
  }

  clearInterval(pollingTimer);
  pollingTimer = undefined;
}
```

The polling interval shown above is an example, not a required interval. Applications should choose intervals appropriate for their functionality and stop nonessential polling while hidden or frozen.

### Abort obsolete requests

```ts
let requestController: AbortController | undefined;

export async function loadData(): Promise<void> {
  requestController?.abort();

  requestController = new AbortController();

  try {
    const response = await fetch('/api/content', {
      signal: requestController.signal,
    });

    const data = await response.json();
    updateApplication(data);
  } catch (error) {
    if (
      error instanceof DOMException &&
      error.name === 'AbortError'
    ) {
      return;
    }

    throw error;
  } finally {
    requestController = undefined;
  }
}

export function abortPendingRequests(): void {
  requestController?.abort();
  requestController = undefined;
}
```

## Handling the frozen state

The application should assume that no subsequent application code will run until the page is resumed or reloaded.

```ts
document.addEventListener('freeze', () => {
  persistApplicationState();

  stopRendering();
  stopTimers();
  stopPolling();

  closeWebSockets();
  closeBroadcastChannels();
  closeDatabaseConnections();

  releaseWebLocks();
  releaseTransientResources();
});
```

Resources that should be considered for release include:

- active polling operations;
- nonessential WebSocket connections;
- WebRTC connections;
- `BroadcastChannel` connections;
- IndexedDB connections;
- Web Locks;
- application workers that are no longer required;
- temporary caches;
- large in-memory data structures;
- disposable Canvas or WebGL resources.

Applications should decide which resources are safe to release based on whether they can be reconstructed after resume.

## Resuming the application

When a frozen page resumes, the application must recreate the resources it released.

```ts
document.addEventListener('resume', () => {
  restoreTransientResources();
  reopenRequiredConnections();
  refreshExpiringData();
});
```

The application should not assume that data retained before freezing remains current.

After resuming, consider refreshing:

- authentication state;
- authorization state;
- content metadata;
- network status;
- time-sensitive UI state;
- expired cache entries;
- remote session state.

Restoration methods should also be idempotent.

```ts
let socket: WebSocket | undefined;

export function openRequiredConnection(): void {
  if (
    socket &&
    (
      socket.readyState === WebSocket.OPEN ||
      socket.readyState === WebSocket.CONNECTING
    )
  ) {
    return;
  }

  socket = new WebSocket('wss://example.invalid/events');
}

export function closeRequiredConnection(): void {
  socket?.close();
  socket = undefined;
}
```

Replace the example endpoint with the application's actual service endpoint.

## Handling page hide and page show

The `pagehide` event identifies whether the page may be stored in the back-forward cache.

```ts
window.addEventListener(
  'pagehide',
  (event: PageTransitionEvent) => {
    persistApplicationState();

    if (event.persisted) {
      prepareForFreeze();
      return;
    }

    stopApplicationWork();
  },
);
```

If `event.persisted` is `true`, the page may be entering the back-forward cache. Its in-memory state can later be restored.

Use `pageshow` to restore or validate application state.

```ts
window.addEventListener(
  'pageshow',
  (event: PageTransitionEvent) => {
    if (event.persisted) {
      restoreTransientResources();
      validateApplicationState();
    }

    resumeVisibleWork();
  },
);
```

Applications should not assume that network connections, credentials, cached content, or time-sensitive data remain valid after restoration.

## Preparing for discard

A discarded page cannot run cleanup code.

Do not attempt to register a discard handler:

```ts
// Incorrect: there is no "discard" event for final cleanup.
document.addEventListener('discard', cleanup);
```

Instead:

1. Persist logical state while the page is hidden or frozen.
2. Release resources before the user agent needs to reclaim them.
3. Restore the application on the next load.

Where supported, inspect `document.wasDiscarded` during startup.

```ts
function wasPreviouslyDiscarded(): boolean {
  return (
    'wasDiscarded' in document &&
    document.wasDiscarded === true
  );
}

if (wasPreviouslyDiscarded()) {
  restorePersistedApplicationState();
}
```

> [!TIP]
> Prepare for discard while the application can still execute code. Recover from discard during the next page load.

## Persisting application state

Persist compact logical state rather than runtime objects.

```ts
interface RestorableApplicationState {
  route: string;
  focusedItemId?: string;
  selectedContentId?: string;
  playbackPositionSeconds?: number;
  savedAt: number;
}

const STATE_KEY = 'application-state';

export function persistApplicationState(
  state: RestorableApplicationState,
): void {
  sessionStorage.setItem(
    STATE_KEY,
    JSON.stringify(state),
  );
}

export function restoreApplicationState():
  RestorableApplicationState | undefined {
  const serializedState = sessionStorage.getItem(STATE_KEY);

  if (!serializedState) {
    return undefined;
  }

  try {
    return JSON.parse(
      serializedState,
    ) as RestorableApplicationState;
  } catch {
    sessionStorage.removeItem(STATE_KEY);
    return undefined;
  }
}
```

Good candidates for persistence include:

- the current route;
- navigation position;
- the currently focused item;
- content identifiers;
- playback position;
- unsaved user-entered state;
- information needed to reconstruct the visible view.

Do not attempt to persist:

- DOM elements;
- framework component instances;
- `WebSocket` objects;
- `Worker` instances;
- media elements;
- Canvas rendering contexts;
- WebGL contexts;
- WebGL textures or buffers;
- active database transactions;
- event objects;
- closures.

These are runtime resources and should be recreated from logical state.

## Releasing memory

Lifecycle event handling does not itself release memory. The application must remove references to objects that are no longer required.

### Remove event listeners

```ts
class ContentView {
  private readonly onKeyDown = (
    event: KeyboardEvent,
  ): void => {
    this.handleKey(event);
  };

  mount(): void {
    window.addEventListener(
      'keydown',
      this.onKeyDown,
    );
  }

  unmount(): void {
    window.removeEventListener(
      'keydown',
      this.onKeyDown,
    );
  }

  private handleKey(event: KeyboardEvent): void {
    // Handle input.
  }
}
```

### Remove discarded DOM

```ts
export function destroyView(
  view: HTMLElement,
): void {
  view.replaceChildren();
  view.remove();
}
```

Removing a DOM element is not sufficient if JavaScript still retains references to that element.

```ts
let currentView: HTMLElement | undefined;

export function destroyCurrentView(): void {
  currentView?.replaceChildren();
  currentView?.remove();
  currentView = undefined;
}
```

### Bound in-memory caches

```ts
class BoundedCache<Key, Value> {
  private readonly values = new Map<Key, Value>();

  constructor(
    private readonly maximumEntries: number,
  ) {}

  set(key: Key, value: Value): void {
    if (this.values.has(key)) {
      this.values.delete(key);
    }

    this.values.set(key, value);

    while (this.values.size > this.maximumEntries) {
      const firstKey = this.values.keys().next().value;

      if (firstKey === undefined) {
        break;
      }

      this.values.delete(firstKey);
    }
  }

  get(key: Key): Value | undefined {
    return this.values.get(key);
  }

  clear(): void {
    this.values.clear();
  }
}
```

The maximum cache size is application-specific. It should be selected and validated through memory testing rather than copied from an arbitrary example.

## Image and DOM resource management

Applications should:

- request images close to their displayed dimensions;
- avoid loading images that are not needed;
- virtualize long lists and content grids;
- remove views that are no longer reachable;
- clear image references when content is permanently discarded;
- avoid retaining detached DOM nodes;
- avoid creating an unbounded number of compositor layers.

A compressed image's download size is not the same as its decoded memory size.

A general RGBA estimate is:

```text
decoded bytes = width × height × 4
```

Examples:

```text
1920 × 1080 × 4 = 8,294,400 bytes
3840 × 2160 × 4 = 33,177,600 bytes
```

The actual memory used by the browser can differ because of alignment, internal image formats, mipmaps, duplicated surfaces, and implementation-specific overhead.

## Canvas and WebGL resources

Canvas and WebGL applications should stop rendering and release disposable resources when the page becomes inactive.

Resources that may need explicit cleanup include:

- textures;
- buffers;
- framebuffers;
- renderbuffers;
- shader programs;
- vertex array objects;
- backing canvases;
- temporary image data;
- CPU-side copies of texture data.

### Handle WebGL context loss

```ts
canvas.addEventListener(
  'webglcontextlost',
  (event: Event) => {
    event.preventDefault();
    stopRendering();
  },
);

canvas.addEventListener(
  'webglcontextrestored',
  () => {
    initializeShaders();
    recreateBuffers();
    recreateTextures();
    startRendering();
  },
);
```

The application must be able to recreate GPU resources after context restoration. WebGL handles from the previous context must not be reused.

### Delete disposable WebGL resources

```ts
function releaseWebGLResources(
  gl: WebGLRenderingContext,
  resources: {
    textures: WebGLTexture[];
    buffers: WebGLBuffer[];
    framebuffers: WebGLFramebuffer[];
    programs: WebGLProgram[];
  },
): void {
  for (const texture of resources.textures) {
    gl.deleteTexture(texture);
  }

  for (const buffer of resources.buffers) {
    gl.deleteBuffer(buffer);
  }

  for (const framebuffer of resources.framebuffers) {
    gl.deleteFramebuffer(framebuffer);
  }

  for (const program of resources.programs) {
    gl.deleteProgram(program);
  }

  resources.textures.length = 0;
  resources.buffers.length = 0;
  resources.framebuffers.length = 0;
  resources.programs.length = 0;
}
```

## Media resources

When media playback is no longer required, the application should consider:

- pausing playback;
- aborting unused media requests;
- removing listeners owned by discarded views;
- releasing Media Source buffers;
- revoking unused object URLs;
- resetting media elements that will not resume immediately;
- retaining only the logical state required to reconstruct playback.

```ts
function releaseMediaElement(
  media: HTMLMediaElement,
): void {
  media.pause();
  media.removeAttribute('src');
  media.load();
}
```

Whether media should continue while hidden is an application decision. Page visibility alone does not imply that all audio playback must stop.

## Vite integration

Lifecycle listeners should be removed during Vite hot-module replacement to prevent duplicate listeners during development.

```ts
const removeLifecycleListeners =
  installPageLifecycle(applicationResources);

if (import.meta.hot) {
  import.meta.hot.dispose(() => {
    removeLifecycleListeners();
  });
}
```

The lifecycle module should return a cleanup function.

```ts
export function installPageLifecycle(
  resources: ApplicationResources,
): () => void {
  const options: AddEventListenerOptions = {
    capture: true,
  };

  const onVisibilityChange = (): void => {
    if (document.visibilityState === 'hidden') {
      resources.persistState();
      resources.stopInvisibleWork();
      resources.releaseTransientResources();
    } else {
      resources.restoreTransientResources();
      resources.resumeVisibleWork();
    }
  };

  const onFreeze = (): void => {
    resources.persistState();
    resources.prepareForFreeze();
  };

  const onResume = (): void => {
    resources.restoreTransientResources();
    resources.validateState();
  };

  const onPageHide = (
    event: PageTransitionEvent,
  ): void => {
    resources.persistState();

    if (event.persisted) {
      resources.prepareForFreeze();
    }
  };

  const onPageShow = (
    event: PageTransitionEvent,
  ): void => {
    if (event.persisted) {
      resources.restoreTransientResources();
      resources.validateState();
    }

    resources.resumeVisibleWork();
  };

  document.addEventListener(
    'visibilitychange',
    onVisibilityChange,
    options,
  );

  document.addEventListener(
    'freeze',
    onFreeze,
    options,
  );

  document.addEventListener(
    'resume',
    onResume,
    options,
  );

  window.addEventListener(
    'pagehide',
    onPageHide,
    options,
  );

  window.addEventListener(
    'pageshow',
    onPageShow,
    options,
  );

  return () => {
    document.removeEventListener(
      'visibilitychange',
      onVisibilityChange,
      options,
    );

    document.removeEventListener(
      'freeze',
      onFreeze,
      options,
    );

    document.removeEventListener(
      'resume',
      onResume,
      options,
    );

    window.removeEventListener(
      'pagehide',
      onPageHide,
      options,
    );

    window.removeEventListener(
      'pageshow',
      onPageShow,
      options,
    );
  };
}
```

## Complete resource manager interface

Applications can define a central resource-management interface.

```ts
export interface ApplicationResources {
  persistState(): void;

  stopInvisibleWork(): void;
  resumeVisibleWork(): void;

  prepareForFreeze(): void;

  releaseTransientResources(): void;
  restoreTransientResources(): void;

  validateState(): void;
}
```

An application-specific implementation might coordinate rendering, networking, media, storage, and caching.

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

  validateState() {
    authentication.refreshIfRequired();
    content.refreshIfStale();
  },
};
```

The names in this example represent application-owned components. They are not browser APIs and should be adapted to the application's architecture.

## Anti-patterns

### Depending on `unload`

```ts
// Avoid this.
window.addEventListener('unload', () => {
  persistCriticalState();
  releaseAllResources();
});
```

The event might not provide a reliable opportunity to complete this work.

Persist critical state during normal operation and when the page becomes hidden.

### Continuing invisible rendering

```ts
// Avoid an unrestricted render loop.
function renderLoop(): void {
  render();
  requestAnimationFrame(renderLoop);
}

renderLoop();
```

Use an explicitly managed animation frame and cancel it while rendering is unnecessary.

### Retaining every previous view

```ts
// Avoid unbounded retention of DOM trees.
const previousViews: HTMLElement[] = [];

previousViews.push(currentView);
```

Remove obsolete views and clear JavaScript references.

### Unbounded caches

```ts
// Avoid unbounded application caches.
const responseCache = new Map<string, object>();

responseCache.set(requestUrl, responseData);
```

Define cache limits and clear transient entries during lifecycle transitions.

### Assuming resume state is current

```ts
// Avoid blindly continuing with stale state.
document.addEventListener('resume', () => {
  startRendering();
});
```

Validate time-sensitive state and required connections before resuming normal operation.

## Testing lifecycle behavior

### Functional tests

- [ ] Verify listeners are registered during application initialization.
- [ ] Move the page between visible and hidden states repeatedly.
- [ ] Verify rendering stops while the page is hidden.
- [ ] Verify nonessential timers and polling stop while hidden.
- [ ] Verify logical application state is persisted.
- [ ] Verify state is restored after a full reload.
- [ ] Verify `pagehide` and `pageshow` behavior.
- [ ] Verify restoration when `event.persisted` is `true`.
- [ ] Verify supported freeze and resume behavior.
- [ ] Verify duplicate listeners are not registered after Vite hot-module replacement.
- [ ] Verify resumed connections are not duplicated.
- [ ] Verify the application tolerates termination without a final callback.

### Memory tests

- [ ] Record memory after application startup has stabilized.
- [ ] Repeat navigation through representative application views.
- [ ] Repeat visible-to-hidden and hidden-to-visible transitions.
- [ ] Repeat freeze and resume transitions where supported.
- [ ] Verify memory reaches a stable plateau rather than growing after every cycle.
- [ ] Inspect detached DOM nodes.
- [ ] Inspect retained event listeners.
- [ ] Inspect unbounded arrays, maps, and caches.
- [ ] Verify offscreen images and obsolete views are released.
- [ ] Verify Canvas and WebGL resources are released or reused.
- [ ] Verify inactive media buffers are released when no longer required.
- [ ] Verify workers and connections are stopped or closed appropriately.

### Restoration tests

- [ ] Restore the current route.
- [ ] Restore navigation and focus position.
- [ ] Restore required user-entered state.
- [ ] Validate authentication and authorization state.
- [ ] Refresh expired or stale content.
- [ ] Recreate released graphics resources.
- [ ] Reopen only required connections.
- [ ] Handle corrupt or incompatible persisted state safely.

## Application requirements summary

A lifecycle-aware web application should:

1. Register lifecycle listeners during initialization.
2. Use `visibilitychange` as the primary visible-to-hidden signal.
3. Treat `hidden` as a possible final observable state.
4. Handle `freeze` and `resume` where supported.
5. Handle `pagehide` and `pageshow` for navigation and back-forward cache behavior.
6. Persist logical application state before execution can be suspended.
7. Stop rendering, timers, polling, and unnecessary network activity while inactive.
8. Release transient resources that can be recreated.
9. Reconstruct released resources after resume or reload.
10. Validate time-sensitive state before returning to normal operation.
11. Tolerate discard or termination without a final callback.
12. Keep lifecycle operations idempotent.
13. Remove lifecycle listeners during application teardown and Vite hot-module replacement.
14. Validate lifecycle and memory behavior under realistic runtime conditions.

## References

- [Page Lifecycle API guidance](https://developer.chrome.com/docs/web-platform/page-lifecycle-api)
- [WICG Page Lifecycle proposal](https://github.com/WICG/page-lifecycle)
- [WICG Page Lifecycle specification](https://wicg.github.io/page-lifecycle/)
- https://developer.mozilla.org/docs/Web/API/Page_Visibility_API
- https://developer.mozilla.org/docs/Web/API/Document/visibilitychange_event
- https://developer.mozilla.org/docs/Web/API/Window/pagehide_event
- https://developer.mozilla.org/docs/Web/API/Window/pageshow_event