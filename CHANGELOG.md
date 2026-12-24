# Changelog

Each release has a `## [version]` section. When a `v*.*.*` tag is pushed, the Publish workflow copies that section into the GitHub release, and it fails if the section is missing.

## [Unreleased]

## [7.0.1]

### Changed

- The Dynamitey dependency is [Dynamitey.Community 4.0.1](https://www.nuget.org/packages/Dynamitey.Community/4.0.1). Target frameworks stay `netstandard2.0` and `net10.0`. 7.0.1 is still the last line that supports .NET Standard 2.0.

### Fixed

- Activate constructors in Dynamitey.Community 4.0.1 write private readonly fields instead of calling virtual setters ([dynamitey-community/dynamitey#167](https://github.com/dynamitey-community/dynamitey/pull/167)).
- `InvokeConstructor` on a collectible struct with more than 14 arguments no longer throws `NotSupportedException`. Dynamitey.Community 4.0.1 emits those delegate types into a collectible assembly, and `ClearCaches` drops them ([dynamitey-community/dynamitey#171](https://github.com/dynamitey-community/dynamitey/pull/171)).

### Docs

- 7.0.0 is documented as the last release that supports .NET Standard 2.0, which covers .NET Framework 4.6.1 through 4.8.1. 8.0.0 follows Dynamitey.Community 5.0.0 and drops that target. The target date is 10 November 2026 (#108).

## [7.0.0]

### Breaking

- The Dynamitey dependency is [Dynamitey.Community 4.0.0](https://www.nuget.org/packages/Dynamitey.Community/4.0.0). The `Dynamitey` package id stays at 3.0.3. The namespace is still `Dynamitey`. The assembly name is `Dynamitey.Community`. `Dyn.namedArg`, `Dyn.staticContext`, and `Dyn.staticTarget` return types from that assembly. A project that also references `Dynamitey` 3.0.3 gets `CS0433`. Target frameworks stay `netstandard2.0` and `net10.0` (#130).

### Fixed

- `Dyn.tryGet` and `Dyn.exists` on a null target return `None` and `false`. `Dyn.explicitConvert` and `explicitConvertTo` of null follow `implicitConvert` (null for a reference result type; a value type still fails). `Dyn.set` on a null target still throws `NullReferenceException` (#111).
- Calls with 15 or more arguments no longer throw `TypeLoadException` from Dynamitey 3.0.3. That call site is fixed in Dynamitey.Community 4.0.0.

### Docs

- Caveats document 15-argument `TypeLoadException` on 6.0.0, C# optional parameters, and `tryGet` / `exists` on a null target (#110, #111, #130).
- Copilot leftovers from the 6.0.0 docs pass: why.md examples, operators void `Add`, release checklist, XML docs for `Direct` / `!?` / Operators, DocFX theme alerts and link RGB, SECURITY.md triggers, VS Code task, changelog wording (#114–#126).

## [6.0.0]

### Breaking

- Target frameworks are now `netstandard2.0` and `net10.0`. `net45` and `netstandard1.6` are dropped; `netstandard2.0` still covers .NET Framework 4.6.1+ and modern .NET.
- Minimum dependency versions are raised: FSharp.Core 4.7.2 (was 4.2), Dynamitey 3.0.3 (was 2.0), Microsoft.CSharp 4.7.0 (was 4.6.0). FSharp.Core is kept deliberately low so consumers on older F# toolchains can still use the package (#80).

### Added

- `Dyn.tryGet` and `Dyn.exists`: look up a member as `'T option`, or test for it, without throwing on a missing-member binder exception. Conversion failures and throwing getters still throw (#42, #43, #118).

### Build, security, and docs

- Build moved to the .NET 10 SDK. CI runs on Linux, Windows, and macOS with warnings as errors, analyzers, and a coverage gate (#31).
- NuGet publishing runs from a tag-triggered workflow (#45).
- Added a security policy, code scanning, and OpenSSF Scorecard. Actions are pinned to commit SHAs, and NuGet restore uses lock files (#36, #39, #41, #70).
- Documentation moved from FAKE and FSharp.Formatting to a DocFX site on GitHub Pages. README examples are compiled as tests (#47, #51, #53).
- XML documentation on `Dyn`, the operators, and `SymbolicString` so API-reference summaries describe what each member does (#49).
- Pull-request checks no longer show skipped deploy / full-OSV / nuget-push jobs, or an ignored Scorecard SARIF check (#98).

## [5.0.1.268] - 2019-10-03

- Packages the `netstandard2.0` target together with its dependencies.
- Adds SourceLink and a symbols package (snupkg).

## [5.0.0.25] - 2019-09-11

- Handles more corner cases for dynamic invocation.
- Rewrite of `Dyn` module functions favoring piping (`|>`).
- Adds a .NET Standard 2.0 target.

## [4.0.3.130] - 2018-04-05

- Adds a .NET Standard version.
- Adds the `Dyn` helper module.
- Adds new dynamic operators.
