# AGENTS.md — `epsilon-runtime-eol-patch/src/main/java/org/eclipse/epsilon/eol/util`

Patched Epsilon EOL utility. It holds one reflection helper used to find and call Java methods from EOL.

| File | Purpose |
| --- | --- |
| `ReflectionUtil.java` | Reflective lookup and call for EOL: `hasMethods`, `getMethodNames`, `findApplicableMethodOrThrow`, `discoverPublicClasses`, `getMethodFor`, `executeMethod(Object, String, Object...)` (`throws Throwable`). A `TODO` at line 205 says parameter type checking does not work with `EolSequence`. |
