<p align="center">
  <img src="assets/remotecat-icon.png" width="128" height="128" alt="RemoteCat app icon">
</p>

<h1 align="center">RemoteCat <sub>(formerly Chord)</sub></h1>

<p align="center">
  <strong>Use your Mac and your AI coding agents from your iPhone or iPad.</strong><br>
  Codex, Claude Code, and Antigravity on the plans you already pay for. Watch and control your Mac screen, and reach your Linux servers and other Macs, all from one native app.
</p>

<p align="center">
  <a href="https://github.com/tvytlx/RemoteCat/releases/latest"><img src="https://img.shields.io/github/v/release/tvytlx/RemoteCat?label=Download%20for%20macOS&logo=apple&logoColor=white&color=0A84FF&style=for-the-badge" alt="Download for macOS (latest release)"></a>
  <a href="https://apps.apple.com/app/apple-store/id6843275921?pt=125715166&ct=github_repo&mt=8"><img src="https://img.shields.io/badge/App%20Store-iPhone%20%26%20iPad-000000?logo=appstore&logoColor=white&style=for-the-badge" alt="Download on the App Store for iPhone and iPad"></a>
  <a href="https://remotecat.app/?utm_source=github&utm_medium=referral&utm_campaign=remotecat_repo"><img src="https://img.shields.io/badge/Website-remotecat.app-161618?style=for-the-badge" alt="Official website remotecat.app"></a>
</p>

<p align="center">
  <b>Free to download</b> · Free tier + one-time Pro upgrade · macOS 13.5+ · iOS / iPadOS 17+
</p>

<p align="center">
  <b>New to RemoteCat?</b> Follow the <a href="https://remotecat.app/docs?utm_source=github&utm_medium=referral&utm_campaign=remotecat_repo"><b>setup guide</b></a>. It takes you from installing the Mac app to approving your first task on iPhone.
</p>

> [!NOTE]
> This is the **official release repository for RemoteCat**, made by Yez, LLC. RemoteCat is **closed-source**. This repo holds the signed, notarized macOS builds and the auto-update feed. It does not contain source code.

<p align="center">
  <img src="assets/remotecat-overview.png" alt="RemoteCat: your Mac, servers and AI agents in your pocket. Works with Codex, Claude Code and Antigravity." width="820">
</p>

## Download

