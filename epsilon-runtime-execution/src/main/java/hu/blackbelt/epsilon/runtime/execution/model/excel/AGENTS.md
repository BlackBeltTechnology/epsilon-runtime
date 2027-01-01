# AGENTS.md — `epsilon-runtime-execution/src/main/java/hu/blackbelt/epsilon/runtime/execution/model/excel`

Excel model support for the Epsilon runtime: `ExcelModel` on Apache POI, its context and loader, and the worksheet, row and column wrappers.

| File | Purpose |
| --- | --- |
| `ExcelColumn.java` | `ExcelColumn` extends `SpreadsheetColumn` and adds only the constructor `(worksheet, index)`. It overrides nothing. |
| `ExcelModel.java` | `ExcelModel` extends `SpreadsheetModel`. `ExcelModel(URIConverter)` never stores a non-null argument, leaving `uriConverter` null. `setConfiguration(null)` nulls `configuration` but keeps `configurationDoc`. `store()` returns false on any exception, without logging. `encryptFile` never closes the stream from `getDataStream`. `find` throws `UnsupportedOperationException`. |
| `ExcelModelContext.java` | `ExcelModelContext` (`@Data`, `@Builder` as `excelModelContextBuilder`) with `excel` and `excelConfiguration`. `getArtifacts` uses `ImmutableMap.of`, which fails when `excelConfiguration` is null, its default. `ExcelModelUtil` never reads `spreadSheetPassword`; `toString` prints it. `load` ignores `resourceSet` and `uriMap`. |
| `ExcelModelUtil.java` | Static `loadExcel` fills `StringProperties` from `ExcelModelContext` and always passes `SPREADSHEET`. It passes `CONFIGURATION` only when non-null. The password is not passed. |
| `ExcelRow.java` | Row wrapper over a POI `Row`. `getVisibleCellValue` maps numeric cells by column type: `INTEGER` rounds, `FLOAT` boxes a `Float`. `overwriteCellValue` parses `DOUBLE` with `Float.parseFloat`, which loses precision. It does not check whether `getCell` returned null. A value starting with "=" becomes a formula, except in row 0. |
| `ExcelWorksheet.java` | Worksheet over a POI `Sheet`. `getRows` starts at `getFirstRowIndex`, and `getHeaderRowIndex` is 0. `insertRow` uses `getPhysicalNumberOfRows()` as the new index, which can reuse an index that is in use when the sheet has gaps between rows. `removeRow` shifts the rows below up. |
