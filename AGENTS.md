# Guild Pull Analytics — repository instructions

This is a maintenance-focused analytics pipeline and static dashboard. Read README.md, relevant metric code and tests before changing behavior.

- Preserve documented ranking brackets, duplicate-log handling, first-kill boundaries and metric definitions unless a change is explicitly agreed.
- Respect API budgets and cached data; avoid unnecessary full refreshes. Check current snapshots and workflow results before claiming a successful refresh.
- Use the documented development installation and run `pytest` for relevant changes. Validate affected dashboard data and report unverified checks.
- Keep fixes scoped and preserve the existing refresh/publishing workflow. Agree on designs for substantial changes unless explicitly delegated.
- Prepare PRs for review; do not merge, publish or trigger production refreshes without authorization. Never request or expose credential values.