| Platform | Get it | Notes |
|---|---|---|
| **macOS** 13.5+ (Apple silicon & Intel) | **[Latest release →](https://github.com/tvytlx/RemoteCat/releases/latest)** | Download `RemoteCat-x.y.z.dmg` from **Assets** |
| **iPhone & iPad** (iOS / iPadOS 17+) | **[App Store →](https://apps.apple.com/app/apple-store/id6843275921?pt=125715166&ct=github_repo&mt=8)** | Free download. Pairs with RemoteCat on your Mac |
| First-time setup | **[Setup guide →](https://remotecat.app/docs?utm_source=github&utm_medium=referral&utm_campaign=remotecat_repo)** | Install, sign in to your AI tools, pair your iPhone, approve requests |
| Everything else | **[remotecat.app →](https://remotecat.app/?utm_source=github&utm_medium=referral&utm_campaign=remotecat_repo)** | Pricing, changelog, support |

**Install on Mac:** open the `.dmg` and drag **RemoteCat** into **Applications**. The app is signed and notarized by Apple. After that it updates itself.

## How it works

1. **Start RemoteCat on your Mac.** Your Mac becomes your personal hub. Projects, sessions, and keys stay on it.
2. **Sign in to your AI tools.** In RemoteCat's Settings, sign in to Codex, Claude Code, or Antigravity, or to all three. RemoteCat uses your own subscriptions or API keys.
3. **Pair your iPhone or iPad.** Install RemoteCat from the App Store and scan the QR code on your Mac (**Pair iPhone**).
   - **Direct connection** is **free** and needs no RemoteCat Account. Use the same Wi-Fi, or connect through Tailscale even when you're away from home.
   - **Encrypted Cloud Relay** requires **Pro** and the same RemoteCat Account on both devices. Using Wi-Fi or 5G alone doesn't determine whether you need Pro.

The [setup guide](https://remotecat.app/docs?utm_source=github&utm_medium=referral&utm_campaign=remotecat_repo) walks through each step.

## What you can do

<p align="center">
  <img src="assets/remotecat-mac.png" alt="RemoteCat on macOS: an AI session using Computer Use to run and verify an Xcode test suite" width="820">
</p>

- **See and control your Mac from your phone.** Show your whole Mac screen or one app window right inside the chat. Tap, scroll, and type on it, inline or full screen.
- **Approve Claude Code and Codex requests from your iPhone.** When an agent waits for permission, its chat shows an orange raised hand. Read the summary and tap **Allow** or **Decline**. Your answer clears the card on both devices.
  - Works for local projects created in RemoteCat on your Mac with **Approvals** set to **Ask Before Approval**. The default, Full Auto, shows no cards.
  - Your Mac must stay on, awake, and online.
  - Approve for free on the same Wi-Fi or through Tailscale, even away from home. Direct approvals need no RemoteCat Account. Only approvals sent through Cloud Relay require Pro.
- **Let an AI agent use your Mac (Computer Use).** Ask the agent to open apps, click through the UI, or check a build. You watch every step live. With **Ask Before Approval**, every click or keystroke waits for your Approve / Decline on Mac or iPhone.
- **Use the AI plans you already pay for.** RemoteCat runs the official Codex, Claude Code, and Antigravity CLIs on your Mac. It adds no token markup and needs no third-party API keys. You can see how much of your 5-hour and 7-day quota is left, including in a Home Screen widget.
- **Build a team of AI agents.** Coordinator Bots are AI teammates with a lasting role. They split work across parallel workers, choose a model for each task, run on a schedule (Routines), and report back.
- **Reach every machine you use.** Add other Macs as RemoteCat Nodes. Reach Linux servers through your Mac's existing SSH setup, with nothing to install on the server.
- **Keep secrets out of chat.** You enter API keys into a local Mac Vault, outside the conversation. They are stored in an owner-only (`0600`) file on your Mac.
- **Open your own tools in Deck.** Ask an agent to build a small tool, such as a review queue, a gallery, or a dashboard. It stays on your Mac and opens in RemoteCat's Deck.
- **Set up Skills and MCP servers once.** Configure them on your Mac and use them from all three CLIs.

> [!NOTE]
> Live Mac screen viewing and control, Deck, and interactive sign-in/secret cards on iPhone and iPad require **RemoteCat 1.4.0 or later** on your mobile device. (Basic chat and standard permission approvals continue to work with RemoteCat 1.3.0.)

<p align="center">
  <img src="assets/remotecat-iphone-live-control.png" alt="iPhone: live Mac screen inside a chat while the agent opens a file in Preview" width="250">
  &nbsp;
  <img src="assets/remotecat-iphone-agent-workers.png" alt="iPhone: a coordinator splits one request across three parallel workers" width="250">
  &nbsp;
  <img src="assets/remotecat-ipad-servers.png" alt="iPad: Servers view with the primary Mac, two Mac nodes and two SSH Linux servers" width="250">
</p>

## Free and Pro

RemoteCat is free to download on Mac, iPhone, and iPad. Pro is a **one-time purchase, not a subscription**. One license unlocks your Macs, iPhone, and iPad when you sign in with the same RemoteCat Account. You can buy it on the website or in the iOS app. AI model usage is not included: RemoteCat uses your own Codex / Claude Code / Antigravity plans.

| | **Free** | **Pro** |
|---|---|---|
| Local Mac projects | 1 AI CLI (Codex, Claude Code, *or* Antigravity) | Codex, Claude Code **and** Antigravity side by side, multiple accounts, Home Screen quota widget |
| iPhone / iPad connection | Direct on the same Wi-Fi or via Tailscale, even away from home. No RemoteCat Account needed | Adds encrypted **Cloud Relay** with a RemoteCat Account |
| Approve Claude Code / Codex requests on iPhone | ✓ Direct on the same Wi-Fi or via Tailscale, including away from home | ✓ Also through Cloud Relay |
| See and control your Mac screen | ✓ on local Wi-Fi | ✓ also through Cloud Relay |
| File transfer between iPhone, iPad, and Mac | Up to 2 GB, direct over Wi-Fi or Tailscale | Adds up to 500 MB over 5G (encrypted cloud delivery) |
| Local `0600` Mac Vault | ✓ | ✓ |
| Coordinator Bots, Routines, parallel workers | — | ✓ |
| Computer Use (AI controls Mac apps) and Deck tools | — | ✓ |
| Remote Mac Nodes and Linux SSH servers | — | Unlimited |
| Shared Skills and MCP for all CLIs | — | ✓ |

See the current price on the [pricing page](https://remotecat.app/pricing?utm_source=github&utm_medium=referral&utm_campaign=remotecat_repo).

## Privacy and security

- **Direct when possible.** On your Wi-Fi or Tailscale, your iPhone or iPad talks to your Mac directly, and no data goes through RemoteCat servers.
- **End-to-end encrypted relay (Pro).** Devices pin each other's Ed25519 keys when you scan the QR code. Each message is encrypted on the device with Apple CryptoKit (X25519 and ChaCha20-Poly1305). The relay only passes encrypted data along and keeps no chat history.
- **Your AI accounts stay on your Mac.** RemoteCat uses the official CLIs you have installed, with your own sign-ins.
- **Signed builds.** The macOS app is notarized by Apple. Updates are signed with Sparkle EdDSA and checked before they install.

See the [privacy policy](https://remotecat.app/privacy) and [terms](https://remotecat.app/terms).

## Requirements

- **Mac:** macOS 13.5 (Ventura) or later, Apple silicon or Intel (Universal app).
- **iPhone / iPad:** iOS 17 or iPadOS 17 or later. Live Mac screen viewing and control, Deck, and interactive sign-in/secret cards require RemoteCat 1.4.0 or later on your mobile device (basic chat and standard permission approvals continue to work with RemoteCat 1.3.0).
- **AI tools:** at least one official CLI installed and signed in on your Mac: OpenAI Codex, Anthropic Claude Code, or Google Antigravity. You use your own plan.
- **Away from home:** Tailscale, for a free direct connection, or RemoteCat Pro for Cloud Relay.
- **Optional:** SSH access to Linux servers you want to add (Pro).

## Formerly Chord & repository rename

RemoteCat used to be called **Chord**, and this repository was previously named **`tvytlx/chord-releases`** before being renamed in place to **`tvytlx/RemoteCat`**. Builds up to 1.7.8 are named `Chord-x.y.z`, and builds from 1.8.0 on are named `RemoteCat-x.y.z`.

- **You don't need to do anything.** GitHub redirects the old address seamlessly. Installed copies of Chord and RemoteCat keep finding updates through their built-in update feed.
- **Old links and downloads stay available.** Earlier `Chord-x.y.z.dmg` builds and links to `github.com/tvytlx/chord-releases/...` continue to redirect here under [Releases](https://github.com/tvytlx/RemoteCat/releases).
- **Only official builds are here.** Every release is signed and notarized. Download RemoteCat from this page, the App Store, or [remotecat.app](https://remotecat.app/?utm_source=github&utm_medium=referral&utm_campaign=remotecat_repo).

## Help and feedback

- **Docs:** [remotecat.app/docs](https://remotecat.app/docs?utm_source=github&utm_medium=referral&utm_campaign=remotecat_repo)
- **What's new:** [remotecat.app/changelog](https://remotecat.app/changelog?utm_source=github&utm_medium=referral&utm_campaign=remotecat_repo) and [Releases](https://github.com/tvytlx/RemoteCat/releases)
- **Report a bug:** [open an issue](https://github.com/tvytlx/RemoteCat/issues). The website's "Report Bug" link opens the same list.
- **Account, billing, or anything else:** [remotecat.app/support](https://remotecat.app/support?utm_source=github&utm_medium=referral&utm_campaign=remotecat_repo)

---

<sub>© 2026 Yez, LLC. All rights reserved. RemoteCat is proprietary software, and use is subject to the <a href="https://remotecat.app/terms">Terms of Use</a>. Codex, Claude Code, and Antigravity are trademarks of their respective owners. RemoteCat is not affiliated with OpenAI, Anthropic, or Google.</sub>
