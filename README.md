# Hireable

**Build it → score it → fix it → export it.** Paste a resume or build one from a template, get an AI Hireability score, apply fixes that quote your own words, and export the result.

## Run it

1. Double-click `index.html`.
2. Open the **Groq connection** box, paste a free Groq API key, click **Connect**.
3. Click **Weak example** → **Analyze with AI**.
4. Click **Apply** on a card → watch the score move → **Undo last fix** restores it.

The key stays in your browser session (`sessionStorage`) and is never written to a file or the repo.

`ai-test.html` is a small private page for checking that your browser can reach Groq. It also does not store your key.

## What it does

- **Review** — AI score ring with before/after, a visible rule-by-rule breakdown, detected skills, and up to 5 ranked advice cards. Every card quotes your exact text, explains the problem, suggests a fix, and offers Apply/Dismiss.
- **Build** — a prefilled resume template with live preview. **Generate & analyze** sends it straight to the reviewer.
- **Honest by design** — it only uses skills found in your resume, and any invented number in a suggestion becomes `[add your number]`.
- **Exports** — copy text, download `.txt`, download `.rtf` for Word, copy formatted for Google Docs, or print to PDF.

## Tech

Single `index.html` with inline CSS and JavaScript. No packages, no build step, no external fonts. One API call to Groq (`llama-3.1-8b-instant` by default). There is no offline fallback — the app is deliberately AI-only.

## Files

| File | Purpose |
|---|---|
| `index.html` | The entire application |
| `ai-test.html` | Browser-only Groq connection test |
| `specs.md` | Product specification |
| `README.md` | This guide |
| `.gitignore` | Ignores local secrets and build output |
