The `MtconnectTranspiler` project relies on others to provide the core library with the code to transpile the SysML model into other things. This "sink" pattern allows others to then use the transpiled output for other purposes, even other transpiler "sinks".

Implementing a new `ITranspilerSink` is pretty straightforward because half the work is already done with the deserialization of the SysML model, the rest is open and up to you. The goal is simple, consume the `MTConnectModel` and turn it into something else. Or, don't, it's entirely up to you at this point...

```c#
public class Transpiler : ITranspilerSink
{
  public void Transpile(MTConnectModel model, CancellationToken cancellationToken = default)
  {
    // Do some transpiling here
    // ... or don't, the core library really doesn't care.

    // Remember to pay attention to the cancellationToken if this is going to be a long operation.
  }
}
```

See the [C# Transpiler](https://github.com/mtconnect/MtconnectTranspiler.Sinks.CSharp) as a good example. It is capable of converting the SysML model's Enumerations and Classes into C# `Enum`s and `class`es.