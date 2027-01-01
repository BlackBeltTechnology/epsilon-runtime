# AGENTS.md — `epsilon-runtime-execution/src/test/java/hu/blackbelt/epsilon/runtime/model/test1/data/util`

EMF-generated utilities of the `data` test metamodel: adapter factory, switch, and the resource factory and resource classes. Generated code; change the model instead.

| File | Purpose |
| --- | --- |
| `DataAdapterFactory.java` | Generated `AdapterFactoryImpl` subclass `DataAdapterFactory` with `createAdapter` and one `create...Adapter` method per class: `createDataModelAdapter`, `createEntityAdapter`, `createAttributeAdapter`, `createEntityReferenceAdapter`, `createEObjectAdapter`. |
| `DataResourceFactoryImpl.java` | `DataResourceFactoryImpl` extends `ResourceFactoryImpl`. `createResource(URI)` returns a `DataResourceImpl`. |
| `DataResourceImpl.java` | `DataResourceImpl` extends `XMIResourceImpl` with a constructor that takes a URI and adds nothing else. |
| `DataSwitch.java` | Generated `Switch<T>` subclass `DataSwitch` with one `case...` method per class: `caseDataModel`, `caseEntity`, `caseAttribute`, `caseEntityReference`. |
