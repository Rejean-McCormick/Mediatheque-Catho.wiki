# Validation and Performance

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** The current Latin index and textometry exports are prepared for local consultation. GF 3.12 was used to build candidate forms but is not required for current consultation queries. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


[Home](Home)

Textometry 1.0 was cumulatively tested on the reference Windows installation on 13 December 2026 and automatically qualified on 14 December. This is internal project qualification, not external certification. All eight functional families ran against the same consolidated installation.

| Check | Result |
|---|---:|
| Qualification steps (corrected report) | 17/17 |
| Unit tests | 74/74 |
| Functional checks | 138/138 |
| Real Edge checks | 7/7 |
| Integrity/large-work checks | 13/13 |
| Application files rehashed | 44/44 |
| Protected files rehashed | 6/6 |
| Calibrated counts checked | 3,574/3,574 |
| Structural document-theme totals | 1,112,448, no errors |

The browser scenario tested actual navigation, import, comparison, two downloads, reimport in a new session and exact reopening. Human visual review of the full UI was **not** completed. The 23 known TEI exceptions remain accepted limitations.

## Reference measurements

| Operation | Time |
|---|---:|
| Structural audit: 4,450,584 ranges | 444.03 s |
| Exhaustive structural AND query: T01.01 / T01.02 | 145.34 s |
| Related-division audit, five shortlisted documents | 4.78 s |
| Three large-work comparison | 5.174 s |

The AND query found 13,123 ranges in 704 documents; 1,487,404 ranges were examined. The three largest aligned documents contain approximately 1.61, 1.61 and 1.39 million words; preparation took 1.548, 1.225 and 1.109 seconds. Selected structural profiles took 19, 7 and 10 ms. These are single-machine observations, not latency guarantees or an end-to-end browser benchmark.

## Qualification correction

The original validator reported a final false negative because a Windows path used backslashes while the membership check expected forward slashes. The six protected hashes were identical before and after the run. `Requalify-Textometry-v10.py` in the QualificationFix package checked the original evidence and rehashed 44 application files and six protected files; it preserved the original report. No audit was rerun. The corrected report records `complete=true`, `automated_complete=true`, `browser_qualified=true` and `visual_review_done=false`.

This correction applies only to that precise false negative, not to arbitrary failures. For a new qualification, use the documented release validator, review each result, and use the correction only if its strict prerequisites hold. Browser qualification uses optional Playwright and an installed browser; no browser package is required for normal consultation.

Keep the release and correction packages, original diagnostic and qualified diagnostic privately as the reproducibility record. Do not publish raw reports without reviewing their contents.
