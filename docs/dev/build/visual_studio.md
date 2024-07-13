# Building in Visual Studio

## Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) ([Download](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/sdk-8.0.107-windows-x64-installer))
- [Visual Studio 2022](https://visualstudio.microsoft.com/)
  - [Visual Studio Community 2022](https://visualstudio.microsoft.com/vs/community/)
  - [Visual Studio Professional 2022](https://visualstudio.microsoft.com/vs/professional/)
  - [Visual Studio Enterprise 2022](https://visualstudio.microsoft.com/vs/enterprise/)

> [!NOTE]
> If you're using 64-bit Windows, you will need the `x64` install of the SDK. If for some reason you are using a 32-bit installation of Windows, use the `x86` install.

> [!NOTE]
> If you're new to Visual Studio, the **Community** edition is **free** and includes everything you will need.

### WinGet

`winget` is a command line package manager for Windows. It enables users to discover, install, upgrade, remove and configure applications on Windows 10 and Windows 11 computers.

```ps1
# install Visual Studio 2022 Community
winget install Microsoft.VisualStudio.2022.Community

# install the .NET 8 SDK
winget install Microsoft.DotNet.SDK.8
```

## Setup

1. After installing Visual Studio 2022, open the **Visual Studio Installer**
2. Select `Modify` on the Visual Studio 2022 installation
3. Check the `.NET desktop development` Workload
4. Select `Modify` to apply your changes

## Instructions

1. Open the Solution file (`SAM.sln`)
   - You can also open the **Solution Filter** file, `SAM_NoTests.slnf`, if you only want to load the required projects
2. Change the configuration to `x86` ([example](../img/configuration_vs.png))
   - This is a requirement to run properly since the `steamclient.dll` library SAM uses is 32-bit
3. Press <kbd>F5</kbd> start debugging
