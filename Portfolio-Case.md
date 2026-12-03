## Why I built it

I was already writing QA follow-ups and moving decisions into project boards. The hardest part was checking what had actually been agreed: whether a ticket existed, who accepted the work, and whether a release date was still conditional. I built a review step that turns those uncertainties into short questions before the organizer approves changes.

One design issue was the custom answer. The organizer could type a response and still be blocked until selecting Other. The Codex demo shows the intended behavior. The separate offline demo starts with blank choices, requires a meaningful custom answer, and invalidates the preview when a choice changes. The v0.1.1 browser regression also checks partial failure, retry and replay.

## What carries over to the next meeting

In my QA meeting notes, a workspace invitation could arrive before anyone verified sign-in. Test results could cover only a sample, while the next QA task still needed an owner. I used archived notes in a retrospective pilot to separate those states and record the open questions in a private meeting log.

The pilot updated private meeting records only. The [three-meeting walkthrough](https://github.com/kseniyabaranava/meeting-followup-review/wiki/Three%E2%80%90meeting-walkthrough) shows a fictional QA team carrying the same task and access checkpoint across three meetings. It shows where the organizer confirms an action and what a simulated update would look like.

[See the form and final follow-up](https://github.com/kseniyabaranava/meeting-followup-review/blob/v0.1.1/docs/release-daily-walkthrough.md) · [Patch and review](https://github.com/kseniyabaranava/meeting-followup-review/pull/32) · [Acceptance Record](https://github.com/kseniyabaranava/meeting-followup-review/wiki/Acceptance-Record)