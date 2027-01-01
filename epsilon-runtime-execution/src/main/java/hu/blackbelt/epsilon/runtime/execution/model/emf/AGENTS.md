# AGENTS.md — `epsilon-runtime-execution/src/main/java/hu/blackbelt/epsilon/runtime/execution/model/emf`

EMF model support for the Epsilon runtime: the model factory, the model context, the loader, and an XMI resource with optimized load options.

| File | Purpose |
| --- | --- |
| `DefaultRuntimeEmfModelFactory.java` | Factory `DefaultRuntimeEmfModelFactory` (`@Builder`, `@AllArgsConstructor`) for `EmfModelFactory`. `create(ResourceSet, Map)` returns an anonymous `EmfModel` whose `createResourceSet` calls `EmfUtils.setupResourceSet`. `log` is `@NonNull`. |
| `DefaultRuntimeXmiResourceImpl.java` | `DefaultRuntimeXmiResourceImpl` extends `XMIResourceImpl`. `setOptimizedOptions` enables deferred IDREF resolution, a parser pool and disabled notify, and discards dangling hrefs. `useUUIDs` returns the `useXmiIds` flag, set by `setUseXmiIds`. Nested `Factory` creates it from a URI. |
| `EmfModelContext.java` | `EmfModelContext` (`@Data`, `@Builder` as `emfModelContextBuilder`). Constructor defaults: `readOnLoad`, `cached`, `parallel`, `expand`, `validateModel`, `addExecutionMetModels` true; `storeOnDisposal` false. `getArtifacts` runs `ImmutableMap.of(MODEL, emf)`, which fails on null `emf`; the `@Builder` constructor parameter `emf` is not `@NonNull` (only the field is). |
| `EmfModelFactory.java` | Interface `EmfModelFactory` with one method `create(ResourceSet, Map)` that returns `EmfModel`. EmfModelUtils calls it with a copy of the URI map plus an empty-URI entry. |
| `EmfModelUtils.java` | Static `loadEmf` fills `StringProperties` from `EmfModelContext`, then loads and registers the model. It copies `uriMap` with `Maps.newHashMap`, so a null map fails. It adds an empty-URI entry, marked "Hack" in a comment. `PROPERTY_PARALLELALLOF` takes the same `getParallel()` value as `PROPERTY_CONCURRENT`. A block of URI registration is commented out. |
| `WrappedEmfModelContext.java` | Context for an existing `Resource`, wrapped in an `InMemoryEmfModel`; listener and cache methods run through `retry`. `retry` loops without limit on `ConcurrentModificationException`, so its final `throw exception` is unreachable. `load` ignores `uris` and `uriConverterMap`. `expandReference` and `wrappedResourceSet` are stored and never read. `getArtifacts` returns an empty map. |
