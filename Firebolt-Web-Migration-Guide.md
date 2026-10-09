# Firebolt Web Migration Guide

This guide helps app developers transition from traditional Firebolt JavaScript SDK to Firebolt Web, covering setup, dependency management, and API mapping.

## Overview

Firebolt Web provides a modern, type-safe approach to accessing Firebolt APIs through the FireboltServiceManager global pattern with full TypeScript support. The new approach separates API definitions from runtime implementation, enabling better IDE support and type safety.

## Quick Comparison

| Aspect | Traditional Firebolt JS | Firebolt Web |
|--------|------------------------|--------------|
| **Package** | `@firebolt-js/firebolt-js` | `@rdkcentral/firebolt-js-types` |
| **Installation** | Runtime dependency | Dev dependency (types only) |
| **Type Safety** | Limited | Full TypeScript support |
| **API Access** | Direct module imports | FireboltServiceManager global pattern |
| **IDE Support** | Basic | Full intellisense, hover docs, navigation |
| **Event Callbacks** | Single parameter | Two parameters (event, cancelled) |

## Setup and Dependency Cleanup

### Step 1: Remove Traditional Dependencies

Remove the old Firebolt JavaScript SDK from your project:

```bash
npm uninstall @firebolt-js/firebolt-js
```

If you have other Firebolt-related packages, review them for compatibility with the new approach.

### Step 2: Install Firebolt Web Types

Install the new TypeScript definitions package as a dev dependency:

```bash
npm install --save-dev @rdkcentral/firebolt-js-types
```
Setup ~/.npmrc with your PAT token for downloading and installing the Github based npm repositories.

**Why dev dependency?** The types are only needed during development for type checking and IDE support. The runtime implementation is provided by the WPE WebKit extension.

### Step 3: Update Configuration

#### For TypeScript Projects

Ensure your `tsconfig.json` includes proper type resolution:

```json
{
  "compilerOptions": {
    "types": ["@rdkcentral/firebolt-js-types"],
    "moduleResolution": "node",
    "esModuleInterop": true
  }
}
```

#### For JavaScript Projects

Create or update your `jsconfig.json` to enable IntelliSense and type checking:

```json
{
  "compilerOptions": {
    "types": ["@rdkcentral/firebolt-js-types"],
    "moduleResolution": "node",
    "esModuleInterop": true,
    "checkJs": true
  },
  "exclude": ["node_modules"]
}
```

The `checkJs: true` option enables type checking for JavaScript files, providing the same IntelliSense and error detection as TypeScript.

#### Enabling IntelliSense with JSDoc Annotations

For enhanced IntelliSense in JavaScript files, use JSDoc type annotations to tell your IDE about the Firebolt types:

```javascript
// Enable IntelliSense for the Firebolt client
/** @type {import("@rdkcentral/firebolt-js-types").FireboltClient} */
const firebolt = await FireboltServiceManager.get();

// Use with full IntelliSense support
const deviceClass = await firebolt.Device.deviceClass();
const country = await firebolt.Localization.country();

// Event subscriptions with type annotations
/** @type {import("@rdkcentral/firebolt-js-types").Firebolt.LocalizationModule} */
const localization = firebolt.Localization;

var unsubscribe = localization.onCountryChanged((event, cancelled) => {
  if (cancelled) {
    console.log("Event was cancelled due to connection failure");
    return;
  }
  console.log("Country changed:", event);
});

// unsubscribe
unsubscribe();
```

This pattern provides:
- Full IntelliSense for Firebolt APIs in JavaScript files
- Type checking and error detection
- Parameter suggestions and return type information
- Hover documentation for all methods and properties

### Step 4: Clean Up Old Imports

Replace old import patterns:

**Before:**
```typescript
import { Device, Localization } from '@firebolt-js/firebolt-js';
```

**After:**
```typescript
// No imports needed - FireboltServiceManager is a global
// The types package provides TypeScript definitions automatically
```

### Step 5: Update Package Registry (if using GitHub Packages)

The `@rdkcentral/firebolt-js-types` package is published to GitHub Packages. If you haven't already, configure npm to use GitHub Packages:

```bash
npm config set registry https://npm.pkg.github.com
```

Or add to your `.npmrc`:
```
@rdkcentral:registry=https://npm.pkg.github.com
```

## Platform Classification

Firebolt Web uses a platform classification system to determine which APIs are available to web-based applications:

### API-Level Platform Overrides

Individual methods within modules can have different platform classifications:

- If an API specifies `platform`, that value is used
- If an API does not specify `platform`, it inherits from the module's `platform`
- A module with `platform: web` cannot contain APIs with `platform: native`

## Usage Patterns

### Basic Setup

