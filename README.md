# My Day Agent

A free, open-source schedule and habit tracker for iPhone, with an AI agent you can talk to.
It runs as a web app from GitHub Pages and keeps all your data on your phone.

## What it does

- **Today**: your day as an arc from wake-up to bedtime. Each task is a dot on the arc, the sun shows the current time, and the colours follow the real sky.
- **Plan**: one-off tasks and repeating routines (every day, weekdays or weekends). Tap the circle to mark a task done.
- **What I did**: a quick log of what you actually did, saved with the time.
- **Habits**: tick off each day and see your streak, plus how much of your plan you finished over the last 7 days.
- **Agent**: chat in plain English, for example "add gym 7 to 8 pm on weekdays", "I just finished reading" or "how did I do this week?". The agent adds, edits and ticks things off for you, and every change has an Undo button.
- **Voice**: tap the blue mic (or "Say what you did" on Today) and just talk. The agent hears it and updates your plan, habits and log. Needs the Gemini key.
- **Day summaries**: tell the agent your whole day in one go, in any order. It splits it into separate activities with times, categories (work, learning, health, social, personal, rest) and durations, ticks off matching plan items and habits, and adds anything you plan for later.
- **Goals**: set a big goal with a finish date, like "finish a 320-page book by 31 December". It adds one step to your plan each day ("Atomic Habits: 15 pages") and adjusts the daily amount if you fall behind. You can also just tell the agent about the goal or your progress.
- **Learns your patterns**: the agent looks at the last 14 days (what you usually do, skip, and when) and the notes it has saved about you, so its plans and reviews fit how you actually live. You can see and delete those notes in Settings.
- **Backup**: download your data as a file and restore it later.

## Put it on your iPhone (about 10 minutes, free)

1. Create a free account at [github.com](https://github.com).
2. Click **+** (top right), then **New repository**. Name it `my-day-agent`, choose **Public**, and click **Create repository**.
   A free GitHub account can only publish Pages sites from public repositories. Your code is public; your data is not, because it never leaves your phone.
3. On the new repository page, click **uploading an existing file**. Drag in every file from this folder: `index.html`, `sw.js`, `manifest.webmanifest`, `icon-180.png`, `icon-192.png`, `icon-512.png`, `README.md` and `LICENSE`. Click **Commit changes**.
4. Open **Settings**, then **Pages**. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick the branch **main** and the folder **/ (root)**, and click **Save**.
5. Wait one or two minutes and refresh the Pages screen. It will show your link, like `https://YOUR-USERNAME.github.io/my-day-agent/`.
6. On your iPhone, open that link in **Safari**. Tap **Share**, then **Add to Home Screen**. Keep **Open as Web App** switched on and tap **Add**.

## Connect the free AI model

The app works without AI. To use the Agent tab:

1. Get a free key from Google AI Studio at [aistudio.google.com/apikey](https://aistudio.google.com/apikey) (no card needed), or from OpenRouter at [openrouter.ai/keys](https://openrouter.ai/keys).
2. In the app, open **Settings**, choose the service, paste the key and tap **Test connection**.

Your key is saved only on your phone and is sent only to the service you chose. **Never put your key in any file on GitHub.**

Free tiers have request limits. If the agent says the limit is used up, wait a minute, or try again the next day.

## Your data

- Everything is stored inside the web app on your iPhone. Nothing is sent to GitHub.
- When you use the agent, your plan, habits and today's log are sent to the AI service you picked so it can answer.
- If you delete the Home Screen app, its data is deleted too. Use **Settings > Download backup** now and then.

## Updating the app

Edit the files on GitHub (or upload new copies). Then open `sw.js` and change the `VERSION` line, for example from `mda-v1.0.0` to `mda-v1.0.1`, so phones fetch the new version. Close and reopen the app on your phone to see the update.

## What it can't do yet

- **No reminder notifications.** Push notifications for web apps need a small server, which this version doesn't have.
- **No automatic tracking** of app usage, steps or places. You log things yourself or tell the agent.
- **One device only.** There is no sync between phones; use backup and restore to move data.

## Licence

MIT. See `LICENSE`.
