To install mccBuild you can either use the [.NET Core 1.0](https://github.com/dotnet/core) framework which supports Linux, OSX and Windows or the [.NET Framework 4.6](https://www.microsoft.com/de-de/download/details.aspx?id=48130) which only supports Windows.

Download the latest release [here](https://github.com/minekrexx/mccBuild/releases).

If you use .NET Core, copy the mccBuild.dll file to your project's location and use `dotnet mccBuild.dll YOURFILE.mcc`.
If you use the .NET Framework, you can add the folder with the mccBuild.exe file to your $PATH and then use `mccBuild YOURFILE.mcc` to build your project.