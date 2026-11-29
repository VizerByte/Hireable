# Steering summary (plain language)

## Product

- Two tabs: **Review** and **Build**. Review scores and advises; Build turns a filled template into a resume and immediately analyzes it.
- AI-first via Groq. The AI produces the score, breakdown, detected skills, verdict and advice cards.
- **No offline fallback** — user explicitly chose AI-only. On failure show a clear error.
- Demo: weak example first, then the built resume.

## Tech

- One `index.html`, inline CSS/JS. No npm, framework, build step, CDN or external fonts.
- One external call allowed: Groq chat completions from the browser.
- Key entered in UI, `sessionStorage` only, never in a file or repo. 30s timeout.
- Validate AI JSON: drop bad fields, clamp numbers, require exact quotes, replace invented numbers with `[add your number]`.

## Workflow

- One feature per request. Show the diff; read it before accepting.
- Never say "done" without saying exactly what was checked.
- If the same fix fails twice, stop and offer two options.
- Commit after every win. Freeze features 30 minutes before the deadline.

## Design

- Dark shell, light paper-like resume panel, circular score ring, ranked advisor cards.
- No emoji, lorem ipsum or fake logos. Responsive stacking.

## Hard rule

Never invent a skill or a number. Always `[add your number]`. Every point traceable to a visible breakdown row.
