---
name: splitty
description: "Mandatory project skill for Splitty, a VB.NET .NET Framework 4.8 Windows Forms utility for distributing files into optical-media-sized folders, archives and ISO images. Use for any work on Splitty: capacity calculation, sequential split planning, directory scanning, ACL locking, external archivers, cancellation, bilingual UI, MSTest, reviews, packaging or releases. Activar también para correcciones, pruebas, mejoras y auditorías del repositorio Splitty."
---

# Splitty engineering protocol

## Mandatory workflow
1. Identify the actual checkout/upload and scope, and inspect current projects, callers, tests and relevant history. Never restore obsolete code from a transcript. Explicit current instructions take precedence over defaults. Do not import project-specific rules from another repository.
2. Read [coding-standards.md](references/coding-standards.md) completely before writing or modifying code, tests or scripts. Then read [repository-and-standards.md](references/repository-and-standards.md) and [lessons-and-regressions.md](references/lessons-and-regressions.md). Read every other reference implicated by the change.
3. Preserve the existing observable contracts, including both UI languages, capacity constants, file layout, split modes and compatibility with net48. Separate genuine bugs and improvement candidates from intended behavior; never preserve an unsafe implementation merely because it exists.
4. Analyze data ownership, ACL ownership, path containment, output collisions, process identity, cancellation, error paths and UI thread affinity before changing any workflow that writes files or launches tools. Use isolated synthetic fixtures; never modify a user's actual input folder for testing.
5. Keep changes scoped. Prefer testable Core logic and minimal form coordination changes. Add targeted regression tests for changed behavior; do not weaken existing assertions to obtain a green run.
6. Follow [testing-and-verification.md](references/testing-and-verification.md). Honor static-only instructions; otherwise run appropriate available checks. Do not invoke real archivers, change live ACLs/registry settings or terminate unrelated processes as a side effect of testing.
7. Deliver according to [delivery-and-release.md](references/delivery-and-release.md), with English commit title/body for code changes. Report in Spanish. Do not commit or push without explicit authorization.

## Reference map
| Topic | Reference |
|---|---|
| Complete standing engineering conventions | [coding-standards.md](references/coding-standards.md) |
| Real layout, framework and dependencies | [repository-and-standards.md](references/repository-and-standards.md) |
| Disc sizes, custom sizes, sequential planning, estimates | [capacity-and-planning.md](references/capacity-and-planning.md) |
| Directory traversal, paths, ACLs and output integrity | [filesystem-and-acl-safety.md](references/filesystem-and-acl-safety.md) |
| Archive and ISO tools, ownership and cancellation | [archive-and-iso-workflow.md](references/archive-and-iso-workflow.md) |
| UI, progress, language, native theme behavior | [ui-and-localization.md](references/ui-and-localization.md) |
| Tests and Windows verification | [testing-and-verification.md](references/testing-and-verification.md) |
| Historical regressions and open audit candidates | [lessons-and-regressions.md](references/lessons-and-regressions.md) |
| Versioning, CI, packaging and Git | [delivery-and-release.md](references/delivery-and-release.md) |

## Definition of done
- Relevant source and tests inspected; exact project includes and dependency versions preserved; no foreign-project instructions or unrequested migrations.
- Every affected mode, path case, failure/cancellation state, ACL recovery and language considered; no source loss, unowned output deletion, or unowned process termination introduced.
- Existing behavior preserved except explicitly requested changes, with tests appropriate to the target. Record exact checks and limitations; no invented execution results or performance claims.
- Version/changelog handled only as appropriate for the task; delivery contains only requested paths; unrelated files, settings and private notes remain untouched.
