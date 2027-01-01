# AGENTS.md — `epsilon-runtime-execution/src/main/java/hu/blackbelt/epsilon/runtime/execution/api`

Public API types of the execution runtime: the model-context interface and a logging stream.

| File | Purpose |
| --- | --- |
| `LoggingOutputStream.java` | `OutputStream` that buffers bytes and logs one line per `\n` at a chosen `LogLevel`. `redirectSysOutAndSysErr(Logger)` replaces the global streams (`System.setOut`, `System.setErr`), and nothing restores them. |
| `ModelContext.java` | Interface `ModelContext`: `load(...)` returns an `IModel`. Also `addAliases`, `getAliases`, `getArtifacts`, `getUriConverterMap` and `getName`. |
