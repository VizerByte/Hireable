# Design — Hireable (AI-first)

## Shape

One `index.html`, inline CSS/JS. Two screens toggled by tabs: `#reviewScreen` and `#buildScreen`.

## Data flow

```
resume text + target role + session key
  -> callGroq() -> raw JSON
  -> sanitizeAnalysis() -> {score, verdict, breakdown, skills, advice}
  -> state.baseline (first analysis) / state.current (latest)
  -> render() -> ring, chips, verdict, cards, breakdown
  -> Apply -> exact replace -> undo.push({text, analysis}) -> callGroq() again
  -> Undo -> restore snapshot (no API call)
```

## Key decisions

- **AI is the only scoring engine.** No rule fallback.
- **Undo stores the analysis snapshot**, so restoring is instant and free.
- **Numbers are sanitised**: any digit sequence in a suggestion absent from the resume is replaced with `[add your number]`.
- **Skills are whitelisted** against text actually present in the resume.
- **`sessionStorage` for the key**, `localStorage` for resume/role/template.

## Failure handling

Empty/short input, missing key, HTTP error, timeout, malformed JSON all produce a visible message in the advisor notice. No silent fallback, no crash.
