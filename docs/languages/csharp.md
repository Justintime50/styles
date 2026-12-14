# CSharp

## Tools

- **Coverage:** [coverlet](https://github.com/coverlet-coverage/coverlet)
- **Docs:** [DocFX](https://github.com/dotnet/docfx)
- **Linter:** [dotnet format](https://docs.microsoft.com/en-us/dotnet/core/tools/dotnet-format) and [StyleCop.Analyzers](https://github.com/DotNetAnalyzers/StyleCopAnalyzers)
- **Security:** [Security Code Scan](https://github.com/security-code-scan/security-code-scan)
- **Tests:** [xUnit](https://github.com/xunit/xunit)
- **VCR:** [EasyVCR](https://github.com/EasyPost/easyvcr-csharp)

## Styles

- Turn on `<Nullable>enable</Nullable>` and set `<LangVersion>latest</LangVersion>` in every project, including tests
- Run `dotnet format --check` plus StyleCop.Analyzers for linting, and reference StyleCop only in a dedicated `Linting` build configuration so normal builds and consumers don't carry it
- Install CLI tools as local dotnet tools (`dotnet tool install --local`, `dotnet tool run`)
- Target libraries at `netstandard2.0` plus every supported .NET version
