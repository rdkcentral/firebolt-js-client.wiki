# Direction of Travel

The current Firebolt SDK model has successfully enabled application access to Firebolt capabilities, but it introduces several long-term architectural challenges related to security, performance, scalability, and application lifecycle management.

By embedding protocol and transport responsibilities within application-managed SDKs, platform evolution becomes tightly coupled to application deployment cycles. This increases operational overhead, complicates security updates, and limits the platform's ability to evolve independently.

The proposed **Firebolt Web** architecture addresses these limitations by transitioning Firebolt from an application-managed SDK dependency to a platform-provided browser capability.

## Option 1: Continue with Existing SDK Model

### Description

Maintain the existing Firebolt JavaScript SDK architecture and application integration model.

### Benefits

- Reuses existing client library implementations and tooling.
- No platform architectural changes required.
- Familiar integration model for existing application developers.

### Limitations

- Session identifiers and transport details remain exposed to application code.
- Secure cookie usage is constrained by the current transport architecture.
- SDK upgrades require application updates and redistribution.
- Additional public or private API surfaces often require additional client library dependencies.
- Current websocket communication introduces an additional IPC hop between WPE processes.
- Application code remains coupled to SDK implementation details.

## Option 2: Firebolt Web (Recommended)

### Description

Expose Firebolt as a platform-provided capability through an injected JavaScript interface and a privileged browser extension.

### Benefits

- Session management and transport implementation remain under platform control.
- Enables support for secure cookie-based authentication models.
- Reduces application dependency management and SDK upgrade requirements.
- Separates API, protocol, and transport responsibilities into well-defined layers.
- Supports independent platform evolution without requiring application changes.
- Provides a scalable architecture for both public and private API surfaces.
- Enables future resiliency features such as connection recovery and retry handling within the platform.
- Aligns Firebolt integration with established browser capability patterns.

### Considerations

- Requires implementation and maintenance of browser extension infrastructure.
- Browser environments beyond WPE may require corresponding extension implementations.
- Requires initial platform investment to establish the Firebolt Web runtime model.

## Recommendation

The Firebolt Web architecture is the preferred long-term direction for Firebolt integration.

By moving Firebolt functionality into the browser runtime and encapsulating protocol and transport implementation within privileged platform components, Firebolt Web provides a more secure, scalable, maintainable, and upgradeable architecture while simplifying application development and deployment.

This approach aligns Firebolt with modern browser capability models and establishes a strong foundation for future platform evolution.