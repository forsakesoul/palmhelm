<div align="center">

# Palmhelm

English | [中文](README.zh-CN.md)

**Watch and steer the coding agents running in your terminal, from your iPhone and Mac.**

[Download](#download) · [Quick start](#quick-start) · [Privacy](#privacy)

</div>

https://github.com/user-attachments/assets/cfdcb3b5-6b79-473d-aff2-683e375191c1

Claude Code, Codex and other agents run in [Herdr](https://herdr.dev) panes, and Claude Code and Codex can also run in Rex. Palmhelm syncs their sessions to your phone and Mac, so you can read the conversation, queue messages, and handle approvals and questions.

## What it does

<table>
<tr>
<td width="50%" valign="middle">

### Read sessions

Read the agent's conversation on your phone and Mac. Only the user and assistant text shows; tool output and reasoning do not.

</td>
<td width="50%" align="center">

<img src="docs/media/readme-read-en.jpg" alt="Session view in the iPhone Simulator: the agent says it created a README and what it wrote" width="260">

</td>
</tr>
<tr>
<td width="50%" valign="middle">

### Queue messages

While the agent is busy, queue a message to send after the current turn. Drafts, waiting for idle, and queue position each explain why a message has not gone out yet.

</td>
<td width="50%" align="center">

<img src="docs/media/readme-queue-en.jpg" alt="Messages in the iPhone Simulator: a queued message showing Queue position 1, waiting for the target to be idle" width="260">

</td>
</tr>
<tr>
<td width="50%" valign="middle">

### Approvals and questions

Handle approvals and questions from your agents on your phone. Install the approval hook on the Mac first; see [Quick start](#quick-start).

</td>
<td width="50%" align="center">

<img src="docs/media/readme-approve-en.jpg" alt="Confirmation sheet in the iPhone Simulator: allow Bash to run a git commit once" width="260">

</td>
</tr>
<tr>
<td width="50%" valign="middle">

### Direct connection, data stays home

Connect straight to your Mac on the same network or over Tailscale, with no Palmhelm server in between. See [Privacy](#privacy) for the exceptions.

</td>
<td width="50%" align="center">

<img src="docs/media/readme-direct.jpg" alt="Illustration: one direct line between a computer and a phone, with a locked file box beside the computer" width="100%">

<sub>Illustration, not a screenshot</sub>

</td>
</tr>
</table>

### More

- **Immediate insert**: slip a line into the current turn while the agent is working. You have to turn it on; it currently works with Claude Code, and joining the current turn is not guaranteed.
- **Use it from another Mac**: one Mac can act as a client to view and control the sessions on another Mac.
- **Built-in Bridge on Mac**: lives in the menu bar and the notch; the app starts and stops the Bridge.

## Support and limits

- macOS 15 or later, on a Mac with Apple silicon (M-series).
- You need one of these: agents running in [Herdr](https://herdr.dev) panes, Claude Code or Codex running in Rex (with that agent's approval hook turned on, which is how Palmhelm finds the session), or Claude Code or Codex started with `ph claude` or `ph codex` in any terminal (install `ph` on your Mac in Settings → Engine → Terminal command). Other terminal sessions can't receive messages from Palmhelm.
- A newly paired device is read-only. To send messages or approve from it, set it to "Can control" in the Mac's device table.
- The iPhone app is on the US App Store; it is not yet on the China mainland App Store.

## Download

- Mac: [Palmhelm.dmg (latest)](https://github.com/forsakesoul/palmhelm/releases/latest/download/Palmhelm.dmg). Notarized by Apple.
- iPhone: [Palmhelm on the US App Store](https://apps.apple.com/us/app/palmhelm/id6833474015) (free; not yet on the China mainland App Store)
- All releases and checksums: [GitHub Releases](https://github.com/forsakesoul/palmhelm/releases)
- Download page: <https://forsakesoul.github.io/palmhelm/> (source in [`docs/`](docs/index.html))
- Command-line users: Palmhelm Bridge also runs on its own, without the Mac app (macOS 13 or later, Apple silicon and Intel). See [bridge-0.3.28](https://github.com/forsakesoul/palmhelm/releases/tag/bridge-0.3.28). The Mac app remains the recommended way.

## Quick start

1. On your Mac, install [Herdr](https://herdr.dev) and start Claude Code, Codex or another agent in one of its panes. If you use Rex, start Claude Code or Codex there instead.
2. Download and install the Mac app above, and open it. If you use Rex, also turn on your agent's switch in Settings › Engine › Approval hook (for Codex, run `/hooks` inside it and trust Palmhelm's hook), then send a message in the session so that it appears in Palmhelm.
3. In Settings › Connection and devices, turn on "Direct https", turn on the local network or Tailscale address, then click "Restart now".
4. Open "Pair new device" from the main window or the menu bar. On your iPhone, open Palmhelm → Settings → Scan to add a Mac, scan the QR code, check that the short certificate fingerprints match, then tap Pair this Mac. The phone has to be on the same Wi-Fi as the Mac, or in the same Tailscale network.
5. Your first session appears on the iPhone's Helm tab.
6. To send messages or approve, change this phone from "Read-only" to "Can control" in the device table of the "Pair new device" window.
7. To approve from the phone, also turn on your agent's switch in Settings › Engine › Approval hook. For Codex, run `/hooks` inside it and trust Palmhelm's hook.

## Skills

Coding agent handoff: a free, MIT-licensed skill that has your agent write a handoff before you leave, separating what was verified from what was not. Source: [`skills/coding-agent-handoff/`](skills/coding-agent-handoff/). Page: <https://forsakesoul.github.io/palmhelm/handoff.html>

## Privacy

Your data stays on your Mac. Session records, messages and approvals are stored in the local data directory. Conversations and data travel directly between your devices, with no Palmhelm server in between. The optional Feishu channel goes through Feishu, iPhone notifications go through Apple, and Tailscale may use its encrypted relay when it cannot connect directly. Full policy: [Privacy policy](docs/privacy.html).

## Docs and changelog

This repository holds the download page, release notes, the privacy policy, and the MIT-licensed coding agent handoff skill in `skills/coding-agent-handoff`. The installers are on GitHub Releases.

- Changelog: [CHANGELOG.md](CHANGELOG.md)
- Mac app source: [palmhelm-mac](https://github.com/forsakesoul/palmhelm-mac)

## License

Only the files under skills/coding-agent-handoff are open source, under the MIT license in that folder. Everything else in this repository is not covered by it. Palmhelm Bridge is a separate, proprietary binary.
