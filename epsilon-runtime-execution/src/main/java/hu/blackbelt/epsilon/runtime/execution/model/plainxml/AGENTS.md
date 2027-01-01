# AGENTS.md — `epsilon-runtime-execution/src/main/java/hu/blackbelt/epsilon/runtime/execution/model/plainxml`

Plain XML model support for the Epsilon runtime: the context that describes one plain XML model and the loader that builds it.

| File | Purpose |
| --- | --- |
| `PlainXmlModelContext.java` | `PlainXmlModelContext` (`@Data`, `@Builder` as `plainXmlModelContextBuilder`) with `@NonNull` `name` and `xml`, plus `aliases`, `readOnLoad`, `storeOnDisposal`, `cached`. `getArtifacts` returns `xml` under key `xml`. `load` ignores the `uriConverterMap` argument. |
| `PlainXmlModelUtil.java` | Static `loadPlainXml` fills `StringProperties` from the context and sets `PROPERTY_URI` to the `uri` argument. Its `log` and `resourceSet` parameters are not used. |