The new Firebolt Web pattern uses the FireboltServiceManager global object injected by the WPE WebKit extension:

```typescript
// Access the FireboltServiceManager version
console.log("Firebolt version:", FireboltServiceManager.version);

// Get the Firebolt client
const firebolt = await FireboltServiceManager.get();

// Use the Firebolt client with full type safety
const deviceClass = await firebolt.Device.deviceClass();
const country = await firebolt.Localization.country();

// Cleanup when done
firebolt.cleanup();
```

### Event Subscriptions with Cancelled Parameter

**Important Change:** Event callbacks in Firebolt 9 now use a two-parameter signature:

```typescript
// Old pattern (single parameter)
firebolt.Localization.onCountryChanged((event) => {
  console.log("Country changed:", event);
});

// New pattern (two parameters)
var unsub = firebolt.Localization.onCountryChanged((event, cancelled) => {
  if (cancelled) {
    console.log("Event was cancelled due to connection failure");
    return;
  }
  console.log("Country changed:", event);
});

// unsubscribe
unsub();
```

The second parameter `cancelled` is `true` when the event is cancelled due to connection failures, allowing you to handle disconnection scenarios gracefully.

### Type-Safe API Access

```typescript
// Full type safety with IntelliSense support
const deviceInfo = {
  uid: await firebolt.Device.uid(),
  deviceClass: await firebolt.Device.deviceClass(),
  brandName: await firebolt.Device.brandName(),
  modelId: await firebolt.Device.modelId(),
  osName: await firebolt.Device.osName(),
  osVersion: await firebolt.Device.osVersion(),
};

// Type-safe parameters
await firebolt.Discovery.watched({
  entityId: "content-123",
  progress: 0.75,
  completed: false,
  watchedOn: new Date().toISOString(),
  agePolicy: "child"
});
```

## API Coverage and Mapping

### Fully Ported Modules (Platform: both)

These modules are fully available in Firebolt Web with one-to-one API mapping:

#### Device Module
- ✅ `uid()` - Get persistent unique identifier
- ✅ `deviceClass()` - Get device class
- ✅ `brandName()` - Get device brand
- ✅ `modelId()` - Get device model
- ✅ `osName()` - Get OS name
- ✅ `osVersion()` - Get OS version

#### Localization Module
- ✅ `country()` - Get country setting
- ✅ `language()` - Get language setting
- ✅ `locale()` - Get locale setting
- ✅ `timeZone()` - Get time zone
- ✅ `onCountryChanged()` - Subscribe to country changes (with cancelled parameter)

#### Discovery Module
- ✅ `watched()` - Report content consumption
- ✅ `watchedOn()` - Report content with timestamp
- ✅ All parameters and functionality maintained

#### Network Module
- ✅ `status()` - Get network status
- ✅ `onStatusChanged()` - Subscribe to network changes (with cancelled parameter)
- ✅ All network-related APIs

#### Video Output Module
- ✅ `videoResolution()` - Get video resolution
- ✅ `onVideoResolutionChanged()` - Subscribe to resolution changes (with cancelled parameter)
- ✅ All video output APIs

#### Metrics Module
- ✅ `mediaPlayback()` - Report media playback events
- ✅ `error()` - Report error events

#### Advertising Module
- ✅ `ifa()` - Get advertising identifier
- ✅ `ifaType()` - Get IFA type
- ✅ `limitAdTracking()` - Get LAT status
- ✅ All advertising APIs

#### Actions Module
- ✅ `send()` - Send intents to platform
- ✅ `receive()` - Get received intents
- ✅ All action-related APIs

#### Accessibility Module
- ✅ All accessibility settings APIs
- ✅ Voice guidance, closed captions, etc.

### Web-Only Modules (Platform: web)

These modules are specifically designed for Firebolt Web:

#### Display Module (Web-Only APIs)
- ✅ `colorimetry()` - Get display colorimetry (web only)
- ✅ `videoResolutions()` - Get supported video resolutions (web only)

## Key Changes from Setup

**New FireboltServiceManager Pattern:**
```typescript
// No imports needed - FireboltServiceManager is global
const firebolt = await FireboltServiceManager.get();
```

### Benefits of New Pattern

1. **Simpler Setup**: No need to implement transport layer
2. **Better Integration**: Direct integration with WPE WebKit extension
3. **Reduced Boilerplate**: Less configuration code
4. **Improved Type Safety**: Enhanced TypeScript definitions
5. **Better Error Handling**: Built-in connection failure handling via cancelled parameter

## Migration Checklist

