Okay, so we have code that can consume the SysML model and the deserialized SysML model. Now what?

# Transpile!
Now, we tie it all together, referring back to the `MtconnectTranspiler` using the `XmiTranspiler`. But, first we should prepare a few options.

## TranspilerOptions
These options mostly provide a setup for the environment for the output.

```c#
const string projectPath = "C:\MTConnectTranspiler\transpiled"; // just an example path

var options = new TranspilerOptions();
// You can technically transpile multiple things in one run. It's all going to use the same version of the SysML model
// Note: Transpiler is the implemented type of ITranspilerSink
options.Transpilers.Add(new Transpiler(System.IO.Path.Combine(projectPath, "CSharp"));
```

## XmiTranspiler
The real work starts with the `XmiTranspiler` which is capable of deserializing the provided SysML model and triggering the `ITranspilerSink.Transpile` method.

```c#
// ... create options

// Get a reference to a Release of the SysML model on GitHub
var gitUrl = MtconnectTranspiler.Contracts.MTConnectHelper.BuildModelUri(MtconnectTranspiler.Contracts.MTConnectVersions.v2_1);

using (var cancellationSource = new CancellationTokenSource())
using (var transpiler = new XmiTranspiler(options)
{
  var task = transpiler.TranspileAsync(gitUrl, cancellationSource.Token);

  // Idk, twiddle your thumbs while the Task completes?
}
```

In the case of the C# Transpiler sink, all of the `.cs` files would be created in the `C:\MTConnectTranspiler\transpiled\CSharp\` folder. However, it's up to the implementation of `ITranspilerSink`.