## How it works

![UML activity diagram: the organizer supplies notes, the agent drafts and clarifies, and authorized tools apply only approved changes](https://raw.githubusercontent.com/kseniyabaranava/meeting-followup-review/1496a422533433334ae8f84c4bff5d34d1e9b767/docs/meeting-followup-activity-diagram.png)

The connected branch shows the intended workflow when authorized integrations are available. The offline demo simulates those actions.

## Try the offline demo

1. Open [v0.1.1](https://github.com/kseniyabaranava/meeting-followup-review/releases/tag/v0.1.1) and download **Source code (zip)**.
2. Extract it and open **docs/demo.html** in a browser. No accounts or connectors are needed.
3. Answer each question. Use **Other** for custom text. Build the follow-up, change an answer to see the preview reset, then run the simulated actions. Select the limited API comparison to exercise partial failure, retry and replay. Expect the existing simulated issue to be reused.

## Try the skill in Codex

Download the skill ZIP and SHA-256 checksum from the same release. Extract the full folder into **.agents/skills/followup-and-requirements/** in your project. Open a new project session and invoke **$followup-and-requirements** with the bundled **assets/release-daily-synthetic-transcript.md**.

> Use followup-and-requirements in Follow-up with review mode. Draft an English team follow-up from the synthetic transcript. Ask about consequential gaps and simulate every external action.

Expect a tentative release date, separate report sampling and full smoke results, and open questions about the REQ-12 editor and release approver. If the skill menu is unavailable, ask the agent to read the extracted SKILL.md and its references. If the review form is unavailable, reply by question number and include custom text.

[Installation and troubleshooting](https://github.com/kseniyabaranava/meeting-followup-review/blob/v0.1.1/docs/install.md) · [Screenshot walkthrough](https://github.com/kseniyabaranava/meeting-followup-review/blob/v0.1.1/docs/release-daily-walkthrough.md) · [Connector permissions](https://github.com/kseniyabaranava/meeting-followup-review/blob/v0.1.1/references/integrations.md)