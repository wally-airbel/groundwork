End of session. This is the one that makes the whole setup work, so do it properly.

**Step 1 comes first. Not last, first.**

If a session runs out of steam, whatever is scheduled last is what gets dropped. The
knowledge write is the thing worth keeping, so it goes at the front.

---

1. **Write a session record to `knowledge/sessions/`.**

   Filename: `YYYY-MM-DD-short-topic.md`

   Include:
   - What we set out to do
   - What actually happened
   - Anything decided, and why. The why matters more than the what.
   - Numbers, names, file paths, anything specific enough to search for later
   - What is still open

   Link related notes with `[[double square brackets]]`. Link generously, including to
   notes that do not exist yet. A link to a missing note marks something worth writing.

2. **If we worked anything out that will be needed again, write it to `knowledge/`.**
   - A procedure goes in `knowledge/sops/`
   - A decision and its reasoning goes in `knowledge/decisions/`
   - A fact about an outside system goes in `knowledge/reference/`
   - Research goes in `knowledge/research/`, **in full, never summarised**

3. **Add an entry to `.claude/reports/_registry.md`.** Newest at the top. One dated
   heading and a few lines. If it is not in the registry it did not happen.

4. **Add anything I corrected you on to `tasks/lessons.md`.** One line per correction,
   written as a rule. Only things I actually corrected, nothing speculative.

5. **Commit.** A sensible message describing what changed.

6. Tell me in two or three lines what you wrote down and anything still open.
