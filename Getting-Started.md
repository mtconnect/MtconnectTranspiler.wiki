# Components of the transpilation process
The process of transpiling the SysML model involves several components:

 1. An XML document of the SysML model
 2. `MtconnectTranspiler`, the core deserializer into the contextual model
 3. `ITranspilerSink` implementation, the code doing the work turning SysML into something else (like C#)

```mermaid
sequenceDiagram
  participant SysML
  participant MtconnectTranspiler
  participant ITranspilerSink
  participant Output
  SysML->>MtconnectTranspiler: deserialize
  MtconnectTranspiler->>ITranspilerSink: contextual model
  ITranspilerSink-->>MtconnectTranspiler: lookup references
  ITranspilerSink->>Output: compile
```
