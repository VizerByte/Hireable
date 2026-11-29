# Cheatsheet — short prompts for the moments that happen

## Stuck

> Read `#file index.html` and tell me in 5 bullets where the score is computed and where the advisor cards are built. Do not edit anything. Then suggest the smallest next change.

## Something broke

> Here is the exact error: [paste]. It happens when I [action]. Read `#file index.html`, find the cause, and fix only that. Tell me exactly what you changed and how to verify it.

## Score is wrong

> The weak example scores [X] but should be ~38. Check only the scoring rules in `#file index.html`. Show the points breakdown for that example, then adjust the weights. Do not change anything else.

## Apply button doesn't work

> Clicking Apply should replace the exact quoted text, recalculate the score and push the old text to the undo stack. It currently [describe]. Fix only that function. Verify with the weak example.

## Going in circles

> Stop. Summarise what you tried in 5 lines, give me two different options, and wait. Do not run another tool.

## Credit saving

> Before making any change, tell me in 3 lines what you will edit and why. Wait for my go-ahead. Keep edits in one file and avoid regenerating the whole app.

## Pivot

> Update `idea.md`, `specs.md` and the steering files to reflect this change: [describe]. Do not touch application code yet.

## Reviewer pass

> Use the `reviewer` agent to check the recent changes for bugs, XSS, invented numbers, and anything that could break the demo. Reply with a short checklist.

## Demo time

> Run a final check: open the app logic, confirm the weak example scores 35-45%, Apply changes the score, Undo restores it, and there are no network calls. List what you verified. Then stop — no new features.

## Fresh chat

> Read `#codebase`, `idea.md`, `specs.md`, and `.kiro/steering/`. Summarise what is built and what is broken in under 10 bullets, then wait for my instruction. Do not rewrite anything.
