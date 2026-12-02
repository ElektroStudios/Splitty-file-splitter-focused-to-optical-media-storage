# Repository map and project-specific standards

## Verified baseline
- Repository: https://github.com/ElektroStudios/Splitty-file-splitter-focused-to-optical-media-storage ; master at `4e9acb554d48f1539aeef74ac543b8b413b3547e`, 26 commits inspected. v1.8.0.0. The supplied snapshot matches 27 selected remote blobs (raw or CRLF-to-LF normalized Git hashes). Reinspect current checkout before using these observations; the pinned baseline is historical evidence, not a required reset target.
- `Source/Splitty.sln`; classic WinForms `Source/Splitty/Splitty.vbproj`, .NET Framework 4.8, AnyCPU, Prefer32Bit=False, WinExe, root namespace Splitty, startup `Splitty.My.MyApplication`. `Source/Splitty.Tests/Splitty.Tests.vbproj` SDK-style net48, MSTest 4.5.2, Microsoft.NET.Test.Sdk 18.11.0, Microsoft.NETFramework.ReferenceAssemblies 1.0.3 (private). Retain MSTest, not xUnit migration.
- Main project has no PackageReference or packages.config in this snapshot. Six checked-in DLLs in `References/`: CButtonLib, CodeVendor.Controls, gLabel, Ookii.Dialogs, ProgBar, TextBoxHint. Keep relative HintPaths, resources and dependencies; do not assume current Ookii NuGet APIs. Do not replace proprietary/legacy controls solely to build on Linux.
- Main project explicitly sets `GenerateResourceUsePreserializedResources=false`; Sonar MSBuild also passes false. Test project property is true and its comment mentions System.Resources.Extensions, but the main project no longer references that package. Do not reintroduce it based on the old commit `09bb0b2` or the stale comment. No wholesale package or project conversion without a request.
- Legacy global Option Strict Off / Option Infer On (Explicit On, Binary compare); the extracted Core and tests explicitly use Strict On / Explicit On / Infer Off. New/changed code follows the complete standing standards, without blindly flipping project-level options or rewriting legacy designer code. Existing English/Spanish UI localization is an explicit exception to English-only strings.

## Source layout (relative to Source/Splitty)
| Location | Role |
|---|---|
| `Core/DiscCapacity.vb` | DiscType and exact byte capacities, ceiling estimate |
| `Core/CustomSize.vb` | CustomSizeUnit, decimal input and key filtering |
| `Core/ByteSizeFormatter.vb` | binary units, culture-aware display |
| `Core/DirectoryScanner.vb` | SourceFileEntry, iterative file traversal and size |
| `Core/SplitPlanner.vb` | PlannedFile, sequential allocation |
| `Core/SplitPaths.vb` | Windows path manipulation and disc paths |
| `Core/ArchiveCommandBuilder.vb` | SplitMode, pure argument builders and volume patterns |
| `Core/FolderLock.vb` | temporary current-user deny rule |
| `Core/NativeMethods.vb` | DwmSetWindowAttribute declaration |
| `UserInterface/Main.vb` | directory selection, watcher, modes, workers, process execution, cancellation, progress, ACL orchestration |
| `UserInterface/About.vb` | About dialog and dark title bar |
| `My Project/Resources.resx` and `.Designer.vb` | paired translations, images and embedded third-party binary resources |
| `My Project/Settings.settings`, `Settings.Designer.vb`, `app.config` | application version label |
| `Resources/x86`, `Resources/x64` | bundled archives/executables and packer batch files; inspect as data, not execute |

- Main and About have designer and resx counterparts. Main coordinates extracted pure logic; avoid moving control dependencies into Core. Register new/moved VB files explicitly in the classic project and verify dependent resource entries. Tests use SDK default includes. Preserve designer loadability, existing custom controls and namespace names.
- Preserve the repository's existing encoding/line endings (most hand-written VB files UTF-8 BOM CRLF). Apply the standing general rules with Splitty-specific exceptions: exact byte counts in algorithms/command arguments, existing ByteSizeFormatter output contract, and localized strings. This is a GUI application, not an interactive CLI requiring a final pause.
