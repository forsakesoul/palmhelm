<div align="center">

# Palmhelm

[English](README.md) | 中文

**在 iPhone 和 Mac 上指挥终端里的编码 agent。**

[下载](#下载) · [快速上手](#快速上手) · [隐私](#隐私)

</div>

https://github.com/user-attachments/assets/d16935c4-b5a3-4e58-8f9e-e71cb3f2a95c

Claude Code、Codex 等 agent 跑在 [Herdr](https://herdr.dev) 窗格里，Claude Code、Codex 也可以跑在 Rex 里。Palmhelm 把它们的会话同步到手机与 Mac，让你阅读对话、排队发消息、处理审批与提问。

## 能做什么

<table>
<tr>
<td width="50%" valign="middle">

### 读会话

在手机与 Mac 上查看 agent 的对话。只显示用户与助手的正文，工具输出与思考不出现在这里。

</td>
<td width="50%" align="center">

<img src="docs/media/readme-read-zh.jpg" alt="iPhone 模拟器上的会话页：agent 回复它新建了 README，并说明改了什么" width="260">

</td>
</tr>
<tr>
<td width="50%" valign="middle">

### 排队发消息

agent 还在忙时，先把话排上，本轮结束后发送。草稿、等待空闲、排位各有说明，知道消息为什么还没发出。

</td>
<td width="50%" align="center">

<img src="docs/media/readme-queue-zh.jpg" alt="iPhone 模拟器上的消息区：一条排队中的消息，标着“队列第 1 位 · 等待目标空闲”" width="260">

</td>
</tr>
<tr>
<td width="50%" valign="middle">

### 审批与提问

在手机上处理 agent 的审批与提问。需要先在 Mac 上装好审批钩子，见[快速上手](#快速上手)。

</td>
<td width="50%" align="center">

<img src="docs/media/readme-approve-zh.jpg" alt="iPhone 模拟器上的确认页：允许 Bash 运行一次 git commit" width="260">

</td>
</tr>
<tr>
<td width="50%" valign="middle">

### 直连，数据留在本机

同一局域网或经 Tailscale 直连 Mac，中间没有 Palmhelm 自己的服务器。例外情况见[隐私](#隐私)。

</td>
<td width="50%" align="center">

<img src="docs/media/readme-direct.jpg" alt="插图：电脑与手机之间一条直连线，电脑旁是上锁的资料盒" width="100%">

<sub>插图，非界面截图</sub>

</td>
</tr>
</table>

### 其他能力

- **立即插入**：agent 正在工作时，把一句话插进当前回合。需手动开启，目前用于 Claude Code，不保证并入当前回合。
- **另一台 Mac 上操作**：一台 Mac 可以作为客户端，查看并操作另一台 Mac 上的会话。
- **Mac 内置 Bridge**：菜单栏与刘海常驻，Bridge 由 App 启动与停止。

## 支持范围与限制

- macOS 15 或更高版本，Apple 芯片（M 系列）的 Mac。
- 支持三种运行方式：在 [Herdr](https://herdr.dev) 窗格里运行的 agent；在 Rex 里运行的 Claude Code、Codex（需打开对应的审批钩子，Palmhelm 靠它发现会话）；在任意终端用 `ph claude` 或 `ph codex` 启动的 Claude Code、Codex（在 Mac 的「设置 → 引擎 → 终端命令」安装 `ph`）。其他终端会话不能接收 Palmhelm 发出的消息。
- 新配对的设备默认只读。要从它发消息或审批，须在 Mac 的设备表里改为「可控」。
- iPhone 版只在美区 App Store 上架，国区暂未上架。

## 下载

- Mac 版：[Palmhelm.dmg（最新版）](https://github.com/forsakesoul/palmhelm/releases/latest/download/Palmhelm.dmg)，已通过 Apple 公证。
- iPhone 版：[美区 App Store 上的 Palmhelm](https://apps.apple.com/us/app/palmhelm/id6833474015)（免费；国区暂未上架）
- 全部版本与校验值：[GitHub Releases](https://github.com/forsakesoul/palmhelm/releases)
- 下载页：<https://forsakesoul.github.io/palmhelm/>（源码在 [`docs/`](docs/index.html)）
- 命令行用户：Palmhelm Bridge 也可以不装 Mac App 单独运行（macOS 13 或更高版本，Apple 芯片与 Intel），见 [bridge-0.3.28](https://github.com/forsakesoul/palmhelm/releases/tag/bridge-0.3.28)。推荐仍是 Mac App。

## 快速上手

1. 在 Mac 上安装 [Herdr](https://herdr.dev)，在它的窗格里启动 Claude Code、Codex 等 agent。使用 Rex 的话，直接在 Rex 里启动 Claude Code 或 Codex。
2. 下载并安装上面的 Mac App，打开它。使用 Rex 的话，再到「设置 › 引擎 › 审批钩子」打开对应 agent 的开关（Codex 还要在里面运行 `/hooks` 信任 Palmhelm 的钩子），然后在会话里发一条消息，它才会出现在 Palmhelm 里。
3. 在「设置 › 连接与设备」打开「https 直连」，勾选局域网或 Tailscale 地址，然后点「立即重启」。
4. 从主窗口或菜单栏打开「配对新设备」。iPhone 打开 Palmhelm → 设置 → 扫码添加 Mac，扫描二维码，核对两边的证书短指纹一致，再点「配对这台 Mac」。手机要和 Mac 在同一 Wi-Fi，或同一个 Tailscale 网络。
5. iPhone 的「指挥台」里出现第一个会话。
6. 要发消息或审批，在「配对新设备」窗口的设备表里把这台手机从「只读」改为「可控」。
7. 要在手机上审批，还需在「设置 › 引擎 › 审批钩子」打开对应 agent 的开关。Codex 另外要在里面运行 `/hooks` 信任 Palmhelm 的钩子。

## 技能

编码 agent 交接 skill：免费、MIT 许可，让 agent 在你离开前写一份交接，区分已验证与未验证的内容。源码：[`skills/coding-agent-handoff/`](skills/coding-agent-handoff/)。文档页：<https://forsakesoul.github.io/palmhelm/handoff.html>

## 隐私

数据留在你的 Mac。会话记录、消息与审批都保存在本机数据目录。对话与数据在你的设备之间直接传输，没有 Palmhelm 自己的服务器。可选的飞书通道经飞书传输，iPhone 通知经 Apple 送达；Tailscale 无法直连时，会经其加密中继。完整政策见 [隐私政策](docs/privacy.html)。

## 文档与更新记录

本仓库放下载页、发行包说明、隐私政策，以及 MIT 许可的编码 agent 交接 skill（`skills/coding-agent-handoff`）。安装包发布在 GitHub Releases。

- 更新记录：[CHANGELOG.zh-CN.md](CHANGELOG.zh-CN.md)
- Mac 端源码：[palmhelm-mac](https://github.com/forsakesoul/palmhelm-mac)

## 许可说明

仅 skills/coding-agent-handoff 目录下的文件以该目录中的 MIT 许可开源，本仓库其余内容不适用。Palmhelm Bridge 是独立的专有二进制。
