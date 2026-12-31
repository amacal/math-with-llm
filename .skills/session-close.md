Write the notes file, the `.history/` entry, and the `.index/` session directory for the session that just ended. Follow every CLAUDE.md rule exactly. No scripts — every write here is a direct `Write`/`Edit`; every lookup is `Read`/`Grep`/`Glob` against `.index/`/`.history/`, per `.index/schema.yml` and `.history/schema.yml`.

## Steps

1. **Identify the file.** Find the `src/bin/*.rs` file created/primarily worked on this session. Book-reading session (no `.rs`) → identify the source instead.

2. **Write the notes file** at `src/bin/{filename}.md` (same base name) — **coding sessions only**. Book-reading session (identified a source, not an `.rs` file, in step 1) → skip this step entirely; book-study sessions get no `src/bin/*.md` file, per `.history/schema.yml`'s `file: — for book sessions` (the book itself is the reference; `.history`'s `completed`/`explored` fields and `.index`'s `summary.txt` carry the session record instead). Otherwise, follow CLAUDE.md's "Notes writing style" exactly:
   - Section order: `# Title`, `## Overview`, zero+ bespoke theory/derivation sections, `## Correctness`, `## Complexity`, `## Edge cases` (if applicable), `## Worked example`.
   - No `## Depends on`/`## Unlocks` — relationship structure lives solely in `.index/`.
   - Full prose paragraphs only, everywhere, including the worked example — no bullets.
   - All math on its own `$$...$$` line, never inline. Spell divisibility/similar relations in prose.
   - Every formula: a sentence before (why) and after (what it means).
   - Closely related equations may share one `$$` block via `\qquad`.
   - Patient-student-to-peer voice — slow, explicit, nothing obvious.
   - No one-sentence paragraphs — attach orphans to a neighbor.
   - Concept defined in an earlier session's notes → cite that file by name, state only the reused fact, don't re-derive.
   - Target 700–1500 words. Shorter (thin wrapper) or longer (multi-concept synthesis) → say so explicitly in Overview or Complexity.
   - Worked example: non-trivial (exercises the interesting case), verifiable mentally in under a minute, traced fully in prose.

