---
inclusion: always
---

# Product

**What this is:** Hireable — an AI-first resume reviewer and advisor in one HTML file, with a template builder.

**Flow:** Build a resume from a template → AI scores it → advisor quotes weak lines and suggests fixes → Apply rewrites the text → score changes → export.

**AI decision:** Groq is the main engine. User explicitly rejected a rule-engine fallback. On key/network/API failure, show a clear error and stop.

**Must-haves:** Review and Build tabs; score ring with before/after; AI breakdown rows; up to 5 advice cards with exact quotes; Apply, Dismiss, Undo; template builder with live preview; exports (.txt, RTF, Docs clipboard, print-to-PDF).

**Hard rule:** never invent a skill or a number; placeholders must remain `[add your number]`.

**Out of scope:** quiz, wizard, login, backend, packages, PDF parsing, live model keys baked into source.
