# Historical evidence and outstanding audit candidates

## Evidence and filtering
- Baseline: master `4e9acb554d48f1539aeef74ac543b8b413b3547e`. Main refactor `2be7405ea1741ef4b3c3ff82989582c1aab4c38b` (v1.8) includes the complete commit body and agrees with Docs/CHANGELOG.md on major changes. Historical `09bb0b2` added System.Resources.Extensions, which is not present in the current main project. `cc4b7e6` restored missing 7-Zip DLL resources; do not drop those entries accidentally. README changes do not override the actual SplitMode implementation.
- Original supplied 105-line conversation relates to Splitty throughout. Extract requirements and historical bugs, not unverified claims about implementation or test results. No other repository's specific rules are imported. General coding standards are deliberately shared in full. Code/projects/tests are authoritative for current behavior; a comment, historical assistant claim or changelog alone is not proof a bug is fixed.

## Regression checklist from v1.8
| Previous regression | Required guard |
|---|---|
| Replaced whole source ACL, left permanent allow rule | No broad ACL replacement/removal; preserve owned lock/release and original permissions. |
| Added overlapping FileSystemRights flags | Or, correct aliases, no unintended read/traverse deny. |
| Source remained locked on failure | Cleanup on every exit, report and retain recovery state when unlock fails. |
| Selected capacity shrank on repeated ISO runs | Subtract fixed overhead once from a local value. |
| First oversized file skipped Disc 1 | First disc always starts at 1 for nonempty plan. |
| Empty/missing folder and PowerISO failures retried indefinitely | No ISO for empty plan; bounded 3 attempts and errors/cancel. |
| Copy and archiver errors reported as success | Propagate accurate terminal status, preserve partial output. |
| UNC path crash | Preserve root/tail parsing and drive-path compatibility. |
| Malformed/huge custom size and comma under English culture | Invariant Decimal parse and bounds, never interpret 1,5 as 15. |
| Wrong disk family label on language switch / custom unit always English | Central update and paired resources. |
| Multiple reload questions per event | Attach handlers once; guard/coalesce and reconcile actual path. |
| Inaccessible subfolders counted as zero | Propagate read errors; skip only intended hidden+system subdirectories. |
| 1 PB+ display blank | Preserve PB/EB units and formatter tests. |
| Absolute TextBoxHint.dll HintPath | Relative References path. |
| Busy-wait high CPU | Avoid active polling; existing sleeps are mitigation, not a general async architecture. |

## Open candidates from static inspection (not reproduced)
1. High: shared predictable temporary executable/DLL names reused if present, extraction failures ignored, cleanup deletes unrelated names and misses actual 7z.dll. Track per-run owned resources and trusted tool provenance; review embedded commercial licensing/registry-write behavior, never reproduce registration data or execute it during tests.
2. High: `Kill_Process` terminates first same-name process without ownership, FormClosing calls Thread.Abort and End, archive cancellation can exit polling before the actual process ends. Establish cooperative state, process identity and recovery. No tests against real user processes.
3. High: FolderLock's AddAccessRule/RemoveAccessRuleSpecific may merge existing ACEs; `Interlocked.Exchange` clears recovery path before successful unlock; abort between Lock and assignment can strand a deny. Preserve unrelated ACLs, prove exact restoration in isolated tests, don't treat v1.8 as crash-proof. Lock applies only to Copy/ISO, not archive modes; ACL is not a stable snapshot.
4. High: existing ISO deleted before replacement and staging folder recursively deleted after tool success without verifying artifact or ownership. Copy overwrites existing files. Stale output or input/output aliases can cause data loss. Validate containment and existing outputs at write boundary; use run-owned staging, verification and explicit collision policy.
5. High: scanner follows ordinary reparse points without a cycle/containment guard; SplitPaths only lexical comparisons (relative/alias/.. bypass). Real path safety differs from string tests. Source size/order can change before copying; check stale plans and inaccessible files.
6. Medium/high: `Run_Process` does not dispose Process, waits indefinitely and unused redirection reads wrong stream twice after waiting. Fix deadlock/exit/error semantics if touching; active call sites use no redirected capture.
7. Medium: displayed disc estimate uses ceiling total/capacity while planner sequentially packs, overhead/oversized files differ; archive glob counts stale output, SFX executable not matched. Zero-byte entry after oversized file contradicts literal “alone” comment. Test rather than guess.
8. Medium: shared flags and cross-thread reads of textbox/progress controls, synchronous scans and DoEvents/Invoke can cause races, freezes or reentrancy. Watcher only responds to selected events, reset does not clearly disable previous watcher. Preserve one active operation and coherent UI state.
9. Medium: error path may skip temp cleanup; ignored resource writes and extraction exit codes can lead to stale binaries. ISO capacity <=0 not validated until planning after some side effects. Cancellation/cleanup failures must not be hidden by success or overwriting primary error.
10. Medium: `SetProcessWorkingSetSize` legacy 32-bit sizes and return declaration warrant ABI review (SIZE_T and BOOL); do not force memory trim for performance. DWM title bar fallback only, no full theme. Review generated grayscale image lifetime, shared resource ownership, taskbar interop.

These candidates guide focused review; they are not instructions to silently change unrelated code or evidence that a specific failure occurred. Fix with targeted tests and authorization; keep safety requirements stricter than flawed legacy behavior.
