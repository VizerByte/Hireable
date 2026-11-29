---
inclusion: always
---

# Tech

**Stack:** plain HTML, CSS and JavaScript in a single `index.html` with inline `<style>` and `<script>`. No packages, no build step.

**One allowed network call:** `POST https://api.groq.com/openai/v1/chat/completions` with an `Authorization: Bearer <key>` header. Default model `llama-3.1-8b-instant`. 30-second `AbortController` timeout. One automatic retry with a compact prompt for malformed JSON.

**Key handling:** entered in the UI, stored in `sessionStorage` only, cleared by a button. Never write it into any file, prompt, log or repo.

**AI response handling:** strip markdown fences, extract the JSON object, validate fields, clamp numbers, filter skill names to those present in the resume, require advice quotes to be exact substrings, and replace any number not present in the resume with `[add your number]`.

**localStorage:** resume text, target role and template text only.

**No fallback:** the user chose AI-only. Do not reintroduce a rule engine silently.

**Verify:** `node --check` on the extracted script, then browser test of Analyze, Apply, Undo and Build.
