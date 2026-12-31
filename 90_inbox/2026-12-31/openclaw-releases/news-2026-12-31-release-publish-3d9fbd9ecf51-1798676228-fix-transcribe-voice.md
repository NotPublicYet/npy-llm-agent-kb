# news-2026-12-31-release-publish-3d9fbd9ecf51-1798676228-fix-transcribe-voice

Automation: NewsIngest/v1
SourceID: openclaw-releases
SourceURL: https://github.com/openclaw/openclaw/releases/tag/release-publish%2F3d9fbd9ecf51-1798676228
IngestedAt: 2026-12-31
Status: Untriaged
Submitted date: 2026-12-31
Submitter: @news-bot
Proposed destination: 09_resources/news/
Sensitivity notes: Public source material only

Date Captured: 2026-12-31
Event Date: 2026-12-31
Publish Date: 2026-12-31
Source: OpenClaw Releases
URL: https://github.com/openclaw/openclaw/releases/tag/release-publish%2F3d9fbd9ecf51-1798676228
Type: News
Confidence: High
Validation Status: valid

## Summary
<p>Closes <a class="issue-link js-issue-link" data-error-text="Failed to load title" data-id="6711644320" data-permission-text="Title is private" data-url="https://github.com/openclaw/openclaw/issues/209745" data-hovercard-type="issue" data-hovercard-url="/openclaw/openclaw/issues/209745/hovercard" href="https://github.com/openclaw/openclaw/issues/209745">#209745</a></p>
<h2>What Problem This Solves</h2>
<p>You can set a voice model to one specific login (<code>profile</code> on a <code>tools.media.models</code> entry). OpenClaw transcribes a voice note before the agent's turn starts, and looked for that login only in the default agent. If only the agent bound to the chat had it, the note silently went to a backup transcriber or wasn't transcribed at all. In groups that require a mention, a spoken mention then went unnoticed.</p>
<p>This was reported on Telegram. Discord, WhatsApp and Feishu use the same early transcription step.</p>
<h2>What Changed</h2>
<p>If a voice model is set to a specific login, the default agent doesn't have it and the chat's own agent does, OpenClaw now uses the chat's own agent for that request. Every other login lookup is unchanged.</p>
<h2>User Impact</h2>
<p>A voice login that only the bound agent has now works, without copying it to the default agent. Nothing to configure or migrate.</p>
<p>These stay as they are today:</p>
<ul>
<li>An agent's own login isn't used for voice notes unless the voice model names it with <code>profile</code>.</li>
<li>If the default agent has a login with the same name, that one is used.</li>
<li>With several agents and no default agent, voice notes aren't transcribed early, unless the voice model names a login that the chat's agent can use. That includes a login it shares from <code>main</code>.</li>
</ul>
<h2>Evidence</h2>
<ul>
<li>
<p>A real Gateway with a local stand-in for Telegram, the voice login saved with the real CLI only for the bound agent, and one voice note per chat:</p>
<table>
<thead>
<tr>
<th>Chat</th>
<th>Main</th>
<th>This fix</th>
</tr>
</thead>
<tbody>
<tr>
<td>Private</td>
<td>No transcription request: <code>No credentials found for profile</code>. The agent replied without the spoken words.</td>
<td>Transcribed with the bound agent's login, and the agent got the words.</td>
</tr>
<tr>
<td>Group that requires a mention</td>
<td>Same error. The spoken mention went unnoticed, no reply.</td>
<td>Transcribed, mention recognized, agent replied.</td>
</tr>
</tbody>
</table>
</li>
<li>
<p>Main and this fix, with saved logins and a local transcription server or a stand-in for OpenAI's endpoint, in 74 setups. Seven differ, all with a named login that the early step didn't find: nothing was sent before, and now they transcribe. In the other 67, voice notes behave as on main, with the same login.</p>
</li>
<li>
<p>The setups include agents added with the real CLI, upgrades from 2026.7.1 through Doctor, API keys, ChatGPT sign-ins, expired sign-ins, and a server that accepts only one key. No real ChatGPT account was used.</p>
</li>
<li>
<p>The regression test covers four cases: only the bound agent has the login, the default agent has it too, no agent has it, and no login is named. The first fails on main.</p>
</li>
<li>
<p>Not run against live Telegram, Discord, WhatsApp or Feishu on this version. <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/kitiyeung/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/kitiyeung">@kitiyeung</a> ran an earlier version on real Telegram with one captionless voice DM: <a href="https://github.com/openclaw/openclaw/pull/209783#issuecomment-7308519622" data-hovercard-type="pull_request" data-hovercard-url="/openclaw/openclaw/pull/209783/hovercard">run with Whisper</a> and <a class="issue-link js-issue-link" data-error-text="Failed to load title" data-id="6822629031" data-permission-text="Title is private" data-url="https://github.com/openclaw/openclaw/issues/213767" data-hovercard-type="pull_request" data-hovercard-url="/openclaw/openclaw/pull/213767/hovercard" href="https://github.com/openclaw/openclaw/pull/213767">#213767</a>.</p>
</li>
</ul>
<p>Thanks to <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/wr-web/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/wr-web">@wr-web</a> for the first proposed fix and test, and <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/kitiyeung/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/kitiyeung">@kitiyeung</a> for the report and the Telegram runs.</p>
<p>Co-authored-by: Wang Rui <a href="mailto:55612496+wr-web@users.noreply.github.com">55612496+wr-web@users.noreply.github.com</a><br>
Co-authored-by: obviyus <a href="mailto:22031114+obviyus@users.noreply.github.com">22031114+obviyus@users.noreply.github.com</a></p>

