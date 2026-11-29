---
inclusion: always
---

# Structure

```
Kirothon_project/
├── index.html              # entire app
├── ai-test.html            # private Groq CORS test
├── README.md / idea.md / specs.md / hooks.md / steering.md / PROGRESS.md
├── prompts/                # paste-ready prompts
└── .kiro/
    ├── steering/           # rules Kiro loads
    ├── agents/reviewer.md
    ├── hooks/
    └── specs/hireable/     # requirements, design, tasks
```

**Inside `index.html`:** constants/examples → helpers → AI call and validation → state → render → flow → exports → events → boot.

**No new source files.** Source stays in `index.html`. Do not create `src/`, `package.json` or build config without asking.
