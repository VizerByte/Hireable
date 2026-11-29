---
inclusion: always
---

# Vibe-coding rules

- **Make small changes.** Before touching more than 3 files, show a short plan and wait. Small diffs are easy to review and easy to undo.
- **Never add a dependency without asking.** This project must stay a single HTML file with zero packages.
- **Never delete or rename files, or change a public behaviour, without asking.**
- **The app must still run after every change.** A demo can happen at any moment.
- **Add or update a check for any logic you write.** Here that means verifying the example scores, Apply and Undo.
- **Never say "done" or "this should work" without verifying.** Say exactly what you checked.
- **Never invent data, skills, numbers, library functions or API responses.**
- **If the same problem fails twice, stop.** Summarise what you tried, give two options and wait.
- **When something is ambiguous, ask one short question** instead of guessing.
- **No extra features.** Build only what is in `specs.md`.

## Command mode

- Do not run terminal commands yourself. Write the exact command in a code block, say in one line what it does and what output to expect, and wait for the user to run it and paste the output.
