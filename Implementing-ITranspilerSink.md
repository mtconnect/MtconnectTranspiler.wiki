The `MtconnectTranspiler` project relies on others to provide the core library with the code to transpile the SysML model into other things. This "sink" method allows others to then use the transpiled output for other purposes, even other transpiler "sinks".

Implementing a new `ITranspilerSink` is pretty straight forward because half the work is already done with the deserialization of the SysML model, the rest is open and up to you. The goal is simple, consume the `MTConnectModel` and turn it into something else. Or, don't, it's entirely up to you at this point...

```c#
public class Transpiler : ITranspilerSink
{
  public Task<string> Transpile(MTConnectModel model)
  {
    // Do some transpiling here
    // ... or don't, the core library really doesn't care.


    // In fact, we'll probably deprecate the return of Task<string>. Not sure where we were going with that...
  }
}
```

An example transpiler is included in the repo with the C# transpiler, which converts the SysML model's Enumerations and Classes into C# `Enum`s and `class`es.