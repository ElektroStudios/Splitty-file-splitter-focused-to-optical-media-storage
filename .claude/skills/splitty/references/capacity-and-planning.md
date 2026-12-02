# Capacity, custom sizes and split planning

## Exact media constants
`DiscCapacity.GetCapacity(DiscType)` returns Long bytes, not nominal marketing decimal GB or binary-rounded display values. Preserve the following values and enum identities unless a capacity-profile change is requested:

| DiscType | Enum value | Bytes |
|---|---:|---:|
| CD | 0 | 734003200 |
| CD800MB | 1 | 829440393 |
| CD900MB | 2 | 912383803 |
| Dvd5 | 3 | 4700000000 |
| Dvd9 | 4 | 8500000000 |
| Dvd10 | 5 | 9395240960 |
| BR | 6 | 25025314816 |
| BRDoubleLayer | 7 | 50050629632 |
| BRMiniDisc | 8 | 7791181824 |
| BRMiniDiscDoubleLayer | 9 | 15582363648 |

- `CalculateDiscCount(totalBytes, capacityBytes)` is exact ceiling division (`\` and `Mod`) with zero for empty input, rejects negative total or nonpositive capacity. Never use Double or `(total + capacity - 1)` overflow-prone arithmetic. The count is a lower bound for sequential packing, not the actual number of generated folders or archive volumes. Example: 3 files of 6 bytes on 10-byte discs require 3 folders, not ceil(18/10)=2. ISO metadata and archive overhead may add further differences.
- ISO overhead is 93491 bytes, deducted from a local copy of SelectedDiscBytes once per operation, never from the persistent selected capacity. Reject effective capacity <= 0 before ACL changes, output creation or tool launch. The fixed allowance is an estimate, not proof the resulting ISO fits. Do not change it without tests and measurements.

## CustomSize and display
- `CustomSizeUnit.Megabytes/Gigabytes/Terabytes` values 0/1/2 use 2^20, 2^30, 2^40 bytes. `TryParseBytes` resets ByRef result to 0; trims input, changes comma to dot, parses Decimal using invariant `AllowDecimalPoint`, truncates fractional bytes and rejects empty, malformed, nonpositive, sub-byte or >Long.MaxValue results. Unknown unit throws; ordinary invalid user text returns False. No thousands/grouping separators or culture-dependent reinterpretation of `1,5` as 15. Key filter allows digits, a single comma and backspace; parser also accepts dot (e.g. pasted text). Do not confuse these two contracts. Test both en-US and es-ES, decimal limits and overflow.
- `ByteSizeFormatter.Format` uses powers of 1024 through EB, culture-aware labels `bytes`, KB (0 decimals), MB through EB (1 decimal), `Math.Round`. Keep current rounding and format strings; reject negative inputs and Nothing culture. It is not a native StrFormatByteSizeW wrapper. The general size-display preference does not authorize replacing this project's formatter or changing its tested output.

## Sequential allocation contract
- `SourceFileEntry` carries directory path, filename and nonnegative Long length; `PlannedFile` contains its file and positive one-based disc number. `SplitPlanner.Plan` processes the given order; no sorting, best-fit, bin-packing optimization, or splitting contents of individual files in Copy/ISO mode. A new disc starts only when a nonempty current disc cannot fit the next entry; exact fits remain on the same disc. Compare with remaining capacity to avoid overflow. `GetDiscCount` reads last assigned disc, empty plan -> 0; use only with a valid plan.
- An oversized file goes on the current empty disc (including Disc 1); a following positive-size file advances to another disc. Current code saturates usedBytes to capacity, so zero-length entries may still share an oversized disc; do not misstate the “alone” comment as absolute. Test this edge case before changing semantics. The oversized file is not fragmented in Copy/ISO, and an oversized output cannot be promised to fit physical media. Warn or reject only under an explicitly chosen policy.
- Preserve zero-byte files, input order and directory reconstruction. Never silently omit unreadable files, count them as zero, or report a plan as complete after a failed enumeration. Use actual plan count for folder results, distinguish estimates from final counts.
- Regression coverage: zero/negative inputs; exact boundary, boundary+1, first/middle oversized file, zero-length entries, empty input, Long.MaxValue, deterministic order and random seeded invariant tests. Verify totals and no duplicates/omissions. Do not invent guaranteed optimal packing or natural ordering for this sequential planner.