- [ ] Remove `@firebolt-js/firebolt-js` dependency
- [ ] Install `@rdkcentral/firebolt-jstypes` as dev dependency
- [ ] Configure npm registry for GitHub Packages (if needed)
- [ ] Update TypeScript/JavaScript configuration
- [ ] Remove factory/builder pattern imports
- [ ] Replace factory pattern with FireboltServiceManager.get()
- [ ] Update event subscriptions to use two-parameter callbacks
- [ ] Add cancelled parameter handling in event callbacks
- [ ] Update API calls to use new pattern
- [ ] Add cleanup calls for Firebolt client
- [ ] Test type checking and IDE features

## API Compatibility Matrix

| Module | Platform | Web Availability | Notes |
|--------|----------|------------------|-------|
| Accessibility | both | ✅ Full | All APIs available |
| Actions | both | ✅ Full | All APIs available |
| Advertising | both | ✅ Full | All APIs available |
| Device | both | ✅ Full | All web-compatible APIs available |
| Discovery | both | ✅ Full | All APIs available |
| Display | both | ✅ Full | Web-only APIs available |
| Localization | both | ✅ Full | All web-compatible APIs available |
| Metrics | both | ✅ Full | All web-compatible APIs available |
| Network | both | ✅ Full | All APIs available |
| VideoOutput | both | ✅ Full | All APIs available |

## New Features in Firebolt Web

### Enhanced Type Safety
- Full TypeScript definitions for all APIs
- Type checking for parameters and return values
- Enum types for constants and options
- Enhanced JSDoc with platform and stability information

### Improved IDE Support
- IntelliSense for module names, methods, and parameters
- Hover documentation for all APIs
- "Go to Definition" navigation
- Type-ahead completion
- Platform-specific API filtering

### Better Architecture
- FireboltServiceManager global pattern for seamless integration
- WPE WebKit extension provides runtime implementation
- Clean separation of types and runtime
- Enhanced error handling with cancelled parameter

### Enhanced Documentation
- Platform-specific API documentation
- Stability level indicators
- Since version information
- Comprehensive constraint documentation

## Troubleshooting

### Type Errors After Migration

If you encounter type errors:
1. Ensure `@rdkcentral/firebolt-js-types` is properly installed
2. Check your `tsconfig.json` configuration
3. Verify you're using the FireboltServiceManager pattern correctly
4. Review platform availability for specific APIs
5. Check that event callbacks use the two-parameter signature

### Missing APIs

If an API you used is missing:
1. Check the API compatibility matrix above
2. Verify the platform classification of the module
3. Look for API-level platform overrides
4. Consider if the functionality is available through alternative APIs

### Event Callback Issues

If event subscriptions aren't working:
1. Ensure you're using the two-parameter callback signature
2. Check for the `cancelled` parameter in your callback
3. Handle the cancelled case appropriately
4. Verify the event is available in the web platform

### Package Installation Issues

If you have trouble installing the package:
1. Configure npm to use GitHub Packages registry
2. Check your `.npmrc` configuration
3. Ensure you have proper authentication for GitHub Packages
4. Verify the package version matches your Firebolt API version

## IDE Features

The `@rdkcentral/firebolt-js-types` package provides enhanced IDE support for both TypeScript and JavaScript projects:

### IntelliSense
- Auto-complete for module names, methods, and parameters
- Type-ahead for enum values and constants
- Parameter suggestions with types
- Works in both TypeScript and JavaScript (with jsconfig.json)

### Hover Documentation
- JSDoc comments for all modules, methods, and parameters
- Platform availability information
- Stability level indicators
- Since version information
- Constraint documentation

### Type Checking
- Compile-time validation of API usage
- Parameter type checking
- Return type validation
- Enum value validation
- JavaScript type checking when `checkJs: true` is enabled

### Navigation
- "Go to Definition" for all types and methods
- "Find All References" for API usage
- Module namespace navigation

## Resources

- [Firebolt API Documentation](https://rdkcentral.github.io/firebolt/apis/latest/core/)
- [TypeScript Definitions Package](https://github.com/orgs/rdkcentral/packages/npm/package/firebolt-js-types)
- [GitHub Packages Registry](https://github.com/orgs/rdkcentral/packages)
- [Reference Application](../references/firebolt-type-reference-app/)
- [OpenSpec Format Documentation](../openspec/specs/_meta/spec-format.md)

## Support

For issues or questions:
1. Check this migration guide
2. Review the API compatibility matrix
3. Consult the reference application
4. Check the GitHub Packages documentation
5. Open an issue in the repository

---

**Note:** This guide focuses on the transition from traditional Firebolt JavaScript SDK to Firebolt Web. For new projects, start directly with the Firebolt Web approach using `@rdkcentral/firebolt-js-types` and the FireboltServiceManager global pattern.