# AGENTS.md — `epsilon-runtime-execution/src/main/java/hu/blackbelt/epsilon/runtime/execution/model`

EMF model helpers: a global EcorePlugin URI workaround and EMF model validation.

| File | Purpose |
| --- | --- |
| `EcoreUriFixer.java` | `fixEcoreUri()` rewrites the `EcorePlugin` base URL when it starts with `bundle:` and ends with `//`, by reflection on `baseURL`. Any `Throwable` is caught and its stack trace printed to `System.out`; nothing is logged or rethrown, so callers see no error. |
| `ModelValidator.java` | EMF validation: `validate(EmfModel)`, `validate(Optional<Logger>, EmfModel)` (throws `ModelValidationException`) and `getValidationErrors`. Its second loop over `allContents()` fills a local `errors` list that is never read; it only re-logs diagnostics, since the first check already threw on any ERROR. |
