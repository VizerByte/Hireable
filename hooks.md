# Kiro hooks for Hireable

Five hooks that keep a fast vibe-coded build safe. Create them in Kiro under `.kiro/hooks/`, or paste the prompts below into Kiro and ask it to create the hooks.

**Command mode:** Kiro may run local read-only checks, but must **never install a package** or run a shell command that changes the machine without showing it to you first.

---

## 1. File save on `index.html` — syntax and safety check

**When:** a source file is saved.
**Then (agent prompt):**

> Read the saved file. Check for JavaScript syntax errors, unescaped user text being inserted into HTML, and any network/fetch call. Do not edit the file. Reply with at most 5 lines: what you checked and any problem found. If nothing is wrong, say "clean".

## 2. After each task — verify the demo still works

**When:** a spec task completes.
**Then (agent prompt):**

> Verify the app still opens as a single offline HTML file. Confirm the score engine still sums to 100 before penalties, Apply still rewrites exact text, and Undo restores it. State exactly what you checked. Do not claim success without checking.

## 3. Before any install — block dependencies

**When:** any install command or new import is proposed (`npm`, `pip`, `yarn`, CDN `<script>`).
**Then (agent prompt):**

> Stop. This project must stay a single HTML file with zero dependencies. Ask me before adding any package or external script. Explain in one line why it is needed, or suggest a plain-JS alternative.

## 4. File create for UI — design check

**When:** a new UI file or component is created.
**Then (agent prompt):**

> Check the new UI against `.kiro/steering/design.md`: dark shell, light paper-like resume panel, no emoji, responsive, accessible contrast. List any mismatch in under 5 lines.

## 5. Agent stop — progress log

**When:** an agent turn ends after code changes.
**Then (agent prompt):**

> Update `PROGRESS.md` in under 15 lines with: what works, what is in progress, what is broken, and the next single action. Do not add speculation.

---

## Quick reference

| Hook | Prevents |
|---|---|
| Save check | XSS, syntax errors, accidental network calls |
| Post-task verify | Silent breakage of the demo flow |
| Install guard | Scope creep and dependency risk |
| Design check | A UI that looks like a class project |
| Progress log | Losing track of what actually works |
