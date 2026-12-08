# AGENTS.md

This file provides guidance to coding agents working in this repository.

## Project Overview

Sourcy is a C# Source Generator library that provides compile-time static properties for file paths within a repository. It generates strongly-typed paths to files and directories, avoiding relative path issues and machine-specific absolute paths.

The project consists of multiple NuGet packages:
- **Sourcy.Core**: Core functionality and base classes (`EnableSourcyAttribute`, base generator logic)
- **Sourcy**: Meta-package combining all generators
- **Sourcy.Git**: Generates Git root directory and branch name properties via `git` CLI
- **Sourcy.DotNet**: Locates `.csproj`/`.fsproj`/`.vbproj` projects and `.sln`/`.slnx`/`.slnf` solutions
- **Sourcy.Node**: Finds Node projects by locating `package-lock.json` or `yarn.lock` files
- **Sourcy.Docker**: Locates `Dockerfile`s in the repository
- **Sourcy.Pipeline**: ModularPipelines-based build/test/package/publish automation
- **Sourcy.Tests**: TUnit test suite that verifies all source generators

## Build and Test Commands

```bash
# Build the entire solution
dotnet build

# Run all tests
dotnet test

# Run the pipeline (build, test, pack, publish to local NuGet)
cd Sourcy.Pipeline
dotnet run -c Release

# Run a single test class
dotnet test --filter "FullyQualifiedName~DotNetTests"

# Run a specific test method
dotnet test --filter "FullyQualifiedName~DotNetTests.Can_Find_Projects"
```

## Architecture

### Source Generator Design

All generators inherit from `BaseSourcyGenerator` (in Sourcy/BaseSourcyGenerator.cs) which implements `IIncrementalGenerator`. The base class:
- Locates the repository root using MSBuild-based detection (preferred) or C# fallback
- Provides utilities for generating source code with `GetSourceText()`
- Implements name collision handling via `Distinct()` method for duplicate file names

#### Root Directory Detection

Sourcy uses a two-tier approach to find the repository root:

**Tier 1: MSBuild-based detection** (in `Sourcy.Core/build/Sourcy.Core.props`)
Uses MSBuild property functions at evaluation time. Priority order:
1. `.sourcyroot` - Explicit marker file (highest priority)
2. `.git` - Uses `System.IO.Directory.Exists` and `System.IO.File.Exists` to find `.git` as either directory (normal repos) or file (worktrees/submodules), walking up to 10 parent directories
3. `global.json` - .NET SDK convention
4. `Directory.Build.props` - MSBuild convention (checked last as nested projects may have their own)

**Tier 2: C# fallback** (in `BaseSourcyGenerator.GetRootDirectory()`)
If MSBuild detection fails, the generator walks up the directory tree checking for the same markers.

**Custom Root Override:**
Users can explicitly set the root path in their project file:
```xml
<PropertyGroup>
  <SourcyRootPath>C:\path\to\root</SourcyRootPath>
</PropertyGroup>
```

**Git Worktrees and Submodules:**
Sourcy correctly handles git worktrees and submodules where `.git` is a file (not directory) containing a `gitdir:` reference

Each generator implements `Initialize(SourceProductionContext context, Root root)`:
- **Sourcy.Git**: Executes `git` commands via CliWrap with Polly retry logic to get root directory and branch name
- **Sourcy.DotNet**: Enumerates all project/solution files and generates static properties in `Sourcy.DotNet.Projects` and `Sourcy.DotNet.Solutions` classes
- **Sourcy.Docker**: Similar pattern for Dockerfiles
- **Sourcy.Node**: Similar pattern for Node projects

Generated code is placed in the `Sourcy` namespace (or sub-namespaces like `Sourcy.DotNet`) and provides `FileInfo` or `DirectoryInfo` objects.

### Packaging and Dependencies

- Uses **Central Package Management** (Directory.Packages.props)
- Source generator packages use `netstandard2.0` targeting
- Test project uses `net8.0`
- Generators mark dependencies as `PrivateAssets="all"` and include them in the analyzer output path
- See Sourcy.Git.csproj for example of bundling dependencies (CliWrap, Polly) with generators using `GetDependencyTargetPaths` MSBuild target

### Pipeline Architecture

Sourcy.Pipeline uses ModularPipelines framework with these key modules:
1. **NugetVersionGeneratorModule**: Generates version numbers (GitVersion)
2. **RunUnitTestsModule**: Runs test suite
3. **PackProjectsModule**: Packs all NuGet packages
4. **PackageFilesRemovalModule**: Cleans up old packages
5. **PackagePathsParserModule**: Parses package output paths
6. **CreateLocalNugetFolderModule** / **AddLocalNugetSourceModule** / **UploadPackagesToLocalNuGetModule**: Sets up local NuGet feed for testing
7. **TestNugetPackageModule**: Tests the generated packages
8. **UploadPackagesToNugetModule**: Publishes to nuget.org (only in non-dev environments)

