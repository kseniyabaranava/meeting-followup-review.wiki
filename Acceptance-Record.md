## v0.1.1 · cee709e

| Date and environment | Input and expected result | Observed result | Status and evidence |
|---|---|---|---|
| Dec 4, 2026 · clean tag checkout, Chrome, macOS | Synthetic browser demo. Require explicit answers and custom text; reset changed preview; retry and replay without duplicate issue | Browser assertions passed | **Pass** · [Test script](https://github.com/kseniyabaranava/meeting-followup-review/blob/v0.1.1/scripts/check_demo.cjs) · [Release CI](https://github.com/kseniyabaranava/meeting-followup-review/actions/runs/47179391586) |
| Dec 4, 2026 · clean tag checkout, Python | Repository scan, synthetic secret fixtures and reproducible package | 34 tracked files checked; synthetic source fixtures rejected; rebuilt ZIP matched release SHA-256 | **Pass** · [Release assets](https://github.com/kseniyabaranava/meeting-followup-review/releases/tag/v0.1.1) · [Publication test](https://github.com/kseniyabaranava/meeting-followup-review/blob/v0.1.1/scripts/check_publication_test.py) |
| Dec 3, 2026 · Codex, v0.1.0 workflow | Synthetic transcript; discover skill and produce organizer review | Clean discovery and draft run recorded | **Pass** · [Issue #10](https://github.com/kseniyabaranava/meeting-followup-review/issues/10). Historical client test; the browser check above covers the v0.1.1 patch. |
| v0.1.1 · fresh host fallback | Load instructions by file and complete a review without the native skill menu | No separate fresh client run recorded | **Not run** |
| v0.1.1 · additional clients and authorized workspace | Claude Code/Cursor install; approved Jira/Confluence writes, concurrent submits and recovery | Required environments unavailable | **Blocked** · [Deferred pilot #10](https://github.com/kseniyabaranava/meeting-followup-review/issues/10) |

**Release decision:** accepted for the portable Codex workflow and synthetic offline demo. Live connector behavior requires separate acceptance.

[Repeat the checks](https://github.com/kseniyabaranava/meeting-followup-review/wiki/Getting-Started) · [Release checklist](https://github.com/kseniyabaranava/meeting-followup-review/blob/v0.1.1/docs/release-checklist.md)