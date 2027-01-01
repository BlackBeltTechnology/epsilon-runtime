# AGENTS.md — `epsilon-runtime-execution/src/main/java/hu/blackbelt/epsilon/runtime/execution`

Core of the Epsilon runtime: the execution context that loads models and runs programs, EMF resource-set helpers and URI calculation.

| File | Purpose |
| --- | --- |
| `EmfUtils.java` | `public final` EMF setup helpers: `initDefaultCachedResourceSet`, `initDefaultResourceSet`, `register(ResourceSet, URI, boolean)`, `registerPackages`, `loadResourceToResourceSet`, `addUmlPackagesToResourceSet`, `addEmfPackagesToResourceSet`. `setDataTypesInstanceClasses` is protected. |
| `EpsilonUtils.java` | `createModelReference(IModel)` returns `ReflectiveModelReference` for an `IReflectiveModel` and a plain `ModelReference` otherwise. |
| `ExecutionContext.java` | One run. `load()` registers meta-models, packages and models. `executeProgram(EolExecutionContext)` parses and runs a program, and parse errors become `ScriptExecutionException`. `commit()` clears the rollback flag. `close()` rolls back unless `commit()` was called, then disposes the repository. The flag defaults to `true`. |
| `UriResolver.java` | `calculateURI(Class, String)` builds a URI for a resource path beside the class's code source, as `jar:...!/path` or a file URI. `@SneakyThrows` hides `URISyntaxException`. |
