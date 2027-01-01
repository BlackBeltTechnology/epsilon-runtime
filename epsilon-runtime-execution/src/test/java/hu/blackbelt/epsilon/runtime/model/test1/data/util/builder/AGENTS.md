# AGENTS.md — `epsilon-runtime-execution/src/test/java/hu/blackbelt/epsilon/runtime/model/test1/data/util/builder`

EMF-generated test builders for the `test1` data model: one builder per class, a facade, and the `IDataBuilder` marker.

| File | Purpose |
| --- | --- |
| `AttributeBuilder.java` | `@generated` builder for `Attribute`: `create()`, `withName`, `withType`, `build()`. `but()` copies the fields into a new builder. `build()` sets only features that were set. |
| `DataBuilders.java` | Facade with static `newDataModelBuilder`, `newEntityBuilder`, `newAttributeBuilder`, `newEntityReferenceBuilder`, each returning the builder from its `create()`. |
| `DataModelBuilder.java` | `@generated` builder for `DataModel`: `withName`, `withEntity` (entity, collection or builder), `build()`. `but()` shares the `m_entity` and builder lists with the copy. Builder-created entities are ignored once a direct entity was set. |
| `EntityBuilder.java` | `@generated` builder for `Entity`: `withName`, `withAttribute` and `withReference` in direct and builder forms, `build()`. `but()` shares the collections. Per feature, builder-created elements are ignored once a direct element or collection was set. |
| `EntityReferenceBuilder.java` | `@generated` builder for `EntityReference`: `withName`, `withTarget` (entity or builder), `withToMany`. `build()` uses the target builder only when no direct target was set. |
| `IDataBuilder.java` | Marker interface `IDataBuilder<T extends EObject>` with one method, `build()`. |
