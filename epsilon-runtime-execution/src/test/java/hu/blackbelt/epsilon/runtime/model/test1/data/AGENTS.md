# AGENTS.md — `epsilon-runtime-execution/src/test/java/hu/blackbelt/epsilon/runtime/model/test1/data`

EMF-generated API of the `data` test metamodel (namespace `http://www.blackbelt.hu/epsilon-runtime/test`): interfaces for the package, factory and classes.

| File | Purpose |
| --- | --- |
| `Attribute.java` | Generated interface `Attribute` extends `EObject`, with `getName`/`setName` and `getType`/`setType`. Marked `@generated`; change the model, not this file. |
| `DataFactory.java` | Generated factory interface `DataFactory`. `eINSTANCE` is set by `DataFactoryImpl.init()`. Methods `createDataModel`, `createEntity`, `createAttribute`, `createEntityReference` and `getDataPackage`. |
| `DataModel.java` | Generated interface `DataModel` with `getName`/`setName` and `getEntity`, which returns `EList<Entity>`. |
| `DataPackage.java` | Generated `EPackage` interface `DataPackage`, 577 lines. `eNS_URI` is `http://www.blackbelt.hu/epsilon-runtime/test`; `eINSTANCE` comes from `DataPackageImpl.init()`. Nested `Literals` holds the `EClass`, `EAttribute` and `EReference` constants. |
| `Entity.java` | Generated interface `Entity` with `getName`/`setName`, `getAttribute` (`EList<Attribute>`) and `getReference` (`EList<EntityReference>`). |
| `EntityReference.java` | Generated interface `EntityReference` with `getName`/`setName`, `isToMany`/`setToMany`, and `getTarget`/`setTarget` of type `Entity`. |
