# news-2026-12-29-release-publish-1535191e741a-1798443864-fix-apply-saved-plug

Automation: NewsIngest/v1
SourceID: openclaw-releases
SourceURL: https://github.com/openclaw/openclaw/releases/tag/release-publish%2F1535191e741a-1798443864
IngestedAt: 2026-12-29
Status: Untriaged
Submitted date: 2026-12-29
Submitter: @news-bot
Proposed destination: 09_resources/news/
Sensitivity notes: Public source material only

Date Captured: 2026-12-29
Event Date: 2026-12-28
Publish Date: 2026-12-28
Source: OpenClaw Releases
URL: https://github.com/openclaw/openclaw/releases/tag/release-publish%2F1535191e741a-1798443864
Type: News
Confidence: High
Validation Status: valid

## Summary
<p>When a plugin update or settings change could not apply because a turn was using the plugin, OpenClaw saved it and retried once the plugin had no work left. On a busy Gateway turns overlap, so that retry could wait forever while the old version kept running. When a retry did run, the replacement check also refused it if any turn held the plugin, even one that can hand over.</p>
<p>The retry now waits only for the work that was there when the update was deferred. The replacement check asks each turn whether it can hand over right now and treats everything else as a reason to wait.</p>
<p>User impact, for plugins that declare <code>reload.turnHandover</code>:</p>
<ul>
<li>A deferred update or settings change applies on a busy Gateway. Running turns move to the new version at their next model step.</li>
<li>A retry can hold new agent runs while it waits up to 20 seconds for running work, and while the plugin is then replaced. Held messages keep their order, and Stop works on them.</li>
<li>After three timed-out retries, OpenClaw logs one warning and applies the update once the plugin is unused, as before. The count is kept per loaded plugin version and covers every plugin in a shared update.</li>
<li>Side chat questions and separately started compaction make the update wait.</li>
</ul>
<p>Plugins without <code>reload.turnHandover</code> behave as before.</p>
<p>Proof:</p>
<ul>
<li>Real Gateway with a mock model and 8 overlapping turns, on earlier commits of this branch: steps that ran on the new version went from 0 of 48 to 39 of 48 for a package update and 40 of 48 for a settings change. All turns and end-of-turn hooks completed.</li>
<li>With 25-second steps there were exactly three holds, then the update applied once the Gateway was idle.</li>
<li>Regression tests cover the retry, the limit of three, a second saved change, held-run order and Stop, Side chat and compaction. They pass on Node and Bun.</li>
<li>Not run live: Side chat, compaction and the reporter's own plugin update.</li>
</ul>
<p>Fixes <a class="issue-link js-issue-link" data-error-text="Failed to load title" data-id="7317002352" data-permission-text="Title is private" data-url="https://github.com/openclaw/openclaw/issues/234242" data-hovercard-type="issue" data-hovercard-url="/openclaw/openclaw/issues/234242/hovercard" href="https://github.com/openclaw/openclaw/issues/234242">#234242</a></p>
<p>Co-authored-by: obviyus <a href="mailto:22031114+obviyus@users.noreply.github.com">22031114+obviyus@users.noreply.github.com</a></p>

## Why It Matters
Source signal: <p>When a plugin update or settings change could not apply because a turn was using the plugin, OpenClaw saved it and retried once the plugin had no work left. On a busy Gateway turns overlap, so that retry could wait forever while the old version kept running. When a retry did run, the replacement check also refused it if any turn held the plugin, even one that can hand over.</p>
<p>The retry now waits only for the work that was there when the update was deferred. The replacement check asks each turn whether it can hand over right now and treats everything else as a reason to wait.</p>
<p>User impact, for plugins that declare <code>reload.turnHandover</code>:</p>
<ul>
<li>A deferred update or settings change applies on a busy Gateway. Running turns move to the new version at their next model step.</li>
<li>A retry can hold new agent runs while it waits up to 20 seconds for running work, and while the plugin is then replaced. Held messages keep their order, and Stop works on them.</li>
<li>After three timed-out retries, OpenClaw logs one warning and applies the update once the plugin is unused, as before. The count is kept per loaded plugin version and covers every plugin in a shared update.</li>
<li>Side chat questions and separately started compaction make the update wait.</li>
</ul>
<p>Plugins without <code>reload.turnHandover</code> behave as before.</p>
<p>Proof:</p>
<ul>
<li>Real Gateway with a mock model and 8 overlapping turns, on earlier commits of this branch: steps that ran on the new version went from 0 of 48 to 39 of 48 for a package update and 40 of 48 for a settings change. All turns and end-of-turn hooks completed.</li>
<li>With 25-second steps there were exactly three holds, then the update applied once the Gateway was idle.</li>
<li>Regression tests cover the retry, the limit of three, a second saved change, held-run order and Stop, Side chat and compaction. They pass on Node and Bun.</li>
<li>Not run live: Side chat, compaction and the reporter's own plugin update.</li>
</ul>
<p>Fixes <a class="issue-link js-issue-link" data-error-text="Failed to load title" data-id="7317002352" data-permission-text="Title is private" data-url="https://github.com/openclaw/openclaw/issues/234242" data-hovercard-type="issue" data-hovercard-url="/openclaw/openclaw/issues/234242/hovercard" href="https://github.com/openclaw/openclaw/issues/234242">#234242</a></p>
<p>Co-authored-by: obviyus <a href="mailto:22031114+obviyus@users.noreply.github.com">22031114+obviyus@users.noreply.github.com</a></p>
Implication: May require updating model/tool selection, baseline comparisons, and ongoing experiment assumptions.

## Evidence/Quotes (short)
- Source URL only. Add short excerpts during triage if needed.

## Relevance to NPY
TBD

## Suggested Action
- Triage into 09_resources/news/
- Add question: 01_questions/...
- Add experiment: 03_experiments/...
