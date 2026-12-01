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

- [Windows installer](https://github.com/heyshantanugupta/autosmm-lite-updates/releases/download/v1.3.0/AutoSMM-Lite-Setup-1.3.0-windows-x64.exe)
- [Mac, Apple chip (M1 or newer)](https://github.com/heyshantanugupta/autosmm-lite-updates/releases/download/v1.3.0/AutoSMM-Lite-1.3.0-mac-arm64.dmg)
- [Mac, Intel chip](https://github.com/heyshantanugupta/autosmm-lite-updates/releases/download/v1.3.0/AutoSMM-Lite-1.3.0-mac-x64.dmg)

All versions are on the [Releases page](https://github.com/heyshantanugupta/autosmm-lite-updates/releases).

The apps are not code signed yet, so the first launch shows a warning.

- **Windows:** choose "More info", then "Run anyway".
- **Mac:** open System Settings > Privacy & Security and click "Open Anyway". Or run `xattr -cr "/Applications/AutoSMM Lite.app"` in Terminal once.

## What it does

- **Builds the strategy:** positioning, audiences, content themes, which platforms to use, a weekly rhythm and what to measure.
- **Writes the posts:** drafts for LinkedIn, Instagram, X, Facebook, YouTube, TikTok and Reddit, using only the facts you give it.
- **Checks every draft:** flags claims and numbers that are not in your facts, and phrases you told it never to say.
- **Creates images:** gives you a clear, ready-to-paste prompt for Gemini or ChatGPT, in the TheInterviews colors and the right shape for each platform.
- **Gets you posting:** copies the post and opens the platform. Adds tracked links so you can see what brings people in.
- **Exports the plan:** download the strategy as PDF or Word.
- **Outreach (new):** an Outreach section inside the app for the company Google mailbox. It shows who needs a reply, drafts replies, first emails and follow-ups, and suggests replies to LinkedIn comments. Nothing sends without your approval unless you turn on automatic follow-ups. It has its own passcode and runs only on your computer. [Setup guide](OUTREACH-SETUP.md)
- **Shows what changed:** a "What's new" button in the app footer lists the changes in each version, and opens once after you update.

## How to use it

1. Open the app, go to Settings and choose a model provider. Paste your own API key, or turn on Demo mode to look around without one.
2. Fill in the brief, or click "Load the TheInterviews.ai example".
3. Review the strategy, pick a platform and post types, then edit and copy your drafts.

Your key stays on your computer and is only sent to the model provider you pick.

## What's new

<!-- whats-new:start -->
### 1.3.0: Passcode is now your choice

- The first time you open Outreach you can set a passcode or continue without one.
- Outreach Settings has a new Passcode card: change your passcode, turn it off, or turn it on later.
- Sign out only shows when a passcode is set.

### 1.2.3: Roomier layout and a colorful Outreach

- The app now uses the full width of your window instead of a centered column, on a big screen as well as a small one.
- Outreach has a new look: colored section tabs, softer cards, clearer spacing and gradient buttons that match the rest of the app.
- The footer now links to GitHub only.

### 1.2.0: Update from inside the app

- New Check for updates button in the footer. It finds the newest version, downloads it, checks the file is genuine and starts the installer.
- The update notice now has an Update now button, and the app looks for updates every time it opens.
- On Mac the download opens so you can drag the app into Applications. The portable Windows version saves the new file to Downloads.
<!-- whats-new:end -->

Every release page lists its changes too, and the app shows them in its footer under "What's new".

## Updates

Open AutoSMM Lite and choose **Check for updates** in the footer. It finds the newest version, downloads it, checks it and starts the installer. The app also looks each time it opens.

## License

Copyright 2026 Shantanu Gupta. All rights reserved. AutoSMM Lite is proprietary software built for TheInterviews.ai. It is not open source and is not offered for general use. See the [LICENSE](LICENSE) file.