3. **Write the `.history/` entry.** Determine `date` from the `.rs` file's introducing git commit (or today if just created). Derive `<slug>` from the exact Concept Title via `.index/schema.yml`'s `slug_algorithm`. `Write` a single new file at `.history/<YYYY-MM>/<date>-<slug>.yml` (create the month directory if it doesn't exist yet — nothing else to set up, no header/chaining fields) with exactly the shape in `.history/schema.yml`'s `file_format`:

   ```yaml
   date: "YYYY-MM-DD"
   title: "Exact Concept Title"
   session:
     file: src/bin/{filename}.rs   # or — for book sessions
     source: —                     # or "Book Title, Chapter N, Section N.N" for book sessions
     status: completed
     attempted: [...]
     explored: [...]
     tried: [...]
     corrections: [...]
     bugs_found: [...]             # always — for book sessions
     completed: [...]
     not_completed: [...]
     open_questions: [...]
     notes: [...]
   ```

   Fill every field per CLAUDE.md's field semantics, `—` for empty (never omit a field, never an empty list, never mix `—` into a populated list; each list field is either the literal `—` or a non-empty list). Observable session events only — no algorithm descriptions/proofs/theorems/complexity derivations (→ notes file, cited by fact if reused), no `Depends on`/`Unlocks` field, no personal info/personality/psychological interpretation/subjective judgment. When this session's topic came from selection, record in `notes` the candidate list the select agent offered (titles only) alongside which one was chosen, so topic breadth stays auditable later. Record the end-of-session three-part argument explicitly: one `completed` item stating that the invariant/structural argument, the correctness argument, and the complexity justification were each given by the user (name any part that needed a correction in `corrections`), or — if any part was skipped — a `not_completed` item saying which part. An entry with neither is incomplete. This `Write` is the entire operation — never touch any other file under `.history/`, with one exception: if you notice an older entry that fails to parse as YAML or has another pure formatting break, fix the formatting only (no content change — the immutability rule's explicit "fix formatting" exception) and list that file and the fix in your report.

   **Name results, never restate their formula.** A recurring mistake: writing "Derived Proposition (3.10) (ac≡bc(mod n), g=gcd(c,n) implies a≡b(mod n/g))" instead of just "Derived Proposition (3.10)." The parenthetical formula is exposition that belongs in the notes file (coding sessions) or is simply the book's own content (book-study sessions) — never restate it here, no matter how short it seems. This applies to a session's *own* newly-derived result just as much as to a cited external one: if the fact already lives in a `$$...$$` block in the companion notes file, or is stated in the book itself, the `.history` entry may name it ("Derived the recurrence for continued-fraction convergents") but must not reproduce the equation. The one exception is a genuinely concrete numeric fact used as a correction/test case (e.g. "5×5=25≡3, not 9, mod 11" while fixing a specific arithmetic slip) — that's investigation evidence, not exposition, and stays.

4. **Check word count** (`wc -w`) on the notes file — coding sessions only (skipped along with step 2 for book-study). Outside 700–1500 without a stated justification in the file → revise.

5. **Write the `.index/sessions/<slug>/` directory (10 fixed files, plus `cross_repo_links.yml` if this session cited/bridged a sibling repo's concept) — never a full-tree read, no script.** Treat every already-completed session's existing files as ground truth; do not re-read every old `src/bin/*.md`/`*.rs` file to re-derive them from scratch. Classify honestly against CLAUDE.md's "Fast index (`.index/`)" tests, using targeted lookups only:
   - `grep -l 'title: "<candidate title>"' .index/sessions/*/meta.yml` to confirm a candidate prerequisite/related session actually exists and get its directory.
   - `Read` that session's own `.yml`/`.txt` files (not the whole tree) for the specific reused fact.

   Then `Write` all 10 fixed files in `.index/sessions/<slug>/`: `meta.yml` (`title`/`kind`/`status`/`file`/`source`/`date` — `status` is `demonstrated` for a freshly-closed session), `summary.txt` (plain text, one sentence), and `prerequisites.yml`/`uses_concepts.yml`/`derived_from.yml`/`related_to.yml`/`unlocks.yml`/`future_targets.yml`/`concepts.yml`/`capabilities.yml` (each a YAML list of exact titles/tags, or the literal scalar `—`, per `.index/schema.yml`'s `empty_field_convention`). No `reuses_code` file — it's never written, by design. `Write` `cross_repo_links.yml` separately, per step 7b, only if this session cited or bridged a sibling repo's concept — it's optional, not one of the 10 fixed files.

6. **Future targets.** For each title in this session's own `future_targets.yml` that isn't already a `.index/future-targets/<slug>.yml` file, `Write` one (`title`/`status: not-completed`/`mentioned_by`/`evidence`, per `.index/schema.yml`). If this session's own title matches an *existing* `.index/future-targets/<slug>.yml`, `rm` that file now — a title cannot be both a pending target and a completed session.

7. **Branches.** If this session extends an existing branch, `Edit` `.index/branches/<slug>.yml`: append the title to `sessions`, and replace `frontier` with whatever the new frontier genuinely is (usually just this session, but say so explicitly if a sibling session in the same branch is still also frontier). If this session opens a brand-new branch, `Write` a new `.index/branches/<slug>.yml` (`title`/`sessions`/`frontier`/`explicit_future_targets`).

7a. **Retention check: credit or schedule.** There is no dedicated retention-check session kind — every close is an ordinary one, and this step is just two routine checks within it:
   - **Credit (or fail) organic evidence.** For each exact title in this session's own `uses_concepts.yml` or `prerequisites.yml` (a prerequisite counts only if this session actually applied it, not merely listed it), derive its slug and check whether `.index/cold-runs/<slug>.yml` exists with `status: pending` or `status: failed` (which can be re-judged). **Judge on balance, never on the presence of a slip.** Collect every use of the concept in the session, successes first, and ask how it was applied overall. Correct uses the user brought in themselves weigh most; correct uses after a prompt still count, but less; a slip the user repaired once it was pointed at weighs little. Three outcomes: `passed` when correct, self-initiated uses clearly outweigh the slips; `failed` when misuse outweighs correct use, or the core idea had to be re-taught; unchanged when the evidence is mixed or too thin to tell. If it passes, `Edit` that cold-run now: `status: passed`, `result`: name this session, the correct uses and any slips weighed against them. Promote that concept's own `meta.yml` `status` to `retained` too. If the balance is negative, `Edit` the cold-run to `status: failed` with `result` stating what went wrong. If the balance is negative for a concept with *no* cold-run file at all, `Write` one now with `status: failed`, `due_date` set to this session's date, and `result` stating what went wrong — an unscheduled failure is still a failure and must reach session selection. Slips on an otherwise well-applied concept go in `corrections` only. State this explicitly in your report either way, listing the correct uses as well as the slips — a concept only mentioned in passing doesn't count as a test at all, and is left pending. Before calling any use "unaided" (in a `result` field or your report), check the tutor message immediately preceding it: if that message restated the concept, named the method, or set up the key step, the use is not unaided — say "applied correctly after tutor restatement/setup" instead. Never take "unaided" from the calling conversation's brief on trust; verify it against the actual dialogue.
   - **Schedule a new one.** Decide whether *this* newly-completed session's own concept is foundational enough to warrant scheduling a retention check of its own (a judgment call — a thin wrapper or minor variant usually doesn't need one; a concept later sessions are likely to lean on as a real prerequisite usually does; per CLAUDE.md's "Retention checks", a book-study session typically doesn't need one scheduled either, though a genuinely foundational theoretical result proven only in dialogue still can). If yes, `Write` a new `.index/cold-runs/<slug>.yml` (`concept`: this session's exact title, `due_date`: roughly 1-2 weeks out, `status: pending`, `result: —`). State the decision and the reason either way in your report — never skip stating it just because the answer was "no."

7b. **Cross-repo links.** If this session's plan (from `.skills/session-plan.md`'s step 7) decided to cite or bridge a sibling repo's concept, `Write` `.index/sessions/<slug>/cross_repo_links.yml` now (`repo`/`title`/`relationship`/`evidence_status_there`, per `.index/schema.yml`). Omit the file entirely if this session made no such citation — it's optional, not a `—`-filled placeholder.

8. **Everything else is curated, not mechanical — touch only what genuinely changed.** `.index/selection-context/active-branches.yml`, `candidate-signals.yml`, and `reusable-recent-capabilities.yml` are hand-curated judgment (verified against real repo history: these do **not** follow a formula — don't try to make one). `.index/open-gaps/<category>/<slug>.yml` and `.index/edges/<slug>.yml` are curated prose, written rarely. Edit only the specific file this session's evidence actually changes. Never touch `.index/schema.yml` itself as part of a normal close (a session doesn't change the schema). Nothing needs to be written for `recent_sessions` or `explicit_unfinished_targets` — those are computed on demand, never stored (see `.index/schema.yml`'s `computed_not_stored`).

9. **Retrospective revision of an *older* session's fields is still allowed** (that's `.index/`'s whole point of difference from `.history/`), but is a deliberate, targeted `Edit` to that one file — only when this new session's evidence specifically implicates that older classification (state the reason in your report). Never a routine side effect, never a from-scratch re-derivation of an older session just to double-check it, never mirrored into that older session's `.history/` entry.

10. **Validate before finishing — no script, run these directly with Grep/Glob** (the exact checks are in `.index/schema.yml`'s `validation` section):
    - `ls .index/sessions/<slug>/ | wc -l` is exactly 10, or 11 if this session wrote `cross_repo_links.yml` per step 7b.
    - Every title in every `prerequisites.yml`/`uses_concepts.yml`/`derived_from.yml`/`related_to.yml` you just wrote resolves: `grep -l 'title: "<ref>"' .index/sessions/*/meta.yml` finds exactly one file.
    - Every title in `unlocks.yml`/`future_targets.yml` resolves to either a session or a `.index/future-targets/*.yml` title.
    - No title exists as both a `.index/sessions/*/meta.yml` title and a `.index/future-targets/*.yml` title.
    - Every tag in `concepts.yml`/`capabilities.yml` matches `^[a-z0-9]+(-[a-z0-9]+)*$`.

11. **Report back** every file you wrote/edited/removed, verbatim, with full paths (the new `.history/` entry path, the `.index/sessions/<slug>/` directory and its files including `meta.yml`'s `status`, any future-target/branch files touched, the retention-check decision from step 7a — credited passed, credited failed, or scheduled/declined and why — any `cross_repo_links.yml` written, any retrospective edit and its stated reason) — the calling conversation passes this into the verify agent's prompt so it can check the actual files directly instead of re-deriving "what changed" by globbing the whole tree.
