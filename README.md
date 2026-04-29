# PitchCraft — Simform Presales Intelligence

Deploy to Vercel in 3 steps — no coding required.

## Deploy

### Step 1 — Upload to GitHub
1. Go to github.com → New repository → name it `simform-pitchcraft`
2. Upload all files in this folder (index.html, vercel.json, package.json, api/claude.js)

### Step 2 — Deploy to Vercel
1. Go to vercel.com → Sign up free with your GitHub account
2. Click "Add New Project" → Import your `simform-pitchcraft` repo
3. Click Deploy (no build settings needed)

### Step 3 — Add your API Key
1. In Vercel dashboard → your project → Settings → Environment Variables
2. Add: `ANTHROPIC_API_KEY` = `sk-ant-your-key-here`
3. Get your key at: console.anthropic.com
4. Click Redeploy

Your app is now live at `https://simform-pitchcraft.vercel.app`

## What's included
- Slide Script Generator — upload proposal screenshots, get word-for-word pitch scripts
- Q&A Coach — AI chat tuned to Simform's real call language
- Objection Playbook — 28 pre-loaded objections with answers
- Simform Persona — real phrases from actual proposal call transcripts

## Local development
```bash
npm install -g vercel
ANTHROPIC_API_KEY=sk-ant-... vercel dev
# Open http://localhost:3000
```
