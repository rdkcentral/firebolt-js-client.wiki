# Glossary

The following glossary defines the key terms and abbreviations used throughout this document.

Unless explicitly stated otherwise, all references to these terms should be interpreted according to the definitions below.

| Term | Definition | Notes |
|--------|------------|-------|
| SDK | The Firebolt JavaScript Software Development Kit used by client applications to interact with the Firebolt platform. | Unless otherwise specified, this document references SDK version **v1.7.0**. |
| Firebolt Web | A proposed platform capability that provides out-of-the-box Firebolt support through a WPE Browser extension, eliminating the need for applications to bundle and manage a Firebolt SDK dependency. | Exposed as a platform-provided interface within the browser runtime. |

# Background

The current Firebolt JavaScript SDK architecture relies on a client-side SDK embedded within the application environment. While functional, this approach introduces a number of challenges across key architectural quality attributes including security, performance, maintainability, scalability, and long-term platform evolution.

```mermaid
flowchart TB

    subgraph Browser
        direction TB

        subgraph App["Third-Party Application"]
            SDK["Firebolt JS SDK"]

            subgraph SDKStack["SDK Components"]
                API["API Interface"]
                RPC["Protocol (JSON-RPC)"]
                WS["Transport (WebSocket)"]
            end

            SDK -.contains.-> SDKStack
        end

        W3C["W3C Browser APIs"]
    end

    Browser --> Middleware["Middleware Services"]

    style SDK fill:#ffdddd,stroke:#cc0000,color:#000
    style RPC fill:#ffdddd,stroke:#cc0000,color:#000
    style WS fill:#ffdddd,stroke:#cc0000,color:#000
    style API fill:#ddffdd,stroke:#008800,color:#000

```


## Architectural Challenges

The current Firebolt JavaScript SDK architecture introduces several challenges across key architectural quality attributes. These challenges motivate the need for a platform-native Firebolt Web solution that improves security, maintainability, scalability, and long-term platform evolution.

### Security

The current SDK requires session and WebSocket-related information to be accessible within the main application frame. This creates potential attack vectors where sensitive session information may be exposed to third-party application code.

Additionally, the use of unsecured WebSocket connections prevents the use of secure cookies, resulting in a weaker security posture and increasing the risk of credential leakage or misuse.

### Performance

The current implementation introduces additional processing overhead within the application layer. This can lead to increased latency and reduced efficiency for high-frequency or performance-sensitive interactions between applications and platform services.

### Separation of Concerns

The SDK currently combines responsibilities across multiple layers, including API exposure, protocol handling, transport management, and session-related functionality.

This overlap blurs architectural boundaries, increases maintenance complexity, complicates security reviews, and raises the likelihood of unintended side effects when introducing enhancements or fixes.

### Scalability

The existing architecture does not scale efficiently as new platform capabilities, API surfaces, and application requirements continue to grow.

Supporting additional use cases or higher levels of concurrency may require further client-side complexity, limiting the ability of the platform to evolve independently.

### Upgradability

Applications are required to bundle and maintain a specific SDK version as part of their source code.

As a result, SDK enhancements, security patches, and API updates frequently require coordinated application updates. This tight coupling slows adoption of platform improvements and increases operational overhead for application developers.

# Architectural Goals

The Firebolt JavaScript Client library is a critical component that enables secure, efficient, and flexible integration between third-party applications and the Firebolt platform.

To ensure the platform can continue to evolve while maintaining compatibility with application developers, the architecture must address key quality attributes including security, performance, maintainability, scalability, and long-term platform independence.

The following architectural goals guide the design and implementation of Firebolt Web.

## Security

- Protect underlying transport and protocol implementations.
- Prevent exposure of session information to application code.
- Support secure cookie-based authentication mechanisms.
- Prevent child frames and embedded content from intercepting or overriding Firebolt functionality.

## Performance

- Minimize communication overhead between applications and platform services.
- Reduce latency for Firebolt API operations.
- Enable efficient transport implementations controlled by the platform.

## Separation of Concerns

- Ensure each architectural layer is responsible only for its intended function.
- Clearly separate API exposure, protocol handling, transport management, and platform integration concerns.

## Scalability

- Support future platform capabilities without introducing additional application complexity.
- Enable expansion of both public and private Firebolt API surfaces.

## Upgradability

- Allow platform capabilities to evolve independently of application deployments.
- Eliminate application dependency on SDK version upgrades.

## Platform Independence

- Avoid dependencies on application-bundled SDK implementations.
- Minimize reliance on browser-specific application integrations.

## API Surface Extensibility

- Support both public and private API surfaces.
- Enable schema-driven API generation and long-term API governance.


# High Level Proposal

This proposal introduces **Firebolt Web**, a platform-provided integration model that aligns with how modern web applications consume browser capabilities.

Today, web applications access browser functionality through W3C-defined APIs that are natively available within the browser runtime. Applications are not required to bundle or manage additional client libraries to access these capabilities.

Firebolt Web applies the same principle to Firebolt APIs by exposing Firebolt functionality as a platform-provided capability rather than an application-managed dependency.

Under this model:

- Applications do not bundle a Firebolt SDK.
- Firebolt APIs are injected by the platform runtime.
- The platform owns protocol and transport management.
- Firebolt functionality is exposed through a stable browser-facing interface.
- Platform improvements can be delivered independently of application releases.

## Proposed Architecture

## Proposed Architecture

