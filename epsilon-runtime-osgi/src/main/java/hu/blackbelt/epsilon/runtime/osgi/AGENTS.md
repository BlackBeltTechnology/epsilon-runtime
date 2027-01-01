# AGENTS.md — `epsilon-runtime-osgi/src/main/java/hu/blackbelt/epsilon/runtime/osgi`

OSGi support of epsilon-runtime: an EMF `URIHandler` that reads resources from one OSGi bundle.

| File | Purpose |
| --- | --- |
| `BundleURIHandler.java` | Read-only `BundleURIHandler` extending `URIHandlerImpl`: `canHandle` by scheme, `createInputStream`, `exists`, `getAttributes`. Write, delete and `setAttributes` throw `IOException`. `getFullPath` joins with `File.separator`, not `/`, when rootPath is set. `createInputStream` does not check a missing entry. `@Builder.Default` fields have no `@Builder`. |