## Why It Matters
Source signal: <p>Closes <a class="issue-link js-issue-link" data-error-text="Failed to load title" data-id="6711644320" data-permission-text="Title is private" data-url="https://github.com/openclaw/openclaw/issues/209745" data-hovercard-type="issue" data-hovercard-url="/openclaw/openclaw/issues/209745/hovercard" href="https://github.com/openclaw/openclaw/issues/209745">#209745</a></p>
<h2>What Problem This Solves</h2>
<p>You can set a voice model to one specific login (<code>profile</code> on a <code>tools.media.models</code> entry). OpenClaw transcribes a voice note before the agent's turn starts, and looked for that login only in the default agent. If only the agent bound to the chat had it, the note silently went to a backup transcriber or wasn't transcribed at all. In groups that require a mention, a spoken mention then went unnoticed.</p>
<p>This was reported on Telegram. Discord, WhatsApp and Feishu use the same early transcription step.</p>
<h2>What Changed</h2>
<p>If a voice model is set to a specific login, the default agent doesn't have it and the chat's own agent does, OpenClaw now uses the chat's own agent for that request. Every other login lookup is unchanged.</p>
<h2>User Impact</h2>
<p>A voice login that only the bound agent has now works, without copying it to the default agent. Nothing to configure or migrate.</p>
<p>These stay as they are today:</p>
<ul>
<li>An agent's own login isn't used for voice notes unless the voice model names it with <code>profile</code>.</li>
<li>If the default agent has a login with the same name, that one is used.</li>
<li>With several agents and no default agent, voice notes aren't transcribed early, unless the voice model names a login that the chat's agent can use. That includes a login it shares from <code>main</code>.</li>
</ul>
<h2>Evidence</h2>
<ul>
<li>
<p>A real Gateway with a local stand-in for Telegram, the voice login saved with the real CLI only for the bound agent, and one voice note per chat:</p>
<table>
<thead>
<tr>
<th>Chat</th>
<th>Main</th>
<th>This fix</th>
</tr>
</thead>
<tbody>
<tr>
<td>Private</td>
<td>No transcription request: <code>No credentials found for profile</code>. The agent replied without the spoken words.</td>
<td>Transcribed with the bound agent's login, and the agent got the words.</td>
</tr>
<tr>
<td>Group that requires a mention</td>
<td>Same error. The spoken mention went unnoticed, no reply.</td>
<td>Transcribed, mention recognized, agent replied.</td>
</tr>
</tbody>
</table>
</li>
<li>
<p>Main and this fix, with saved logins and a local transcription server or a stand-in for OpenAI's endpoint, in 74 setups. Seven differ, all with a named login that the early step didn't find: nothing was sent before, and now they transcribe. In the other 67, voice notes behave as on main, with the same login.</p>
</li>
<li>
<p>The setups include agents added with the real CLI, upgrades from 2026.7.1 through Doctor, API keys, ChatGPT sign-ins, expired sign-ins, and a server that accepts only one key. No real ChatGPT account was used.</p>
</li>
<li>
<p>The regression test covers four cases: only the bound agent has the login, the default agent has it too, no agent has it, and no login is named. The first fails on main.</p>
</li>
<li>
<p>Not run against live Telegram, Discord, WhatsApp or Feishu on this version. <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/kitiyeung/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/kitiyeung">@kitiyeung</a> ran an earlier version on real Telegram with one captionless voice DM: <a href="https://github.com/openclaw/openclaw/pull/209783#issuecomment-7308519622" data-hovercard-type="pull_request" data-hovercard-url="/openclaw/openclaw/pull/209783/hovercard">run with Whisper</a> and <a class="issue-link js-issue-link" data-error-text="Failed to load title" data-id="6822629031" data-permission-text="Title is private" data-url="https://github.com/openclaw/openclaw/issues/213767" data-hovercard-type="pull_request" data-hovercard-url="/openclaw/openclaw/pull/213767/hovercard" href="https://github.com/openclaw/openclaw/pull/213767">#213767</a>.</p>
</li>
</ul>
<p>Thanks to <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/wr-web/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/wr-web">@wr-web</a> for the first proposed fix and test, and <a class="user-mention notranslate" data-hovercard-type="user" data-hovercard-url="/users/kitiyeung/hovercard" data-octo-click="hovercard-link-click" data-octo-dimensions="link_type:self" href="https://github.com/kitiyeung">@kitiyeung</a> for the report and the Telegram runs.</p>
<p>Co-authored-by: Wang Rui <a href="mailto:55612496+wr-web@users.noreply.github.com">55612496+wr-web@users.noreply.github.com</a><br>
Co-authored-by: obviyus <a href="mailto:22031114+obviyus@users.noreply.github.com">22031114+obviyus@users.noreply.github.com</a></p>
Implication: May require updating model/tool selection, baseline comparisons, and ongoing experiment assumptions.

## Evidence/Quotes (short)
- Source URL only. Add short excerpts during triage if needed.

## Relevance to NPY
TBD

## Suggested Action
- Triage into 09_resources/news/
- Add question: 01_questions/...
- Add experiment: 03_experiments/...
