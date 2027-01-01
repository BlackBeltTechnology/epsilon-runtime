# AGENTS.md — `epsilon-runtime-execution/src/main/java/hu/blackbelt/epsilon/runtime/execution/exceptions`

Exceptions of the execution runtime. `ScriptExecutionException` is the checked base for script failures.

| File | Purpose |
| --- | --- |
| `EvlScriptExecutionException.java` | EVL script failure, extends `ScriptExecutionException`. Its constructor adds EVL details. `toString()` and `getMessage()` are overridden. |
| `ModelValidationException.java` | Checked exception holding `validationErrors` (a `List<String>`) and the EMF `resource`. Thrown by ModelValidator.validate. |
| `ScriptExecutionException.java` | Checked base exception `ScriptExecutionException` with three constructors: no arguments, message, and message with cause. |
