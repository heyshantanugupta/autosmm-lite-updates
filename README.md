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

- [Windows installer](https://github.com/heyshantanugupta/autosmm-lite-updates/releases/download/v1.3.6/AutoSMM-Lite-Setup-1.3.6-windows-x64.exe)
- [Mac, Apple chip (M1 or newer)](https://github.com/heyshantanugupta/autosmm-lite-updates/releases/download/v1.3.6/AutoSMM-Lite-1.3.6-mac-arm64.dmg)
- [Mac, Intel chip](https://github.com/heyshantanugupta/autosmm-lite-updates/releases/download/v1.3.6/AutoSMM-Lite-1.3.6-mac-x64.dmg)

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
### 1.3.6: Contacts, LinkedIn tab and help bubbles

- Every window has a round X button in the top right as well as Esc, and What's new opens on top of Settings.
- Short pages no longer show an empty scroll area, and the background tint is stronger.
- New contact form in Outreach, and a LinkedIn tab in Settings with two ways to connect: through email, or the LinkedIn app when it is approved.
- Small "i" help bubbles next to fields, titles and tabs that say what to do.
- Mailbox form can read Google's JSON file, so nothing needs copying by hand.
- No more empty scroll area in Outreach.
- Checking for updates always asks for a fresh copy, so a new version shows up right away.

### 1.3.2: Better drafts and a roomier layout

- Outreach emails, replies, follow-ups and LinkedIn comment replies are now written to a stricter brief, with guidance for common situations such as price questions, fairness questions and polite no's.
- Replies, follow-ups and first emails are now tailored to who you are writing to, using their name, organization, your contact notes, the email domain and earlier conversations, without guessing facts about them.
- Every Outreach draft now gets an editor pass that fixes unsupported claims, filler and extra asks, and anything left over shows up as a Check before sending note.
- Post drafts now warn about risky wording (promises about scoring, bias or hiring outcomes) and about hype or filler phrases.
- The main page now uses the full window width instead of a narrow left column, and 90% is the new default interface size.
- Settings now opens in a window over the page.
- Small animations for hovering, pressing buttons, choosing options, selecting drafts and opening windows, plus a soft glowing highlight that glides to the tab you are on in both the main switch and Outreach.
- One Settings button for the whole app. Its window has App and AI, and Outreach (mailbox, passcode, follow-up rules) side by side.
- The header now shows the AI model and whether a mailbox is connected, and both open Settings when clicked.
- The update notice shows in both Social posts and Outreach, and the first page greets you by time of day.
- The step list no longer shows Platform as done when Strategy is not.
- One AI model and key for the whole app, set once in Settings and used by both Social posts and Outreach.
- Settings has three tabs: App and AI, Mailbox and Outreach. The mailbox shows in the header for both sections.
- Runs as a web app too: `npm run web` starts everything on your own computer, with the same features as the desktop app.

### 1.3.1: License and a Version section in Settings

- AutoSMM Lite is now under its own proprietary license, built for TheInterviews.ai. The MIT license is gone, and the footer links to the new license.
- Settings has a new Version section with your version number, What's new, and Check for updates.
- The footer is simpler: version, who it was designed for and built by, and the license.
<!-- whats-new:end -->

Every release page lists its changes too, and the app shows them in its footer under "What's new".

## Updates

Open AutoSMM Lite and choose **Check for updates** in the footer. It finds the newest version, downloads it, checks it and starts the installer. The app also looks each time it opens.

## License

Copyright 2026 Shantanu Gupta. All rights reserved. AutoSMM Lite is proprietary software built for TheInterviews.ai. It is not open source and is not offered for general use. See the [LICENSE](LICENSE) file.
