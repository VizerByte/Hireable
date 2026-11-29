# Requirements — Hireable (AI-first)

### R1 — Single file
One `index.html`, inline CSS/JS, no packages or build step. One allowed network call: Groq chat completions.

### R2 — Key handling
Key entered at runtime, stored in `sessionStorage` only, clearable, never in source or repo.

### R3 — AI engine
Analyze sends resume + target role to Groq and uses the returned score, verdict, breakdown, skills and advice. No fallback engine.

### R4 — Validation
Strip fences, parse JSON, clamp score 0-100, drop invalid fields, filter skills to strings in the resume, require exact quote substrings, replace invented numbers with `[add your number]`.

### R5 — Review screen
Score ring with before/after and delta; resume textarea; Analyze, examples, .txt upload, Clear; advisor with role, skills, verdict, up to 5 cards, breakdown.

### R6 — Cards
Exact quote, one-line reason, suggested fix, Apply, Dismiss. Sorted by gain. Apply replaces once and re-calls AI preserving baseline. Undo restores a snapshot without an API call.

### R7 — Build screen
Prefilled template, live preview, Generate & analyze switches to Review and calls AI.

### R8 — Exports
Copy text, .txt download, formatted Docs clipboard, print-to-PDF, .rtf download.

### R9 — Safety
Escape user text, no invented numbers or skills, friendly input errors, 30s timeout, clear AI errors.

### R10 — Design
Dark shell, paper panel, score ring, ranked cards, responsive, no emoji/fake logos.
