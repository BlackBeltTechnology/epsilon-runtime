# AGENTS.md — `epsilon-runtime-execution/src/test/java/hu/blackbelt/epsilon/runtime/model/test1/data/impl`

EMF-generated implementation classes of the `data` test metamodel. Marked `@generated`; change the model, not these files.

| File | Purpose |
| --- | --- |
| `AttributeImpl.java` | Generated implementation of `Attribute` with `getName`/`setName` and `getType`/`setType`, plus `eGet`, `eSet`, `eUnset` and `eIsSet`. |
| `DataFactoryImpl.java` | Generated factory implementation. `init()` and `getPackage()` are static. Has `create(EClass)` next to `createDataModel`, `createEntity`, `createAttribute` and `createEntityReference`. |
| `DataModelImpl.java` | Generated implementation of `DataModel` with `getName`/`setName` and `getEntity`, plus `eInverseRemove`, `eGet`, `eSet`, `eUnset` and `eIsSet`. |
| `DataPackageImpl.java` | Generated `EPackageImpl` subclass. `init()` registers the package once, guarded by the `isInited` flag. `createPackageContents` and `initializePackageContents` build the metamodel. |
| `EntityImpl.java` | Generated implementation of `Entity`, extending `MinimalEObjectImpl.Container`, with `getName`/`setName`, `getAttribute`, `getReference`, and `eGet`, `eSet`, `eUnset` and `eIsSet`. |
| `EntityReferenceImpl.java` | Generated implementation of `EntityReference` with accessors for `name`, `toMany` and `target`, plus `basicGetTarget`, `eGet`, `eSet`, `eUnset` and `eIsSet`. |
