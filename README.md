# Hireable

![Hireable banner](banner.svg)

**Score it → fix it → export it.** Paste a resume, get an AI Hireability score, apply fixes that quote your own words, and export the result.

## Run it

1. Double-click `index.html`.
2. Open the **Groq connection** box, paste a free Groq API key, click **Connect**.
3. Click **Weak example** → **Analyze with AI**.
4. Click **Apply** on a card → watch the score move → **Undo last fix** restores it.

The key stays in your browser session (`sessionStorage`) and is never written to a file or the repo. You need an internet connection and a free Groq key; there is no offline fallback.

## What it does

- **Review** — AI score ring with before/after, a visible rule-by-rule breakdown, detected skills, and up to 5 ranked advice cards. Every card quotes your exact text, explains the problem, suggests a fix, and offers Apply/Dismiss.
- **Honest by design** — it only uses skills found in your resume, and any invented number in a suggestion becomes `[add your number]`.
- **Exports** — copy the improved text or download it as `.txt`.

## Tech

Single `index.html` with inline CSS and JavaScript. No packages, no build step, no external fonts. One API call to Groq (`openai/gpt-oss-20b` by default). The app is deliberately AI-only.

## Files

| File | Purpose |
|---|---|
| `index.html` | The entire application |
| `banner.svg` | Repository banner |
| `README.md` | This guide |
| `LICENSE` | License |
| `.gitignore` | Ignores local secrets and build output |
