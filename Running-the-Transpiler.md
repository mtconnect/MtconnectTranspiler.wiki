Okay, so we have code that can consume the SysML model and the deserialized SysML model. Now what?

# Transpile!
Now, we tie it all together, referring back to the `MtconnectTranspiler` using the `TranspilerDispatcher`. But, first we should prepare a few options.

## TranspilerDispatcherOptions
These options mostly focus on providing a means of constructing the `XmiDeserializer`. The `XmiDeserializer` can be constructed two ways:
 1. `FromFile`: Provide a reference to the filepath to create a `XmlDocument`.
 2. `FromXml`: Provide raw XML to create a `XmlDocument`.

### FromFileOptions
This implementation of `TranspilerDispatcherOptions` allows you to specify the `Filepath` from which the `XmiDeserializer` should be constructed, using the `XmiDeserializer.FromFile` method.

### FromGitHubOptions
This is a unique implementation of `TranspilerDispatcherOptions` that allows you to specify the [Release Tag](https://github.com/mtconnect/mtconnect_sysml_model/tags) of the release you wish to reference and download the `Model.xml` from GitHub. By default, if `latest` is referenced, then the `Model.xml` will be dynamically downloaded based on whichever Release is tagged as *Latest* on GitHub.

## TranspilerDispatcher
The real work starts with the `TranspilerDispatcher` which is capable of deserializing the provided SysML model and triggering the `ITranspilerSink.Transpile` method.

```c#
// Uses Microsoft.Extensions.Logging for the LoggerFactory and ILogger
// Uses the Consoul library for color formatting
var logger = LoggerFactory.Create((o) => o.AddConsoulLogger()).CreateLogger<TranspilerDispatcher>();

var options = new FromGitHubOptions() { GitHubRelease = "latest" };

using (var cancellationSource = new CancellationTokenSource())
using (var dispatcher = new TranspilerDispatcher(options, logger))
{
  dispatcher.AddSink(new Transpiler()); // This references the ITranspilerSink we made earlier

  var task = Task.Run(() => dispatcher.TranspileAsync(cancellationSource.Token)).ContinueWith((t) => cancellationSource.Cancel());

  // We'll leverage Consoul to help make this pretty. The ContinueWith above helps make sure the Consoul.Wait goes away when the task is done.
  Consoul.Wait(cancellationToken: cancellationSource.Token);

  if (task.IsCompletedSuccessfully) {
    Consoul.Write("Success!", ConsoleColor.Green);
  } else {
    Consoul.Write("Aborted!", ConsoleColor.Red);
  }
}
```

It's not required to use the `TranspilerDispatcher`, but it can make it easier than sourcing the `XmiDeserializer` yourself and it allows you to handle more than one sink from the same source.