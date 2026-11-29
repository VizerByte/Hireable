# Hireable — Kirothon project kit

**Build it → score it → fix it → export it.** Paste or build a resume, get an AI Hireability score, apply fixes that quote your own words, and export the result.

**Current build:** AI-first with Groq's free API. Browser CORS verified working. There is intentionally no offline fallback.

## Run it

1. Double-click `ai-test.html` once to confirm your key works (optional now that CORS passed).
2. Double-click `index.html`.
3. Open the **Groq connection** box, paste your key, click **Connect**.
4. Click **Weak example** → **Analyze with AI**.
5. Click **Apply** on a card → watch the score move → **Undo last fix** to restore.

The key is kept in `sessionStorage` for that tab only. It is never written to a file, the repo, or any server other than Groq. **Do not commit a real key.**

## Files

| File | What it is |
|---|---|
| `index.html` | The entire app |
| `ai-test.html` | Private browser-only Groq connectivity test |
| `idea.md` | Decision record |
| `specs.md` | Current AI-first spec |
| `hooks.md` | Kiro hooks |
| `steering.md` | Plain-language rules |
| `PROGRESS.md` | Live status |
| `prompts/01-build-hireable.md` | Build prompt (update to AI-first below) |
| `prompts/03-cheatsheet.md` | Rescue prompts |
| `.kiro/steering/` | Rules Kiro loads |

## Exports

- **Copy text** / **Download .txt** from Review
- **Copy for Google Docs** — formatted clipboard, paste into a blank Doc
- **Print / Save as PDF** — browser print dialog
- **Download .rtf for Word** — open in Word, save as `.docx` if needed

## Hard rules

- Only facts in the resume. Never invent a skill or a number — placeholders stay as `[add your number]`.
- Every point must be explained by a visible breakdown row.
- No packages, no build step, no external fonts.
- The key never touches source control.
