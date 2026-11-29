# Ideas we explored and dropped

Kept so nothing is lost. These are **not** the current build. The current build is `01-build-hireable.md`.

| Idea | Mini-prompt | Why dropped |
|---|---|---|
| **PhishLens** | Paste an email → highlight red flags, reveal real URLs behind link text, flag lookalike domains, score risk. Pure regex, offline. | Fun, but narrow to security-minded judges |
| **Typosquat Detector** | Paste `package.json` → flag dependency names within edit distance 1–2 of popular packages (`lodsah` → `lodash`). | Great dev-tools idea, narrower audience |
| **HIRED — interview game** | 5 questions, live recruiter face reacting as you type, STAR/number/filler scores, HIRED/MAYBE/REJECTED stamp. | More moving parts than 2 hours safely allows |
| **ResumeForge — quiz builder** | 5-step quiz → live one-page resume, ATS score, bullet strengthener. | Too big for the time budget |
| **SixSec — resume X-ray** | Paste resume → simulate the 6 seconds a recruiter reads, blur everything except name/titles/numbers/skills, score. | Chosen direction briefly, then merged into reviewer+advisor |
| **60-Second Pitch Arena** | One question, five tiny recruiter faces react live to your pitch. | Strong but a different product |
| **Doctor Visit Report Builder** | Symptom form → printable one-page report for the doctor. | Different niche |
| **Meeting Cost Calculator** | Attendees × salary × duration → printed receipt showing the meeting's cost. | Funny but shallow |
| **Text Tone Checker** | Paste a message → politeness meter, passive-aggressive flags, 3 rewrites. | Fun but not our chosen lane |
| **6-Second Resume** | Paste resume → recruiter's first-glance card + score. | Became the core of Hireable |

## Why Hireable won

- Smallest build that still has a **before/after payoff**.
- Reviewer + advisor is a genuine point of view, not just a feature.
- Zero API, zero install, nothing to fail on stage.
- Fits the 2-hour solo budget.
