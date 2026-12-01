<div align="center">

<img src="logo.png" alt="AutoSMM Lite logo" width="88">

# AutoSMM Lite

**Designed for TheInterviews**

A social media agent for TheInterviews.ai. Tell it about the product once, and it plans the strategy and writes the posts for LinkedIn, Instagram, X, Facebook, YouTube, TikTok and Reddit.

![Platforms](https://img.shields.io/badge/platform-Windows%20%7C%20macOS-2f5ff0)
![Bring your own key](https://img.shields.io/badge/bring%20your%20own-API%20key-6dbf8b)
![Human in the loop](https://img.shields.io/badge/you%20post-never%20auto--posts-0a0d24)
![Source](https://img.shields.io/badge/source%20code-private-4a5568)

<br>

</div>

> [!IMPORTANT]
> **It never posts for you.** You edit each draft, copy it, and publish it yourself.

<p align="center">
  <img src="docs/images/brief.png" alt="The brief screen, filled in with the TheInterviews.ai example" width="49%">
  <img src="docs/images/strategy.png" alt="The strategy screen" width="49%">
</p>

## Download

- [Windows installer](https://github.com/heyshantanugupta/autosmm-lite-updates/releases/download/v1.0.3/AutoSMM-Lite-Setup-1.0.3-windows-x64.exe)
- [Mac, Apple chip (M1 or newer)](https://github.com/heyshantanugupta/autosmm-lite-updates/releases/download/v1.0.3/AutoSMM-Lite-1.0.3-mac-arm64.dmg)
- [Mac, Intel chip](https://github.com/heyshantanugupta/autosmm-lite-updates/releases/download/v1.0.3/AutoSMM-Lite-1.0.3-mac-x64.dmg)

All versions are on the [Releases page](https://github.com/heyshantanugupta/autosmm-lite-updates/releases).

The apps are not code signed yet, so the first launch shows a warning.

- **Windows:** choose "More info", then "Run anyway".
- **Mac:** open System Settings > Privacy & Security and click "Open Anyway". Or run `xattr -cr "/Applications/AutoSMM Lite.app"` in Terminal once.

## AutoSMM Outreach (mailbox tool)

A second download for the admin: it tracks the company Google mailbox, shows who needs a reply, and drafts replies, first emails and follow-ups. It runs only on your own computer at `localhost`, needs a passcode, and nothing sends without your approval unless you turn on automatic follow-ups. It comes with its own copy of Node, so there is nothing to install.

- [Windows (zip)](https://github.com/heyshantanugupta/autosmm-lite-updates/releases/download/v1.1.0/AutoSMM-Outreach-1.1.0-windows-x64.zip)
- [Mac, Apple chip (zip)](https://github.com/heyshantanugupta/autosmm-lite-updates/releases/download/v1.1.0/AutoSMM-Outreach-1.1.0-mac-arm64.zip)
- [Mac, Intel chip (zip)](https://github.com/heyshantanugupta/autosmm-lite-updates/releases/download/v1.1.0/AutoSMM-Outreach-1.1.0-mac-x64.zip)

Unzip, then double-click `Start AutoSMM Outreach.bat` (Windows) or right-click `Start AutoSMM Outreach.command` and choose Open (Mac). The zip includes a setup guide for the one-time Google connection.

## What it does

- **Builds the strategy:** positioning, audiences, content themes, which platforms to use, a weekly rhythm and what to measure.
- **Writes the posts:** drafts for LinkedIn, Instagram, X, Facebook, YouTube, TikTok and Reddit, using only the facts you give it.
- **Checks every draft:** flags claims and numbers that are not in your facts, and phrases you told it never to say.
- **Creates images:** gives you a clear, ready-to-paste prompt for Gemini or ChatGPT, in the TheInterviews colors and the right shape for each platform.
- **Gets you posting:** copies the post and opens the platform. Adds tracked links so you can see what brings people in.
- **Exports the plan:** download the strategy as PDF or Word.
- **Shows what changed:** a "What's new" button in the app footer lists the changes in each version, and opens once after you update.

## How to use it

1. Open the app, go to Settings and choose a model provider. Paste your own API key, or turn on Demo mode to look around without one.
2. Fill in the brief, or click "Load the TheInterviews.ai example".
3. Review the strategy, pick a platform and post types, then edit and copy your drafts.

Your key stays on your computer and is only sent to the model provider you pick.

## What's new

<!-- whats-new:start -->
### 1.0.3: A new logo

- New logo: a post card with a green dot, in black, white and TheInterviews green.

### 1.0.2: Sharper posts, on-brand images and a What's new window

- New logo: six bold rays in black, white and TheInterviews green.
- Strategies and drafts are written to a company standard: candidates and hiring teams are kept separate, and posts never imply a score predicts job performance.
- Image prompts are now clear, step-by-step instructions for Gemini or ChatGPT, using the TheInterviews navy, blue and green palette and the right shape and safe areas for each platform.
- What's new: a button in the footer shows what changed in each release, and it opens by itself once after you update.
- Interface size: choose 80% to 125% in Settings to fit more on screen or read more easily.
- Light and dark mode: a sun and moon button in the header switches between them.

### 1.0.1: AutoSMM Lite, designed for TheInterviews

- The app is now called AutoSMM Lite and uses the TheInterviews colors.
- The version number is shown in the footer.
- The app tells you when a newer version is available. It only tells you, and never installs anything.
- Installers are published on the public downloads page.
<!-- whats-new:end -->

Every release page lists its changes too, and the app shows them in its footer under "What's new".

## Updates

The app checks this page once a day. When a newer version is out, it shows a notice with a link here. It never installs anything by itself.
