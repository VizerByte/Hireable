# Prompt 1 — Build Hireable (AI-first version)

**Current `index.html` was built from this architecture.** Use this prompt only if you need to regenerate from scratch.

```text
Build a single-file browser app called "Hireable". Create ONLY index.html with
inline CSS and inline JS. No npm, frameworks, build step, CDN, external fonts,
or packages. It may make exactly one network call: Groq chat completions.

PRODUCT
Two tabs: Review and Build.
- Review: AI scores a resume, shows a Hireability ring, explains the score,
  quotes weak lines and suggests fixes the user can Apply.
- Build: a prefilled plain-text resume template with a live preview;
  "Generate & analyze" copies it into Review and calls the AI immediately.

GROQ
- Endpoint: https://api.groq.com/openai/v1/chat/completions
- Model default: openai/gpt-oss-20b, editable in the UI.
- Key entered in the UI, stored in sessionStorage only, clearable. NEVER write
  the key into the file, a repo, or any other destination.
- 30 second AbortController timeout. On any failure show a clear error.
- There is NO fallback engine. AI-only is an explicit decision.

AI CONTRACT
Ask for JSON only with: score (0-100), verdict (one sentence), breakdown rows
(label, status, points, max, detail), skills (array), advice (quote, why, fix,
gain). Strategy: 9 base rules summing to 100 (contact, role, sections, 2
experience entries, action verbs, numbers, skills match, education, links) plus
penalties for weak openers, buzzwords and bullets over 25 words. Clamp 0-100.

GUARDRAILS IN CODE
- Strip markdown fences, extract the JSON object, validate and clamp fields.
- Skill chips must be strings found in the resume text.
- Advice quotes must be exact substrings of the resume; disable Apply otherwise.
- Any number in a fix that is not already in the resume becomes [add your number].
- Escape all user text before inserting into HTML. Friendly input errors.

APPLY / UNDO
Apply replaces the exact quote once, pushes {text, analysis} to an undo stack,
then re-calls AI while keeping the original baseline. Undo restores the snapshot
without another API call. Dismiss is local only.

DESIGN
Dark shell, light paper panel, circular score ring, ranked advisor cards with
coloured left borders, generous spacing, responsive stacking, no emoji, no fake
logos. Print stylesheet that prints only the resume.

EXPORT
Copy text, download .txt, formatted clipboard for Google Docs, print / save as
PDF, download .rtf for Word.

FINAL RULE: build only what is listed. Finish the file and stop.
```

**After it runs:** open `ai-test.html` to confirm CORS, connect the key in `index.html`, then verify Analyze → Apply → Undo → Build.
