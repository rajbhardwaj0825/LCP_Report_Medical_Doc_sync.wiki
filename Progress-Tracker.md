# Progress Tracker

Engineering task tracker with auto-status updates from merged PRs.

> Tasks marked as `In Progress` are automatically moved to `Completed` when their associated PR is merged.

---

| Date | Plan | Description | Status |
|------|------|-------------|--------|
| 2026-03-14 | Snowflake fallback + dedup | Added Snowflake patient name lookup fallback, per-file deduplication by S3 key, "Uploaded By" metadata, and raised page limit to 1000 (PR #2) | Completed |
| 2026-03-10 | Initial file upload | Upload SharePoint-to-S3 sync script and dependencies | Completed |

---

## Status Legend

| Status | Meaning |
|--------|---------|
| `Planned` | Task is scoped but work has not started |
| `In Progress` | Active development — PR is open or branch exists |
| `Completed` | PR merged and deployed |
| `Blocked` | Waiting on external dependency or decision |
