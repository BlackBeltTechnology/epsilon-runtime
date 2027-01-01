# AGENTS.md — `epsilon-runtime-execution/src/main/java/hu/blackbelt/epsilon/runtime/execution/model/xml`

XML model support for the Epsilon runtime: context, factory and loader for `XmlModel`, and an XML resource with optimized load options.

| File | Purpose |
| --- | --- |
| `DefaultRuntimeXmlModelFactory.java` | Factory `DefaultRuntimeXmlModelFactory` (`@Builder`), the XML counterpart of the EMF factory. `create` returns an anonymous `XmlModel` whose `createResourceSet` calls `EmfUtils.setupResourceSet`. `log` is `@NonNull`. |
| `DefaultRuntimeXmlResourceImpl.java` | `DefaultRuntimeXmlResourceImpl` extends `XMLResourceImpl`. `setOptimizedOptions` sets deferred IDREF resolution, a parser pool and disabled notify. It does not set the lax-feature or dangling-href options that the XMI version sets. A TODO says parameters have to delegate to Maven. Nested `Factory` creates it. |
| `XmlModelContext.java` | `XmlModelContext` extends `EmfModelContext` and adds `xml`, `xsd` and `xmlModelFactory`. It passes `false` for the execution-models flag and null for the EMF factory. `getArtifacts` runs `ImmutableMap.of(XML, xml, XSD, xsd)`, which fails when `xsd` is null. |
| `XmlModelFactory.java` | Interface `XmlModelFactory` with `create` and static `loadXml`. `loadXml` sets the XSD property to `xsd + ""`, so a null `xsd` becomes the text "null". It throws `IllegalStateException` when `validateModel` is set and validation reports errors. |
