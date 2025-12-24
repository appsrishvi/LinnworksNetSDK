# Linnworks .NET SDK

A comprehensive .NET SDK for integrating with the Linnworks e-commerce platform.

## Overview

The LinnworksMacro package provides complete access to Linnworks APIs and automation capabilities for .NET applications. This package includes all necessary components for working with Linnworks:

- **LinnworksAPI** - Core Linnworks API functionality
- **LinnworksAPI2** - Extended API v2 with OpenAPI support
- **LinnworksMacroHelpers** - Utility library for Macro development
- **LinnworksMacro** - Main package with automation and scripting support

## Installation

Install the package via NuGet Package Manager:

```bash
dotnet add package LinnworksMacro
```

Or via Package Manager Console:

```powershell
Install-Package LinnworksMacro
```

## Compatibility

- **Target Framework**: .NET Standard 2.0
- **Compatible with**: 
  - .NET Framework 4.6.1+
  - .NET Core 2.0+
  - .NET 5+
  - .NET 6, 7, 8, 9, 10+

## Building from Source

```bash
cd Linnworks/src/netcore
dotnet restore
dotnet build
```

## Creating NuGet Package

```bash
cd LinnworksMacro
dotnet pack --configuration Release
```

The package will be generated in `bin/Release/` directory.

## Usage

```csharp
using LinnworksMacro;
using LinnworksAPI;
using LinnworksAPI2;

// Your Linnworks integration code here
```

## Repository

[https://github.com/LinnSystems/LinnworksNetSDK](https://github.com/LinnSystems/LinnworksNetSDK)

## License

MIT License

## Support

For issues and questions, please visit the [GitHub repository](https://github.com/LinnSystems/LinnworksNetSDK/issues).
