# AGENTS.md — `epsilon-runtime-execution/src/test/java/hu/blackbelt/epsilon/runtime/execution`

JUnit 5 tests that run `ExecutionContext` end to end with EMF, Excel and XML models.

| File | Purpose |
| --- | --- |
| `ExecutionContextTest.java` | Tests `testSimpleEolRunWithFileSystemURL`, `testSimpleEolRunWithCustomURN`, `testReflectiveCreated` and `testSimpleXmlRunWithCustomURN`. None of them contains an assertion, and the file contains no assertion at all. `tearDown` is empty. |
