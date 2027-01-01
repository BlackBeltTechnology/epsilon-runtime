# AGENTS.md — `epsilon-runtime-eol-patch/src/main/java/org/eclipse/epsilon/eol/exceptions/models`

Patched Epsilon EOL exception for model element types. It holds one exception class.

| File | Purpose |
| --- | --- |
| `EolModelElementTypeNotFoundException.java` | Runtime exception for an unknown model element type, extends `EolRuntimeException`. Holds `model` and `metaClass`, read via `getModel()` and `getMetaClass()`. No-arg `printStackTrace()` is overridden with an empty body; the overloads that take a stream or writer are not changed. |
