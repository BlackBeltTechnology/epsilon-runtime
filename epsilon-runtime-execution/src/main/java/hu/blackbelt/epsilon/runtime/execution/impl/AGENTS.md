# AGENTS.md — `epsilon-runtime-execution/src/main/java/hu/blackbelt/epsilon/runtime/execution/impl`

Implementations behind the execution runtime: two loggers, URI handlers for composite, name-mapped and filesystem access, and the content-type config reader.

| File | Purpose |
| --- | --- |
| `BufferedSlf4jLogger.java` | Logger that stores `LogEntry` values (level, message, throwable). `sendToLogger(Logger)` forwards them without clearing; `flush()` forwards them, then clears the buffer. Constructors take an SLF4J logger or a `LogLevel`. |
| `CompositeURIHandlerImpl.java` | URI handler that delegates to the first handler whose `canHandle` matches. If none does, `canHandle` and `exists` return `false`; the stream, delete and attribute methods throw `IOException` "URI cannot be resolved". |
| `DefaultContentTypeRepository.java` | Content-type repository. `load(InputStream)` reads the XML through `DefaultXMLConfigReader`. `partitionerFor(String)` returns a `CompositePartitioner`. |
| `DefaultXMLConfigReader.java` | SAX reader of the content-type XML into `Map<String, CompositePartitioner>`, via `read(InputStream)`. Its `finally` block swallows `IOException` on close (`catch (IOException e) {}`). |
| `IgnoreOwnBaseUriURIHandler.java` | `URIHandlerImpl` whose `deresolve(URI)` returns a URI of the fragment alone when the URI has a fragment and it and the base URI have the same opaque part. Otherwise it calls `super.deresolve`. |
| `LogLevel.java` | Enum of log levels. `getMatchingLogLevels(LogLevel)` returns a set. `determinateLogLevel(Logger)` reads the level from an SLF4J logger. |
| `NameMappedURIHandlerImpl.java` | Maps opaque URIs through `nameMapping` (unmapped ones pass unchanged) and delegates to the first handler that accepts the result; if none does, I/O methods throw `IOException` "URI cannot be resolved" and `exists` returns false. `delete` passes the unmapped URI to that handler. |
| `NioFilesystemnRelativePathURIHandlerImpl.java` | Filesystem URI handler on a NIO `FileSystem`, with `urlSchema` and `rootPath`. `createOutputStream` creates parent directories. `createInputStream` calls `Files.newInputStream` with no `FileNotFoundException` check; `setAttributes` throws `FileNotFoundException` for a missing file. The class name spells "Filesystemn". |
| `StringBuilderLogger.java` | Logger that appends formatted lines to an internal `StringBuilder`. Stack traces go into a `StringWriter`. Constructors take nothing, a delegate `Logger`, or a `LogLevel`. |