Configuration via appsettings.json, user secrets, and environment variables (see Settings/NuGetSettings.cs).

## Important Conventions

### Source Generator Constraints
- Generators target `netstandard2.0` (Roslyn requirement)
- Must be incremental generators (`IIncrementalGenerator`)
- Cannot perform async operations in `Initialize` - Sourcy.Git works around this by calling `.GetAwaiter().GetResult()`
- All dependencies must be bundled with the generator in the `analyzers/dotnet/cs` package path

### Testing
- Tests use TUnit framework (not xUnit or NUnit)
- Tests reference generators as analyzers: `OutputItemType="Analyzer" ReferenceOutputAssembly="false"`
- Tests verify generated static properties exist and point to correct file system locations

### Name Collision Handling
When multiple files share the same name (e.g., `src/Api/Api.csproj` and `tests/Api.Tests/Api.csproj`):
- Sourcy generates unique names based on relative paths
- Example: `Api` becomes `src__Api` and `tests__Api_Tests`
- Implementation in `BaseSourcyGenerator.Distinct()` method

## CI/CD

GitHub Actions workflow (.github/workflows/dotnet.yml):
- Runs on push/PR to main branch
- Executes `dotnet run -c Release` in Sourcy.Pipeline directory
- Caches NuGet packages
- Publishes packages when `publish-packages` input is true (workflow_dispatch only)
- Uses GitVersion for semantic versioning

## Pull request reviews

- Changes that only edit documentation (including agent instructions and skills), code comments, or both can be pushed straight to `main` without a PR or review cycle, including when that bypasses the PR and status-check rules on `main`. Read the full diff first: every changed line must be documentation text or a comment. Comments that tools act on (such as `// @ts-ignore` or `// ReSharper disable`), docs-site code, configuration and dependencies, and workflow files are not included. Run the checks that cover the changed files first (for example the docs build, or a compile for XML doc comments), rebase on the latest `origin/main`, and never force-push. A change that also touches anything else goes through a PR.
- Resolve each PR review thread, whether a human or a bot opened it, as soon as you have dispositioned it: the fix is pushed to the PR head and your reply names the commit, or your reply pushes back on the finding with evidence. Leave a thread open only while it has no disposition. If the reviewer replies after your disposition, unresolve the thread and handle the reply.

## Autonomous self-improvement

Treat every problem you notice as work to act on, whether you find it while testing, developing, reading code, reviewing, or doing anything else. Examples include bugs, flaky or failing tests, incorrect docs, misleading comments, broken tooling, and gaps in these instructions.

- If the fix is trivial and low-risk, fix it as part of the current work and mention it in the PR description.
- If the fix is out of scope for the current work, raise a GitHub issue at the point you discover it so it can be fixed later. Include what you saw, where you saw it (file and line, command, or CI run), how to reproduce it, and the expected behavior. Search existing issues first, and add to a matching issue instead of opening a duplicate. Write it as [Writing issues](#writing-issues) describes.
- Do not ignore a problem because it existed before your change or is unrelated to it.

### Writing issues

Every issue must be understood by a reader who has never seen Sourcy, from its title and first paragraph alone. This matters most in another project's repository: its maintainers do not know our code, terms or constraints, and an issue they cannot follow gets ignored or closed.

- **Title:** the observed problem or the requested capability in that project's own API terms, for example "`BasicPublishAsync` rejects `ReadOnlyMemory<byte>` header values". No Sourcy names or shorthand.
- **Summary first:** open with two or three plain sentences: what happens, what you expected, and why a user of that project would care. Details come after.
- **Their vocabulary, not ours:** do not use Sourcy's internal type, component or decision names, or our own targets and budgets; say what the code does instead. Use the project's issue template when it has one.
- **Short sections:** Summary, Reproduction, Expected and actual, Environment (exact versions); for a feature, Proposal instead of Expected and actual. The reproduction is minimal and self-contained, never needs Sourcy, and source links are pinned to the tag you checked.
- **One ask, stated once:** one problem per issue. End with a direct question or request, not a menu of options.
- **Cut what the maintainer does not need to act:** investigation narrative, hedging, our workarounds, local paths, worktree names, internal CI details. Mention Sourcy once, at the end, with a link to the tracking issue.
- **Check before filing:** search the project's open and closed issues, and its `main` branch and unreleased release notes, not only the version we use.
- **Reread as the maintainer:** could they tell within 30 seconds what is wrong and what you are asking? If a maintainer says an issue is unclear, rewrite the body in place, then reply with a short plain summary.
