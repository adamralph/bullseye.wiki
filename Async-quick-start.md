- Install [.NET Core SDK 2.0.0](https://dot.net/core) or later.
- In a console:
  ```PowerShell
  mkdir targets
  cd targets
  dotnet new console
  dotnet add package Bullseye -v 1.0.0-alpha0002
  ```
- Add to `targets.csproj`:
  ```xml
  <PropertyGroup>
    <LangVersion>latest</LangVersion>
  </PropertyGroup>
  ```
- Replace `Program.cs`:
  ```C#
  using System.Threading.Tasks;
  using static Bullseye.Targets;

  class Program
  {
      static async Task<int> Main(string[] args)
      {
          Add("default", () => System.Console.Out.WriteLineAsync("Hello, world!"));
          return await RunAsync(args);
      }
  }
  ```
- In a console:
  ```PowerShell
  dotnet run
  ```
  <img src="https://raw.githubusercontent.com/adamralph/assets/master/bullseye-hello-world-output.png" width="384px" />
- For help:
  ```PowerShell
  dotnet run -- --help
  ```
