# Gmail Spam badge cleaner

I'm an inbox zero guy, and unread emails raise my cortisol levels. That's not just true for normal emails but also for spam. Most of the emails in my Spam folder really are spam (thanks, Gmail, for catching them). But a "1" or "2" next to the spam label still raise my cortisol.

So this Google Apps Script asks Gemini to classify them. If an email looks like spam, it gets marked as read. If it's most likely not spam, it stays unread so I can take a look.

I hope this helps you drop your cortisol levels as well.

## Let your Agent set it up

Copy this into your Agent with the Chrome extension connected:

```text
Set up https://github.com/florinbarbisch/gmail-spam-badge-cleaner for my Gmail.
Read the README and Code.gs first. Then use Chrome to create a new project on
script.google.com called GmailSpamBadgeCleaner and paste in Code.gs.
Stop and let me do these myself: create a free Gemini API key on
aistudio.google.com, save it as the Script Property GEMINI_API_KEY, and approve
the Google permissions. Never ask me to paste the key into this chat.
Then run testSpamQuery and cleanSpamBadge (it starts as a dry run) and show me
the log. Only if I say it looks good, run goLive and installTrigger.
```

## Or do it yourself

1. Get a free API key from [Google AI Studio](https://aistudio.google.com).
2. Create a project on [script.google.com](https://script.google.com/create) and paste in [`Code.gs`](Code.gs).
3. Under **Project Settings > Script Properties**, add your key as `GEMINI_API_KEY`.
4. Run `cleanSpamBadge` and approve the permissions. This is a dry run, so it only logs what it would do.
5. Happy with the log? Run `goLive`, then `installTrigger`. It now checks your spam every 15 minutes.

To stop it, run `removeTrigger`. The other settings are explained at the top of `Code.gs`.

## Before you use it

- The sender, subject and first 600 characters of your unread spam go to Gemini. On the free tier, Google may use that to improve its products.
- Gemini can get it wrong and mark a real email as read. Nothing gets moved or deleted, so it's still in Spam until Gmail clears it after about 30 days.
- If spam stays unread for no reason, check **Executions** in Apps Script. API errors only show up there.
- It can't handle more than about 8 *kept* emails per day. The script stores the ID of every spam thread it leaves unread for 35 days, so it doesn't judge it again. Apps Script allows 9 KB for that list, which is about 280 IDs, or 8 per day. Emails marked as read don't count. Above the limit, saving the list fails: clear spam still gets marked as read, but new kept emails are judged again on every run and could end up marked as read by chance.

## License

[MIT + NO CLAUDE (MITNC-1.0)](LICENSE)
