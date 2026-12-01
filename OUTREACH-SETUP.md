# Outreach setup

Outreach is a section inside AutoSMM Lite (the **Outreach** button at the top of the app). It reads and sends mail from the company Google mailbox, drafts emails with your AI key, and tracks follow-ups. It runs only on your own computer. Nothing is uploaded anywhere except to Google and your AI provider.

You do not install anything extra. Open AutoSMM Lite, choose **Outreach**, and decide the first time whether to protect it with a passcode. If you set one, it keeps other people on this computer out of the mailbox. There is no reset, so keep it safe. You can change it, turn it on or turn it off any time in Outreach Settings.

## 1. Create the Google connection (once, about 10 minutes)

This needs someone with Google Workspace admin rights for the company domain.

1. Go to https://console.cloud.google.com and create a project named `AutoSMM Outreach` (inside your company organization).
2. Open APIs and Services, then Library. Search for **Gmail API** and choose Enable.
3. Open Google Auth Platform (also called OAuth consent screen). Choose Get started. Enter an app name and your support email. For Audience choose **Internal**. Add a contact email and finish.
   Internal means only people in your company domain can sign in, and Google does not require a review.
4. Open Clients, then Create client. Choose application type **Desktop app**, give it a name, and create it.
5. Copy the **Client ID** and **Client secret**.

In AutoSMM Lite, open Outreach, then Settings. Paste both values under Google client and choose Save. Then choose **Connect a Google mailbox**. Google opens in your normal browser. Sign in with the company mailbox and allow access, then return to the app. You can connect up to two mailboxes.

## 2. Add your AI key and company facts

In Outreach Settings, choose a provider, paste your API key, and save. Check the company facts and the Never say list. Every email is written only from these.

## 3. Use it

- **Inbox:** Sync mailbox, then open a conversation and choose Draft a reply. Drafts go to the Queue.
- **New email:** write a first email to someone new. Choose whether to follow up if they do not reply.
- **Queue:** edit a draft, then Send now. Nothing is sent without you, except automatic follow-ups if you turn them on.
- **Follow-ups:** in Settings choose Ask me first, or Send automatically. Automatic sends only happen in business hours, never above the daily limit, only for conversations marked Follow up, and stop when they reply.
- **LinkedIn:** LinkedIn emails the page admin about comments, replies, mentions and reactions on the company page. Turn those notifications on for the page and send them to the connected mailbox. They appear on the LinkedIn tab, newest first, with a link to open each one. Choose Write 3 replies for reply options, copy one, post it on LinkedIn yourself, then Mark as replied. Likes and reactions have their own list.

Follow-up checks run every 30 minutes, so AutoSMM Lite has to be open for them to run.

## Where your data is

Everything is saved in the folder `AutoSMM-Outreach-Data` in your user folder, outside the app. Updating AutoSMM Lite keeps your data.

## Safety notes

- Outreach listens only on this computer, and asks for the passcode if you set one.
- Mailbox access and the AI key are stored on this computer only. Treat the data folder like a password file.
- Do not share the data folder or the passcode.
