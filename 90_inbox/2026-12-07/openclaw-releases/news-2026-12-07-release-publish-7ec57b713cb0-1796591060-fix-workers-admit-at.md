# news-2026-12-07-release-publish-7ec57b713cb0-1796591060-fix-workers-admit-at

Automation: NewsIngest/v1
SourceID: openclaw-releases
SourceURL: https://github.com/openclaw/openclaw/releases/tag/release-publish%2F7ec57b713cb0-1796591060
IngestedAt: 2026-12-07
Status: Untriaged
Submitted date: 2026-12-07
Submitter: @news-bot
Proposed destination: 09_resources/news/
Sensitivity notes: Public source material only

Date Captured: 2026-12-07
Event Date: 2026-12-06
Publish Date: 2026-12-06
Source: OpenClaw Releases
URL: https://github.com/openclaw/openclaw/releases/tag/release-publish%2F7ec57b713cb0-1796591060
Type: News
Confidence: High
Validation Status: valid

## Summary
<p>Attaching a session rotated the owner epoch and invalidated the dedicated-lease attestation recorded during provisioning, so every first turn ran a fresh foreground provider inspection under the maintenance lock. A slow Crabbox inspect (15.3 s live) then failed the user's first turn on an already-ACTIVE worker.</p>
<p>Attachment now carries the attestation forward to the attached record, attested turns admit without a provider inspection or the maintenance lock, and a timed-out inspection reports the actionable provider-connectivity error. Maintenance keeps its 15 s bound and lost-lease detection.</p>

## Why It Matters
Source signal: <p>Attaching a session rotated the owner epoch and invalidated the dedicated-lease attestation recorded during provisioning, so every first turn ran a fresh foreground provider inspection under the maintenance lock. A slow Crabbox inspect (15.3 s live) then failed the user's first turn on an already-ACTIVE worker.</p>
<p>Attachment now carries the attestation forward to the attached record, attested turns admit without a provider inspection or the maintenance lock, and a timed-out inspection reports the actionable provider-connectivity error. Maintenance keeps its 15 s bound and lost-lease detection.</p>
Implication: May require updating model/tool selection, baseline comparisons, and ongoing experiment assumptions.

## Evidence/Quotes (short)
- Source URL only. Add short excerpts during triage if needed.

## Relevance to NPY
TBD

## Suggested Action
- Triage into 09_resources/news/
- Add question: 01_questions/...
- Add experiment: 03_experiments/...
