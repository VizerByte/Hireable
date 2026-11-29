---
inclusion: always
---

# Security rules

- **No baked secrets.** The Groq key is entered at runtime in the browser and lives in `sessionStorage` for that tab only. Never add it to source, docs, `.env`, git or chat.
- **No keys in examples.** `ai-test.html` must never contain a real key.
- **Escape all user text** before inserting it into HTML (`textContent` or the `esc()` helper).
- **Treat AI output as untrusted.** Validate schema, clamp numbers, drop unknown fields, require exact quotes, and sanitise invented numbers into `[add your number]`.
- **Only one network destination:** Groq. No CDNs, analytics, fonts or other APIs.
- **Apply uses exact-string replacement only** — never inject markup from a suggestion.
- **Never disable checks "just for testing"** without saying so.
