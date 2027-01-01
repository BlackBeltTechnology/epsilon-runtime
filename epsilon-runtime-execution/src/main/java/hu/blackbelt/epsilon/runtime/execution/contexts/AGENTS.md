# AGENTS.md — `epsilon-runtime-execution/src/main/java/hu/blackbelt/epsilon/runtime/execution/contexts`

Program contexts for each Epsilon language: ECL, EGL, EGX, EML, EOL, ETL, EVL and HUTN. `EolExecutionContext` is the base of the EOL-family contexts.

| File | Purpose |
| --- | --- |
| `EclExecutionContext.java` | ECL context. Its constructor uses a passed-in `EclModule`, else a plain `EclModule`; the `disableEpsilonParallel` property and `parallel` flag pick no other class. The `disableEpsilonParallel` branch has a `TODO` (JNG-3096); the parallel module is commented out as "Not supported yet". |
| `EglExecutionContext.java` | EGL context. Its constructor loads `DefaultConfig.xml` as the content-type repository and wraps failures in `RuntimeException`, spelled "repositoty". Constants `ARTIFACT_ROOT`, `CONTENTTYPE_REPOSITORY`, `DEFAULT_CONFIG_XML`. |
| `EgxExecutionContext.java` | EGX context, extends `EglExecutionContext` with the same constructor arguments. |
| `EmlExecutionContext.java` | EML context, extends `EtlExecutionContext`. Constructor takes `useMatchTrace` and `exportTransformationTrace`. |
| `EolExecutionContext.java` | Base context for programs: `source`, `parameters`, `createModule` and `parallel`. `getModule(Map)`, `isOk()` and a no-op `post(Map)`. A `TODO` (JNG-3096) sits at line 53. |
| `EtlExecutionContext.java` | ETL context. `getModule` and `post(Map)`. Exports the transformation trace when asked. A `TODO` (JNG-3096) sits at line 52. |
| `EvlExecutionContext.java` | EVL context. Takes `expectedErrors` and `expectedWarnings`. `post(Map)` throws `EvlScriptExecutionException`. A `TODO` (JNG-3096) sits at line 66. |
| `HutnExecutionContext.java` | HUTN context, not an EOL context. Constructor takes `source`, `target` URIs and a `ModelRepository`. Its `module` field overrides `HutnModule.execute()`, which throws `EolRuntimeException`. |
| `ProgramParameter.java` | Name and value of a program parameter, built with `programParameterBuilder()`. |
