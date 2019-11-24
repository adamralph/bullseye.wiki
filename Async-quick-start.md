Follow the [sync quick start](https://github.com/adamralph/bullseye/blob/master/README.md#quick-start) but use this code instead:

```C#
using System.Threading.Tasks;
using static Bullseye.Targets;

class Program
{
    static async Task Main(string[] args)
    {
        Target("default", async () => await System.Console.Out.WriteLineAsync("Hello, world!"));
        await RunTargetsAndExitAsync(args);
    }
}
```