```mermaid
flowchart TB

    subgraph Browser
        direction TB

        App["Third-Party Application"]

        subgraph PlatformCapabilities[" "]
            direction LR
            W3C["W3C APIs"]
            FireboltWeb["Firebolt Web"]
        end
    end

    Middleware["Middleware Services"]

    W3C --> Middleware
    FireboltWeb --> Middleware

    style FireboltWeb fill:#ddffdd,stroke:#008800,color:#000
```

## SDK vs Firebolt Web

The following examples illustrate how application development differs between the current SDK-based integration model and the proposed Firebolt Web architecture.

### Application Dependency

#### Current SDK Integration

Applications must declare and manage the Firebolt SDK as a dependency.

```json
{
  "@firebolt-js/sdk": "1.7.0"
}
```

#### Firebolt Web

No SDK dependency is required. Firebolt functionality is provided by the platform runtime.

---

### Firebolt API Usage

#### Current SDK Integration

Each Firebolt module must be explicitly imported before use.

```typescript
import { Device } from "@firebolt-js/sdk";

try {
    const version = await Device.version();
    console.log(version);
} catch (err) {
    console.error(err);
}
```

#### Firebolt Web

Applications obtain a Firebolt service instance and invoke APIs directly.

```typescript
const firebolt = await FireboltServiceManager.getService();

try {
    const deviceClass = await firebolt.Device.deviceClass();
} catch (error) {
    console.log("Failed to get deviceClass");
}
```

---

### Event Subscription

#### Current SDK Integration

Event listeners are registered and removed through SDK-provided APIs.

```typescript
import { Accessibility } from "@firebolt-js/sdk";

const id = await Accessibility.listen(
    "highcontrastuichanged",
    (value) => {
        console.log("Value changed");
    }
);

// unsubscribe
Accessibility.clear(id);
```

#### Firebolt Web

Event subscriptions follow a callback model and return an unsubscribe function.

```typescript
const unsubscribe =
    firebolt.Accessibility.onHighContrastUIChanged(
        (value) => {
            console.log("Value changed");
        }
    );

// later
unsubscribe();
```

---

### Functional Languages Support

Functions are more compatible with strongly typed and functional languages. The proof of concept demonstrates automatic generation of TypeScript, Kotlin, and ReScript type definitions from Firebolt specifications.

```text
OpenSpec
    │
    ▼
Contracts
    │
    ▼
OpenRPCs
    │
    ▼
Canonical AST (Language Neutral)
    ├── API Result Semantics
    ├── Parameter Semantics
    └── Type Semantics
            │
            ├── TypeScript
            ├── Kotlin
            ├── ReScript
            └── Python
```

# New Firebolt Stack

## Firebolt Web Stack

The Firebolt Web stack consists of two primary components:

- **Firebolt.js**, a platform-injected JavaScript library running within the application's main execution frame.
- **WpeFireboltExtension**, a privileged browser extension responsible for transport management and secure communication with platform services.

The extension injects `Firebolt.js` into the Main Frame and provides the underlying transport implementation used to communicate with Middleware Services.

<img width="513" height="482" alt="image" src="https://github.com/user-attachments/assets/6bfd017c-ae3f-48aa-bbf1-be15f8189479" />


### Injected Firebolt Script (Firebolt-bridge.js + Firebolt-builder.js)

`Firebolt-bridge.js` and `Firebolt-builder.js`  are platform-injected JavaScript libraries that are loaded into the application's main execution frame at runtime. Rather than requiring applications to bundle and manage a Firebolt SDK dependency, the browser runtime makes Firebolt functionality available through a platform-provided interface.

#### Firebolt-bridge.js
Contains basic bridge service which provides a minimalistic interface to setup Firebolt asynchronously. Given Firebolt Web will be enabled by default bridge allows the extension to be more light weight and avoid initialization for intermediate pages like splash screens.

#### Firebolt-builder.js
Contains all the Firebolt API interfaces, Protocol or Transport handling.

#### Responsibilities

##### Client Management

Provides a factory for creating, initializing, and managing Firebolt client instances within the application context.

##### Protocol Abstraction

Abstracts the underlying JSON-RPC communication protocol, shielding applications from transport and message format details.

##### API Surface Exposure

Exposes JavaScript bindings that support both Promise-based and callback-based interaction patterns, consistent with modern web development practices.

##### Standards and Schema Compliance

Defines and enforces the RDK 8-compliant Firebolt API surface, including structured methods, typed parameters, and schema-driven responses.

##### Transport Abstraction

Provides a generic interface for interacting with the underlying transport layer while allowing the platform to evolve transport implementations independently of application code.

#### Benefits

- Eliminates application dependency on bundled Firebolt SDKs.
- Provides a stable and platform-managed API surface.
- Hides protocol and transport implementation details from applications.
- Enables independent platform upgrades without requiring application changes.
- Aligns Firebolt consumption with established browser API patterns.


### WPE Firebolt Extension

The WPE Firebolt Extension is a privileged platform component responsible for injecting `Firebolt-bridge.js` into the Main Frame and brokering secure communication between web applications and the Firebolt Gateway. For best optimization `Firebolt-builder.js` is evaluated asynchronously for apps which request Firebolt.

#### Responsibilities

##### Secure Gateway Connectivity

Establishes and maintains authenticated communication with the Firebolt Gateway using credentials and mechanisms scoped exclusively to the extension environment.

##### Script Lifecycle Management

Injects `Firebolt.js` into the application's Main Frame during initialization and performs cleanup when the frame is navigated, reloaded, or destroyed.

##### Transport Management

Owns the transport implementation used to communicate with Middleware Services and manages connection lifecycle, resiliency, and reconnection behavior.

##### API Mediation

Acts as the bridge between application-facing Firebolt APIs and privileged platform services while maintaining isolation between application code and platform internals.