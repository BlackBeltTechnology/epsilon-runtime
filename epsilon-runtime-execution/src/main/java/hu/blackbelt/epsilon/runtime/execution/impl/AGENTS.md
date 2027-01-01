# AGENTS.md — `epsilon-runtime-execution/src/main/java/hu/blackbelt/epsilon/runtime/execution/impl`

Implementations behind the execution runtime: two loggers, URI handlers for composite, name-mapped and filesystem access, and the content-type config reader.

| File | Purpose |
| --- | --- |
| `BufferedSlf4jLogger.java` | Logger that stores `LogEntry` values (level, message, throwable). `sendToLogger(Logger)` forwards them without clearing; `flush()` forwards them, then clears the buffer. Constructors take an SLF4J logger or a `LogLevel`. |
| `CompositeURIHandlerImpl.java` | URI handler that delegates to a list of handlers, for `canHandle`, `exists`, `createInputStream` and the other methods. Throws `IOException` "URI cannot be resolved" when none handles the URI. |
| `DefaultContentTypeRepository.java` | Content-type repository. `load(InputStream)` reads the XML through `DefaultXMLConfigReader`. `partitionerFor(String)` returns a `CompositePartitioner`. |
| `DefaultXMLConfigReader.java` | SAX reader of the content-type XML into `Map<String, CompositePartitioner>`, via `read(InputStream)`. Its `finally` block swallows `IOException` on close (`catch (IOException e) {}`). |
| `IgnoreOwnBaseUriURIHandler.java` | `URIHandlerImpl` whose `deresolve(URI)` avoids relative references between `platform:/resource` and `platform:/plugin`. |
| `LogLevel.java` | Enum of log levels. `getMatchingLogLevels(LogLevel)` returns a set. `determinateLogLevel(Logger)` reads the level from an SLF4J logger. |
| `NameMappedURIHandlerImpl.java` | URI handler for name-mapped URIs. Its I/O methods throw `IOException` "URI cannot be resolved" when a URI has no mapping. |
| `NioFilesystemnRelativePathURIHandlerImpl.java` | Filesystem URI handler on a NIO `FileSystem`, with `urlSchema` and `rootPath`. `createOutputStream` creates parent directories. `createInputStream` calls `Files.newInputStream` with no `FileNotFoundException` check; `setAttributes` throws `FileNotFoundException` for a missing file. The class name spells "Filesystemn". |
| `StringBuilderLogger.java` | Logger that appends formatted lines to an internal `StringBuilder`. Stack traces go into a `StringWriter`. Constructors take nothing, a delegate `Logger`, or a `LogLevel`. |
