# Shadow Day Tracker

An interactive shadow day evaluation tool for Alpha School guides.

## What this is

A single-page mobile-friendly tracker that walks you through six designed test moments during a prospective guide's shadow day. As you tap through, it auto-aggregates your observations into:

- The 7-dimension official Alpha rubric (six original + Flexibility/Solo Capacity)
- The 12-question Google form responses
- A pre-written justification paragraph

## The six test moments

1. **Cold Launch** (5 min) — they run the first 90 seconds of launch with no prep
2. **Data Task** (10 min) — they review your DRI's daily/weekly sheet and pick two students to check in with first
3. **Tech Fluency Block** (25 min) — they build a one-page weekly motivation board for the cohort using your DRI sheet, drafting copy with AI and designing it in any tool
4. **Guide Don't Solve** (30 min) — they're assigned a struggling student and have to be that kid's guide for a full block
5. **Solo Check Chart Time** (15 min) — they run check chart time alone, no warning, no scaffolding
6. **Debrief** (5 min) — they reflect on a moment of uncertainty from the day

## Features

- **Descriptive options.** Instead of vague tier ratings, every question shows specific behavioral options (e.g. "Owned it immediately" vs "Hesitated, needed prompting"). You're identifying what you saw, not rendering judgment.
- **Auto-save.** Every tap is saved to your browser's localStorage. Close the tab, come back later, your progress is right where you left it.
- **Saved candidates archive.** Tap "Save This Candidate to History" after generating responses. All saved candidates are stored locally on your device and accessible from the Saved Candidates button at the top.
- **Skip tasks that didn't happen.** Mark any task as "didn't run" with one tap. The aggregator excludes N/A items from rubric inference.

## Files

- `index.html` — the entire app (single file, no build step)
- `vercel.json` — clean URLs config
- `README.md` — this file

## Deploy to Vercel (3 minutes)

### Option 1: Drag and drop (easiest)
1. Go to [vercel.com/new](https://vercel.com/new)
2. Sign in (free account works)
3. Drag the `shadow-tracker` folder onto the import screen
4. Click **Deploy**
5. You'll get a URL like `shadow-tracker-abc123.vercel.app`
6. Share with colleagues

### Option 2: Vercel CLI
```bash
npm i -g vercel
cd shadow-tracker
vercel
```

### Option 3: GitHub + Vercel (best for ongoing edits)
1. Create a new GitHub repo
2. Push these files to it
3. Go to [vercel.com/new](https://vercel.com/new)
4. Import the repo
5. Click Deploy
6. Future edits auto-deploy

## Custom domain (optional)
In Vercel dashboard go to **Settings → Domains** and add a custom subdomain. If Alpha owns a domain, you can point something like `shadow.alphaschool.com` at it.

## Sharing with colleagues
Just send them the Vercel URL. No login, no install, works on any phone or laptop.

## Notes on data storage

- All saved candidates and in-progress sessions live in the browser's localStorage on the device they were saved on. They do NOT sync across devices or guides.
- If a colleague needs the same archive, they need to save candidates on their own device.
- Clearing browser data clears the archive. For high-stakes evaluations, copy the full summary text into a more permanent system after each candidate.

## Future ideas
- Sync archive across devices via a backend (would need accounts)
- Export saved candidates as CSV or PDF
- Compare two candidates side by side
