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
  <img src="https://user-images.githubusercontent.com/677704/44547332-084cb300-a71b-11e8-974b-5f16975c3d75.png" width="384px" />
- For help:
  ```PowerShell
  dotnet run -- --help
  ```
