- Install [.NET Core SDK 2.0.0](https://dot.net) or later.
- In a console:
  ```PowerShell
  mkdir targets
  cd targets
  dotnet new console
  dotnet add package Bullseye
  ```
- Using your favourite text editor or IDE, add this to `targets.csproj`:
  ```xml
  <PropertyGroup>
    <LangVersion>latest</LangVersion>
  </PropertyGroup>
  ```
- Replace the contents of `Program.cs` with:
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
- Back in your console:
  ```PowerShell
  dotnet run
  ```
  <img src="https://user-images.githubusercontent.com/677704/50109696-d23abe00-0238-11e9-8b48-7f9d4a11bed8.png" width="340px" />
- For help:
  ```PowerShell
  dotnet run -- --help
  ```
