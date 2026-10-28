# Packaging an Application with Extended Firebolt Interfaces

Applications that require Firebolt interfaces beyond the standard schema can provide an **extension schema** as part of their application package.

The extension schema defines the additional interfaces and methods that should be made available to the application.

This page describes how to:

1. Create the application package structure
2. Define the extended Firebolt schema
3. Create the BOLT package configuration
4. Create the application content archive
5. Package the application as a `.bolt` package

---

## Package Structure

Create a `package` directory containing the files that need to be included with the application package.

For an application requesting extended Firebolt interfaces, add an `extensionSchema.json` file under the `package` directory.

Example:

```text
my-app/
├── package/
│   └── extensionSchema.json
└── com.example.myapp.json
```

The contents of the `package` directory will be archived and used as the content layer when creating the BOLT package.

---

## Define the Extension Schema

Create the following file:

```text
package/extensionSchema.json
```

The extension schema specifies the additional Firebolt interfaces and methods required by the application.

For example, to expose additional methods from the `Window` interface:

```json
[
  {
    "name": "Window",
    "methodsWithObject": [
      "addKeyIntercept"
    ],
    "methods": [
      "removeKeyIntercept"
    ]
  }
]
```

In this example:

- `Window` identifies the Firebolt interface being extended.
- `methodsWithObject` lists methods that use an object-based invocation.
- `methods` lists additional methods that should be exposed to the application.

> **Note:** Only include the additional interfaces and methods required by the application.

---

## Create the BOLT Package Configuration

Create a BOLT package configuration JSON file for the application.

For example:

```text
com.example.myapp.json
```

A package configuration can look like the following:

```json
{
  "id": "com.example.myapp",
  "version": "0.1.0",
  "versionName": "develop",
  "name": "MyApplication",
  "packageType": "application",
  "entryPoint": "--dev https://example.com/my-app.html",
  "dependencies": {
    "com.rdkcentral.wpe": ">=0.5.0"
  },
  "permissions": [
    "urn:rdk:permission:internet",
    "urn:rdk:permission:firebolt"
  ],
  "configuration": {
  }
}
```

Update the package metadata for your application, including:

- `id` - Unique application/package identifier
- `version` - Package version
- `versionName` - Human-readable version or development label
- `name` - Application name
- `entryPoint` - Application launch entry point
- `dependencies` - Runtime package dependencies
- `permissions` - Permissions required by the application

A working example can be found in the `meta-bolt-wpe` repository:

[Firebolt Web Certification package configuration](https://github.com/rdkcentral/meta-bolt-wpe/blob/develop/package-configs/com.rdkcentral.fireboltwebcert.json)

---

## Create the Application Content Archive

Archive the contents of the `package` directory into a gzip-compressed tar archive.

For example:

```bash
tar -czf myapp.tgz -C package .
```

The archive should contain `extensionSchema.json` at its root:

```text
myapp.tgz
└── extensionSchema.json
```

You can verify the archive contents with:

```bash
tar -tzf myapp.tgz
```

---

## Create the BOLT Package

Use the BOLT tooling to combine the package configuration and application content archive into a `.bolt` package.

The `bolt pack` command accepts a package configuration and a gzip-compressed root filesystem/content layer:

```text
bolt pack <config.json> <layer.tgz>
```

For example:

```bash
bolt pack com.example.myapp.json myapp.tgz
```

A successful package operation produces a `.bolt` package using the package ID and version.

For example:

```text
com.example.myapp+0.1.0.bolt
```

The resulting package contains:

- Application package metadata
- Application content
- `extensionSchema.json`
- Runtime dependency and permission information

For additional information about the BOLT tooling and supported commands, see:

[BOLT Tools documentation](https://github.com/rdkcentral/bolt-tools/blob/6270d2338f97e6475