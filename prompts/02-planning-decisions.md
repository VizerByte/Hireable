# Prompt 2 — Planning decisions

This records the questions we asked and the answers we gave. Use the prompt at the bottom if you want to re-plan from scratch inside Kiro.

## Round 1

| Question | Our answer |
|---|---|
| Where should the uniqueness come from? | Reviewer **and** advisor — help you edit effectively according to your skills and qualifications |
| Who is it for? | Anyone job hunting |
| What should they feel? | Relief — "I can fix this" |
| How should the 60-second demo work? | Example first, then their own |
| If only one thing goes right? | Explainable scoring |

## Round 2

| Question | Our answer |
|---|---|
| How does the advisor deliver advice? | Tells you where to improve, and scores before/after Hireability % |
| What makes it personal? | Detected skills + target role |
| Where does the advisor live? | Panel beside the resume |
| What must never happen? | Inventing skills or numbers |

## Consequences baked into the spec

- The "after" score must be **real**, so each advice card gets an **Apply** button that edits the textarea.
- Only suggest skills already found in the resume.
- Always `[add your number]` — never a fabricated result.
- Before/after percentage is the hero visual.

## Reusable planning prompt

```text
Before writing any code, interview me one question at a time. For each
question offer 2-4 suggested answers plus "something else". Wait for my answer.
Ask about: (1) who this is for, (2) what they should feel at the end,
(3) what the 60-second demo shows, (4) what makes the advice feel personal,
(5) what must never happen. Then read idea.md and specs.md, show my answers as
a table, and ask me to confirm. Do not create files until I confirm.
```
