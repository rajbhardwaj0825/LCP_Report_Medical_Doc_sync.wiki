# Recent Changes

Rolling log of changes to this repository over the last 14 days.

---

## 2026-03-14

### PRs Merged

| PR | Title | Description |
|----|-------|-------------|
| [#2](https://github.com/rajbhardwaj0825/LCP_Report_Medical_Doc_sync/pull/2) | Update lcp_sync.py | Added Snowflake as a fallback for patient name lookup when Redshift returns no match, with source badges in HTML summaries. Introduced per-file deduplication by S3 key and size to prevent redundant uploads, added "Uploaded By" metadata tracking, and raised the page limit to 1000. |

### Key Commits

| Commit | Message |
|--------|---------|
| `b162a50` | Merge pull request #2 from rajbhardwaj0825/dev1 |
| `2a22102` | Update requirements.txt |
| `6d86d64` | Updated page count warning and email contents |
| `90e3b5f` | Update lcp_sync.py |

### Open PRs

> None at this time.
