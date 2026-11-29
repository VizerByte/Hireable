# Hireable — product spec (AI-first)

## 1. Promise

Build it → score it → fix it → export it. Paste or build a resume, see a Hireability %, read AI advice that quotes your own words, click **Apply**, and watch the number move.

## 2. Architecture decision (changed)

The app is **AI-first**, powered by Groq's free API. There is deliberately **no rule-engine fallback**. If the key is missing, the network fails, or Groq errors, the app shows a clear error and stops — it does not silently switch engines.

- Endpoint: `https://api.groq.com/openai/v1/chat/completions`
- Default model: `openai/gpt-oss-20b`. `llama-3.1-8b-instant` is Enterprise-only on Groq and returns 404 on normal keys. Reasoning models get `reasoning_effort: "low"` and a larger `max_tokens`, because hidden thinking uses the same budget. JSON is repaired and retried automatically.
- Key: entered in the UI, held in `sessionStorage` only, never written to a file or repo
- Timeout: 30 seconds
- One `index.html`, inline CSS/JS, no packages, no build step

## 3. Screens

### Review
- Hero: circular score ring (after), dim before score, arrow, `+N points` chip
- Left paper panel: resume textarea + `Analyze with AI`, `Weak example`, `Strong example`, `Load .txt`, `Clear`
- Right advisor: target role, detected skill chips, AI verdict, up to 5 advice cards, collapsible score breakdown
- Cards: `You wrote` (exact quote), `Why it hurts`, `Suggested fix`, `Apply`, `Dismiss`
- Bottom: `Copy text`, `Download .txt`, `Undo last fix`, `Start over`

### Build
- Separate screen toggled by a tab
- Prefilled plain-text template with bracketed blanks
- Live preview beside it
- `Generate & analyze` switches to Review and calls the AI immediately
- Preview exports: `Copy for Google Docs` (formatted HTML clipboard), `Print / Save as PDF`, `Download .rtf for Word`

## 4. AI contract

System prompt requires JSON only:

```json
{
  "score": 38,
  "verdict": "One short sentence",
  "breakdown": [
    {"label": "Contact details", "status": "miss", "points": 0, "max": 10, "detail": "short evidence"}
  ],
  "skills": ["React"],
  "advice": [
    {"quote": "Worked on a dashboard for the support team", "why": "one sentence", "fix": "Built a React dashboard [add your number]", "gain": 15}
  ]
}
```

Scoring guidance sent to the model: contact 10, role 10, sections 10, two experience entries 15, action verbs 15, numbers 15, skills match 15, education 5, links 5; penalties weak openers −5 (max −15), buzzwords −3 (max −12), bullets over 25 words −2 (max −10); clamp 0–100.

## 5. Guardrails enforced in code

1. Any number in a suggested fix that does **not** already appear in the resume is replaced with `[add your number]`.
2. Detected skill chips are filtered to strings actually present in the resume text.
3. Advice quotes must be exact substrings of the resume; otherwise the card's Apply button is disabled.
4. Markdown fences are stripped and the JSON object is extracted before parsing.
5. Malformed fields are dropped or clamped, never trusted blindly.
6. Input limits: 20,000 chars, minimum 15 words, friendly messages otherwise.

## 6. Apply / Undo

- Apply replaces the exact quote **once**, stores `{text, analysis}` on the undo stack, then re-calls AI with the new text while preserving the original baseline score.
- Undo restores the snapshot and its score **without** another API call.
- Dismiss is local only — no API call.
- Start over restores the baseline text and score.

## 7. Examples

- Weak example: `worked on a dashboard`, `responsible for`, `hard-working`, no links, no numbers.
- Strong example: fictional Pakistan-based developer persona with numbers, links, action verbs, 12 skills.
- Scores are produced by the AI at runtime, not hardcoded.

## 8. Verification

1. Open `ai-test.html`, enter key, confirm **SUCCESS**.
2. Open `index.html`, connect, load weak example, Analyze.
3. Confirm cards quote real text, Apply changes the text and score, Undo restores both.
4. Build tab → Generate & analyze → score appears without manual copy.
5. Print preview and .rtf download produce usable files.
