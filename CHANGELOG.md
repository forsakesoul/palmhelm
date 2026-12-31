# Changelog

Public releases of Palmhelm for Mac. Installers are on [Releases](https://github.com/forsakesoul/palmhelm/releases).

[中文版](CHANGELOG.zh-CN.md)

## 1.0 (177) · 2026-12-31

Built-in Palmhelm Bridge 0.3.29.

### Fixed
- Codex sessions in Rex are no longer sometimes shown as plain terminal sessions that you can't message. This happened when the Codex program on your Mac also went by another file name, for example when it was installed through a wrapper.
- Adding to a turn that has just started in a Rex session is less likely to be refused with "the current turn has ended or changed".
- If you message a session in Rex, `ph` or a regular terminal after its agent has exited, the reason now says no online agent was found, not that Herdr is unavailable.

## 1.0 (176) · 2026-12-29

Built-in Palmhelm Bridge 0.3.28.

### Added
- Claude Code and Codex sessions you start in the Rex terminal multiplexer now show up in Palmhelm, marked "Rex". You can handle their approvals, send messages, add to a running turn and view the terminal; Claude Code sessions also support Send now. Turn on your agent's switch in Settings → Engine → Approval hook, and for Codex also trust the hook under `/hooks`. Sessions that were already running before that, or before you upgraded, appear after you send another message in them. If Rex can't be reached, they show as offline and new messages are refused. Starting a new session in Rex from the app isn't supported.

### Fixed
- Send now works with Claude Code 2.1.354 again; it had only been queueing the message. On a very busy Mac it may still only queue, and the app tells you when that happens.
- When Claude started a new turn after Send now, or loaded a skill partway through a turn, later queued messages no longer get stuck.
- The instructions in the "Pair new device" window now match the current iPhone app, and explain how to check the fingerprint both when you scan the code and when you enter the address by hand.

## 1.0 (175) · 2026-12-17

Built-in Palmhelm Bridge 0.3.27.

### Fixed
- When you start a new session from your iPhone and the agent exits right away, the failure is reported within seconds instead of leaving the app on "Starting" for about a minute. Retry starts the agent again in the same pane.
- New sessions no longer show their launch command (such as `…/claude --model haiku`) as the topic before the agent sets its own title.

## 1.0 (174) · 2026-12-15

Built-in Palmhelm Bridge 0.3.26 (unchanged).

### Improved
- On launch, the sidebar and the conversation you open show what was there last time, marked "Updating", and are replaced in place once synced, with no blank list or placeholder blocks. Pin, archive, delete and group reordering wait until the sync finishes.
- Switching conversations is instant: the highlight moves right away and the newest lines appear first. Content already in memory shows immediately with a small "Updating" label; if nothing arrives within 10 seconds you see "Couldn't read this conversation yet" and Retry.
- When an update skips several versions, the update window lists the notes for each version in between (up to the last 10), with a link to the full changelog.

### Fixed
- When the built-in Bridge has stopped or failed to start, Palmhelm shows "Not connected" and labels the sidebar "showing the last synced snapshot" instead of staying on "Updating".
- Opening a conversation while offline no longer shows "Updating" and "Couldn't update" at the same time, and sessions whose pane is closed no longer offer a Retry that can't succeed.
- A long message shown collapsed during startup stays collapsed once connected instead of expanding and jumping.
- When the Bridge won't start because your Feishu settings differ from those this data folder was first set up with, the status now tells you to restore them in Settings → Feishu or choose a new, empty data folder in Settings → Engine, instead of only saying the setting is invalid.

## 1.0 (173) · 2026-12-10

Built-in Palmhelm Bridge 0.3.26.

### Improved
- With the Paper theme, the Search, Archived, Remote Mac and Pairing windows now use the paper background for the title bar and list instead of system white.
- The search hint now follows what you type (type at least 2 characters / press Return to search).
- The bundled Bridge logs why a lock-screen push was skipped or accepted.

## 1.0 (172) · 2026-12-09

Built-in Palmhelm Bridge 0.3.25.

### Fixed
- A message you send from Palmhelm to a session started with `ph claude` (or `palmhelm-bridge run`) is marked done once the agent's reply ends, instead of staying at "Delivered · turn in progress" and later showing as unconfirmed.

## 1.0 (171) · 2026-12-09

Built-in Palmhelm Bridge 0.3.24 (unchanged).

### Fixed
- A session opened from Recently closed stays in that section and is highlighted, instead of moving out of the list.
- Sessions that are no longer on the Bridge show their name at the top instead of "Chat".
- When a session is no longer on the Bridge, the Retry button for reading its transcript is no longer shown, since it can't succeed.

## 1.0 (170) · 2026-12-09

Built-in Palmhelm Bridge 0.3.24 (unchanged).

### Fixed
- Palmhelm no longer uses a lot of CPU when its window is in the background while a conversation is still loading. Loading placeholders stop animating when the window isn't active, and after 10 seconds.

## 1.0 (169) · 2026-12-09

Built-in Palmhelm Bridge 0.3.24 (unchanged).

### Fixed
- Times on inbox approval cards and alerts keep updating and show how long ago something arrived, instead of staying at "in 0 seconds".
- Sessions under Recently closed open normally instead of jumping back to the previous selection. If the Bridge can no longer read a session's transcript, a short explanation replaces the raw error.

## 1.0 (168) · 2026-12-09

Built-in Palmhelm Bridge 0.3.24 (previously 0.3.23).

### Added
- Settings → Engine has a "Terminal command" section that installs `ph` into ~/.local/bin. Start Claude or Codex with `ph claude` or `ph codex`, and you can send messages to that session from your iPhone and Mac.
- Sessions in a plain terminal (not started with `ph` or in Herdr) no longer show a message box, because they can't receive messages; a short note says so instead. The session header shows "Plain terminal" or "palmhelm run" for these sessions.

### Improved
- Scrolling to the top of a session loads older messages automatically.
- Approvals whose result was still being confirmed settle as soon as the final state arrives from the Bridge.
- Built-in Bridge 0.3.24: when the Bridge can't start, the reason (including which process holds the port) and a redacted diagnostic report are available, and `palmhelm-bridge diagnose` prints the report on demand.

## 1.0 (167) · 2026-12-09

Built-in Palmhelm Bridge 0.3.23 (unchanged).

### Improved
- The update window now shows what's new in the version you're updating to, in your system language (Chinese or English). The full history is still under Version History.

## 1.0 (166) · 2026-12-08

Built-in Palmhelm Bridge 0.3.23 (previously 0.3.22).

### Added
- Approvals can wait up to 24 hours instead of 10 minutes. A remaining time of one hour or more is shown as hours:minutes:seconds on the approval card, the confirm page and the notch.
- Ordinary approval cards have a "Back to terminal" button: the terminal shows its own prompt right away. Stale approvals are cleared when you answer in the terminal, end the session or restart the Bridge.
- If the network drops or the Bridge can't be reached while you allow, deny, answer, send back or hand back an approval, the card now says "Delivery pending confirmation", keeps your choice, and settles it after reconnecting. Nothing is sent twice.
- Settings has a "Favorite folders" page: add a folder with the system folder panel, or remove one (the folder itself is never deleted). Folders that no longer exist are marked. They appear when you start a new session from your iPhone.
- Sessions of closed panes move out of the sidebar into a collapsed "Recently closed" section and, after 7 days, into "Archived". Members of the same team merge into one row. The state is shared with your iPhone.
- An idle agent that still has background commands running shows "Idle · background commands running", and sending to it asks for confirmation first.
- If another Palmhelm copy left a Bridge running in the background, this app no longer takes over silently: it asks, then stops it and starts its own. If that other app is still open, it asks you to quit it first.
- With the Paper theme, the Dock icon switches to the paper version too (also on the main window's brand mark and the About page).
- When the Bridge fails to start, the message now says what happened and what to do, including which process holds the port. Settings and the log page have a "Report a problem…" button that shows a redacted diagnostic first; nothing is uploaded.

### Improved
- Built-in Bridge 0.3.23: sessions started with `palmhelm-bridge run claude` (or `codex`) show up on your iPhone and Mac and accept messages from the app; Claude and Codex sessions in a plain terminal (no Herdr) are listed with approvals (sending is read-only); Claude's model list for new sessions includes Haiku; agents that are only found through your shell configuration are no longer reported as "not detected".

### Fixed
- Scrolling up with the mouse wheel keeps loading earlier history instead of stopping after a few pages.
- The same message no longer shows twice on the Mac and the iPhone, including in very large sessions.
- The first message sent to a just-started Codex session is no longer treated as going to a replaced instance.
- After Claude compacts its context you can still scroll back to the earlier messages.
- A brand-new Claude session says "no transcript yet" instead of "session file not found".

### Note
- Codex users: reinstall the Codex hook once in Settings and trust it in Codex, otherwise Codex approvals keep the old 9-minute limit. Claude's hook updates itself when the app starts.
- The iPhone app needs its next update to show approval countdowns longer than an hour as hours:minutes:seconds; until then it may show only minutes.
- The built-in Bridge doesn't change its database schema.

## 1.0 (165) · 2026-12-07

Built-in Palmhelm Bridge 0.3.22 (unchanged).

### Added
- A "Paper" theme in Settings › Appearance: paper-colored pages with ink outlines, buttons with a solid drop shadow, groove-style segmented controls with a raised selected segment, square switches, and outlined cards, message bubbles and code blocks. The settings window's sidebar and every settings pane follow the theme too. The other four themes look the same as before.

### Improved
- In the new task sheet, when GitHub isn't available only the "GitHub Issue" option is disabled; "Manual request" stays available, and hovering explains why.

## 1.0 (164) · 2026-12-06

Built-in Palmhelm Bridge 0.3.22 (previously 0.3.21).

### Improved
- Internal fixes and improvements in the built-in Bridge; nothing changes in how you use the Mac app today.

### Note
- The built-in Bridge doesn't change its database. Going back to 1.0 (163) or earlier with the same data directory is fine.

## 1.0 (163) · 2026-12-06

Built-in Palmhelm Bridge 0.3.21 (unchanged).

### Added
- "Remote Mac connection" in "Pair new device": gives another Mac a pairing link over Tailscale that keeps working when the two Macs are on different networks. The link uses only this Mac's Tailscale MagicDNS name, and the window also lists the address, port, pairing code and short fingerprint for entering by hand.

### Fixed
- In remote mode, connecting to another Mac over Tailscale no longer fails with "couldn't reach any address". macOS was rejecting the Bridge's self-signed certificate on `*.ts.net` before Palmhelm could check its fingerprint. The certificate is still pinned, and remote connections still require https.

### Note
- Both Macs need this version: the Mac that connects needs the fix, and the Mac being connected to gets the new entry.

## 1.0 (162) · 2026-12-06

Built-in Palmhelm Bridge 0.3.21 (previously 0.3.20).

### Improved
- Internal fixes and improvements in the built-in Bridge; nothing changes in how you use the Mac app today.

### Note
- The built-in Bridge doesn't change its database. Going back to 1.0 (161) or 1.0 (160) with the same data directory is fine.

## 1.0 (161) · 2026-12-05

Built-in Palmhelm Bridge 0.3.20 (previously 0.3.19).

### Improved
- The built-in Bridge is ready for upcoming Palmhelm for iPhone features; nothing changes in how you use the Mac app today.

### Note
- The built-in Bridge doesn't change its database. Going back to 1.0 (160) with the same data directory is fine.

## 1.0 (160) · 2026-12-03

Built-in Palmhelm Bridge 0.3.19 (previously 0.3.17).

### Improved
- Hover over a message or a code block to get a copy button: it copies the whole message as Markdown, or just the code of a code block, and shows "Copied". While a message is still loading, the button copies what has loaded so far. Right-clicking the empty part of a bubble still opens the block menu.
- Switching conversations responds faster: the highlight, title and input box switch at once and a placeholder shows while the conversation loads.

### Fixed
- When a session is paused for an identity check, "Confirm it's the same session and resume" no longer fails because of one command whose result was unknown after its instance ended.
- Fixed a case where a nested `claude -p` in a pane made that pane's conversation unreadable: Palmhelm reads it again when the Bridge can identify a single matching Claude process in the pane's foreground.

### Note
- The built-in Bridge adds new tables to its database the first time it starts. After that, going back to 1.0 (159) or earlier with the same data directory isn't supported.

## 1.0 (159) · 2026-11-28

Built-in Palmhelm Bridge 0.3.17 (unchanged).

### New
- Palmhelm now updates itself. From this version on, new versions download in the background and install when you quit Palmhelm, so the next launch runs the new version. "Check for Updates…" is in the menu bar menu and in Settings › About, where you can also turn off automatic checking or automatic downloading. Install this version by hand once; later versions arrive automatically.

### Improved
- If you had turned off automatic update checks, they stay off after this update. The old "skip this version" choice is reset.

## 1.0 (158) · 2026-11-28

Built-in Palmhelm Bridge 0.3.17 (previously 0.3.16).

### New
- Remote mode: Palmhelm on one Mac can connect to the Bridge on another Mac and see the same conversations, send messages and handle approvals, without running a Bridge itself.
- Rename a conversation from the Mac.
- Markdown tables in conversations render as tables, with horizontal scrolling, column alignment and wrapped long cells.
- Account quota shows Antigravity (agy) and Qoder usage limits, including Qoder add-on credits and a note when a Qoder plan has no plan credits; agy conversations are counted in Usage.

### Improved
- The notch island stays above other notch apps by default (you can turn this off in Settings); the system menus still stay on top.
- agy panes keep their name when agy switches conversations, so agy sessions stay visible and reachable; their messages and titles show only what you typed.
- Conversation pages show paths and links as written, and a Claude `!` command and its output appear as "Terminal command / Terminal output".

### Fixed
- After pairing with its own Bridge, this Mac is now set to control and older "this Mac" device records are cleaned up.
- If you installed GitHub CLI with Homebrew's default layout, Settings no longer says GitHub CLI is unavailable.
- The installer no longer contains source paths from the build machine.

## 1.0 (157) · 2026-11-24

Built-in Palmhelm Bridge 0.3.16 (previously 0.3.15).

### New
- Palmhelm Bridge is now also available on its own for command-line users: see [bridge-0.3.16](https://github.com/forsakesoul/palmhelm/releases/tag/bridge-0.3.16). The Mac app remains the recommended way.

### Fixed
- Updated the WebSocket library used by the optional Feishu channel to fix a security issue (GO-2026-6278).
- The third-party notices inside the app now cover every component in Bridge 0.3.16.

## 1.0 (156) · 2026-11-21

Built-in Palmhelm Bridge 0.3.15 (previously 0.3.14).

### Improved
- Opening a very long reply for the first time is about twice as fast.

## 1.0 (155) · 2026-11-19

Built-in Palmhelm Bridge 0.3.14 (previously 0.3.13).

### Improved
- The conversation header is tidier: the title and the Chat / Terminal switch share the top line and stay visible while you scroll; status, model, Details and Show in Herdr sit on the line below and collapse as you scroll. In narrow windows, Show in Herdr shrinks to an icon and long titles are shortened in the middle.
- Teams with more than one Worker or Advisor (such as `_execute2` or `_advisor2`) now appear in their team group with the right role, instead of under "Ungrouped".
- "What's new" in the update banner opens the changelog in the app's language.

### Fixed
- Two messages on the About page ("Not running" for the built-in Bridge and "Time unknown") stayed in Chinese in the English interface.

## 1.0 (153) · 2026-11-19

Built-in Palmhelm Bridge 0.3.13 (previously 0.3.12).

### New
- Tells you when a new version is out: a dismissible banner at the top of the main window lets you download it, read what changed, or skip that version. In Settings › About you can turn off automatic checks or check now. It only asks GitHub for the latest version number, sends no personal data, and never downloads or installs anything by itself.

### Improved
- When you first open a conversation whose latest entries are taken up by long tool output, Palmhelm now loads a few more pages on its own and shows the full conversation, instead of waiting for you to click "Load earlier".
- The note after a mid-turn message is delivered now reads plainly: "Delivered to the working terminal; not yet confirmed in the current turn".

### Fixed
- The English interface used plurals for a count of 1 (such as "1 rules" and "1 read errors"); 49 strings corrected.
- New messages sometimes did not appear after earlier pages were loaded automatically.

## 1.0 (149) · 2026-11-18

Built-in Palmhelm Bridge 0.3.12 (previously 0.3.9).

### New
- Approval options, Issue task templates, history and inbox text follow the app language (Chinese / English).
- You can message any agent directly or dispatch an Issue task to it; executor and advisor panes are no longer refused.

### Improved
- Conversations, first sync, the terminal and the sidebar show placeholder skeletons while loading instead of a blank area.
- The message ledger and the conversation show the same current status; opening or returning to the ledger window refreshes it and fills in delivery receipts.

### Fixed
- A loaded conversation was covered by the skeleton after the window lost focus.
- Finished "result unknown" or paused commands stayed pinned to the end of the conversation.
- The built-in Bridge's child processes did not exit when the app quit or restarted.

## 1.0 (141) · 2026-11-17

Built-in Palmhelm Bridge 0.3.9 (previously 0.3.4).

### New
- Choose the app language (Chinese / English) in Settings; it applies immediately and follows the system language by default.
- Message ledger: see queued, delivered and stopped messages per target, with Markdown bodies, a copy button on each entry, and paging for long entries.
- Dispatch a GitHub issue or a hand-written task to an agent from the Mac.
- Manage several Codex / Claude account sources in Settings; usage is summed per account.
- Send mode: tap the hint line above the input to choose "Send after this turn", "Insert now", "Within 1 hour", "Within 24 hours" and more. The current mode is checked, and unavailable modes say why.

### Improved
- The conversation header collapses and expands with the scroll direction; the title shows the agent's identity and the model capsule drops its source prefix.
- Long replies collapse and expand with an icon; when expanded, the time and the collapse button share one line.
- Queued messages show a status card (queue position, paused, stopped and so on), including messages queued from other devices.
- Space groups in the sidebar are ordered by first run, pinning and drag-and-drop.
- Conversation titles skip generic or unsafe terminal titles.
- Long conversations open faster, and unchanged transcripts are no longer sent again.
- Scrolling a conversation and refreshing targets in the background no longer recompute the whole page, so long conversations stay smooth.

### Fixed
- The same message appeared as two bubbles in long conversations.
- An agent back to idle kept its target occupied because of an earlier "result unknown", so later messages could not be sent. The occupation is now released automatically with a prompt to check the terminal; nothing is resent.
- Sending while an input method was composing sent early or dropped characters.
- The "Back to latest" button was hidden behind the input field.
- Approval and reminder expiry times were inaccurate.
- The background Bridge's runtime identity record could be lost.
- Messages too large to display now say so.

## 1.0 (107) · 2026-11-12

First public release, notarized by Apple. Built-in Palmhelm Bridge 0.3.4.
