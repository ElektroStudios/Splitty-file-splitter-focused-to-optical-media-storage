# Tests and honest verification

- Use existing `Source/Splitty.Tests` net48 MSTest 4.5.2, not xUnit or a different runtime as production substitute. Existing files: ArchiveCommandBuilderTests, ByteSizeFormatterTests, CustomSizeTests, DirectoryScannerTests, DiscCapacityTests, FolderLockTests, LocalizedResourcesTests, SplitPathsTests, SplitPlannerTests. 81 TestMethod declarations in inspected source; parametrized rows make this different from executed cases. The transcript/commit reports 191 historical tests; transcript has both 4 and 6 skipped references; final account 185 passed, 6 platform skips on Linux/.NET 8, not current net48 results. Do not claim new run or assume exact totals.
- Use Assert.ThrowsExactly for exact exceptions where appropriate, DataRow for boundary matrices; preserve independent expectations and stable seeded random tests. Verify all real projects and includes; never weaken assertions merely because Mono or another runtime differs. `LocalizedResourcesTests` validates all 34 pairs and matching placeholders, formats 6/8/27; include new resource indices and real resources in verification. The tests reference the actual application.
- `FolderLockTests` creates GUID-named temp directories, calls Unlock during cleanup, and has four Windows-only ACL tests using Assert.Inconclusive off Windows. `DirectoryScannerTests` has two Windows-only System-attribute tests. Review cleanup safety, avoid preexisting ACE loss, ensure no ACL/attribute changes escape test-owned directories. Create all test trees under unique scratch paths, verify root and identities before deletion; never use real disk roots, user paths, actual registry values or third-party programs. No symlink-following deletion. Real UI tests require STA and isolated dependencies; avoid starting Main's watcher/workers/processes simply to test pure methods.
- Add regression tests appropriate to scope: exact capacities and overflow, zero/oversized files, nested output paths and aliases, ACL recovery and preexisting rules, process ownership via fake runner, failed extraction/copy/ISO, cancellation and repeated starts, no unowned deletion, locale behavior, progress after errors. Use deterministic barriers/events rather than sleeps for concurrency. Real tool integration only explicitly authorized with trusted licensed tools and isolated staging; no licensing activation or registry writes. Read packaged binary metadata statically where useful; do not execute unknown binaries.

## Verification on Windows (PowerShell 5.1, repository root)
If static-only, do not run restore/build/test. Detect installed VS/MSBuild, NuGet, dotnet and net48 references; no automatic installation or arbitrary SDK/target changes. The current CI uses VS 2022 AppVeyor, Release and solution restore/build; Sonar explicitly disables preserialized resources. Commands below are a verification recipe, not executed results:

```powershell
$solution = 'Source\Splitty.sln'
$testProject = 'Source\Splitty.Tests\Splitty.Tests.vbproj'
$nuget = (Get-Command nuget.exe -ErrorAction Stop).Source
$msbuild = Get-Command MSBuild.exe -ErrorAction SilentlyContinue
if ($null -eq $msbuild) {
    $vswhere = Join-Path ${env:ProgramFiles(x86)} 'Microsoft Visual Studio\Installer\vswhere.exe'
    if (-not (Test-Path -LiteralPath $vswhere)) { throw 'MSBuild and vswhere not found.' }
    $found = @(& $vswhere -latest -products '*' -requires Microsoft.Component.MSBuild -find 'MSBuild\**\Bin\MSBuild.exe')
    if ($LASTEXITCODE -ne 0 -or $found.Count -eq 0) { throw 'MSBuild not found.' }
    $msbuildPath = $found[0]
} else { $msbuildPath = $msbuild.Source }
& $nuget restore $solution
if ($LASTEXITCODE -ne 0) { throw 'NuGet restore failed.' }
& $msbuildPath $solution /p:Configuration=Release /p:GenerateResourceUsePreserializedResources=false /maxcpucount
if ($LASTEXITCODE -ne 0) { throw 'Build failed.' }
$results = [IO.Path]::Combine([IO.Path]::GetTempPath(), ('Splitty-TRX-' + [Guid]::NewGuid().ToString('N')))
[void][IO.Directory]::CreateDirectory($results)
& dotnet test $testProject -c Release --no-build --logger 'trx;LogFileName=Splitty.trx' --results-directory $results
$exit = $LASTEXITCODE
$trxPath = Join-Path $results 'Splitty.trx'
if (-not (Test-Path -LiteralPath $trxPath)) { throw "TRX missing; exit code $exit." }
[xml]$trx = Get-Content -LiteralPath $trxPath -Raw
$counters = $trx.SelectSingleNode("//*[local-name()='ResultSummary']/*[local-name()='Counters']")
if ($null -eq $counters) { throw 'TRX counters missing.' }
$counters.OuterXml
if ($exit -ne 0 -or [int]$counters.executed -eq 0 -or [int]$counters.failed -gt 0) { throw 'Test verification failed.' }
if ([int]$counters.passed -ne [int]$counters.total) { Write-Warning 'Not every case passed; inspect TRX for skipped, inconclusive or other outcomes.' }
```

- Report actual commands, target, toolchain, exit codes, warnings, and total/executed/passed/failed/not-executed/inconclusive counters (inspect UnitTestResult outcomes as needed). Zero tests or compilation only is not a test pass. Never use stale --no-build outputs, a net8 port, fake WinForms or mocked ACLs as proof of real Windows behavior. A temporary portable test harness may be useful if authorized; keep substitutions out of delivered source and label its limitations. The recipe is for an agent/CI session, not an interactive pause script.
- Manual matrix if relevant: English/Spanish; all disc profiles/custom units, invalid pasted values, Copy/ISO/archives, huge/empty/oversized/zero-byte input, UNC/long path, disk-full/access denied, watcher reselection, repeated operation, Stop and close while child tools run, ACL before/after and actual output verification. Use isolated test fixtures and authorized tools only. Verify native DWM, designer, focus, progress, taskbar and DPI on actual Windows. Measure CPU, allocation, latency and responsiveness before claiming improvements.
