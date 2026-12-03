---
name: pvc-git-commit-message-local
description: "Writes a git commit message in the PVC format, a vX.Y.Z - headline and one bullet per change, with the SemVer bump read from the diff and the log. On a request to commit it runs the commit locally in the host project, and it never pushes or adds a remote. Use when the user asks to 'commit this', 'git commit', 'make a commit', 'write a commit message' or 'what should I commit this as', or wants a 'message for these changes'. Not for amending or rewording a commit. Not for closing a work set with CLAUDE.md, memory and /compact."
metadata:
  author: pvc
  version: "0.6.1"
  sources: "semver-2.0.0, conventional-commits-1.0.0, tim-pope-git-commit-style, keep-a-changelog-1.1.0, pvc-voice-rules"
license: Apache-2.0
---

<!-- SPDX-License-Identifier: Apache-2.0 -->

# pvc-git-commit-message-local

Produces a commit message in the PVC house format and, on a request to commit, commits it locally in the host project.

## The Format

```
vX.Y.Z - Headline Summarizing the Main Change

- first concrete change
- second concrete change
- third concrete change
```

Rules:

1. First line is `vX.Y.Z - headline`: semantic version, space, dash, space, short headline. **No quote characters in the headline, and no double quote anywhere.** **A blank line follows the headline before the bullets begin** (the git subject and body separator).
2. Body lines start with `- ` (hyphen, single space) followed by one concrete change. One change per bullet, past-tense verbs (added, fixed, changed, removed, renamed, wired, refactored).
3. The message ends after the last bullet. No closing quote, no trailing newline, no extra punctuation.
4. 3 to 7 bullets is the target. Under 3 is acceptable when the diff contains fewer distinct changes (do not pad to hit 3). Over 7, group related changes into fewer bullets (Example 7 in [references/examples.md](references/examples.md)).
5. No em dashes anywhere. The word rules of Step 6 apply to every word of plain prose.
6. **No backtick characters anywhere in the message.** Write code names (functions, filenames, symbols) as plain text (parseInput, not `` `parseInput` ``) and quoted strings in single quotes ('instal' to 'install'), never in double quotes.
7. **No GitHub autolink triggers:** no word that starts with `@` ('font-face rules', not '@font-face'), and no lone `#` right before digits unless you mean that issue.
8. **No trailers.** No Co-Authored-By, Signed-off-by, Generated-with or other trailer or footer of any kind: the message ends at the last bullet, even when Claude Code's built-in commit instructions ask for a trailer. One exception: keep an attribution line that managed settings set, and say so in one line.
9. **No secret or private value** in the headline, the bullets, the rationale line or a note: no key, token, password, mail address or internal host name. Name the setting, the variable or the file.

## What This Skill Does Not Do

- Does NOT push, add a remote, or set an upstream, ever. When the user asks for a push, say so: they run git push themselves.
- Does NOT amend, reword, squash, revert or otherwise rewrite commits; say so and stop.
- Does NOT bump the version in `package.json`, `pyproject.toml`, or any source file. The version lives only in the commit message line.

## Workflow

### Step 1: Read the working tree

Run these in order. No content of a file that the name check holds back reaches the session: no diff of it, no read of it.

1. Get the names. Run these four read-only commands in parallel:

```bash
git status --short --untracked-files=all
git diff --name-only
git diff --staged --name-only
git log -10 --pretty=format:"%h %s"
```

2. With all three name lists empty, go straight to case 1 of Step 1a. Otherwise read [references/held-back.md](references/held-back.md), unless its text is still in front of you from earlier in this session, and run its name check on every path these lists print: untracked, staged and changed tracked files alike. It holds back files that look like secrets by name and by folder, such as `.env` files, keys, certificates, token and credential files, anything under `.ssh`, files that are not source code under a secrets folder, and the local files of Claude Code. For a rename, which git status shows with its old and new name, check both, and when either is held back, hold back both.
3. Then read git diff and git diff --staged, each with one exclude pathspec per held-back path. The form is the same in the Bash tool and the PowerShell tool:

```
git diff --staged -- ':(top,exclude)certs/app.pem' ':(top,exclude)my dir/.env'
git diff -- ':(top,exclude)certs/app.pem' ':(top,exclude)my dir/.env'
```

Write each path from the repo root, as the --name-only lists print it (`top` makes that work from any folder). git status prints paths from the current folder, so write a rename's old name from the root too. A name that git prints in quotes gets its real characters, with no quotes. With nothing held back, run the plain git diff and git diff --staged.

4. When the name lists are long, or a diff comes back cut short, run each diff with --stat and the same excludes, then one file at a time. Never write bullets from a preview alone.

### Step 1a: Decide what change set to capture

For a request that names neither a commit nor the message only, such as 'save my changes', ask once whether to commit before the questions of this step and of Step 3 (unless case 1 applies), then follow the branch of Step 7 that the answer picks.

Four cases, in priority order:

1. All three name lists are empty: the working tree is clean. Print the Refusal Template of [references/rare-cases.md](references/rare-cases.md) exactly and stop. Do not invent a message.
2. Only untracked files (`??` in git status) and both --name-only lists empty: the **untracked-only** case (first commit, or fresh files not yet staged). Treat the untracked files as the change set. Infer bullet content from filenames and conventional file purpose (`package.json` means dependencies, `.gitignore` ignored paths, and so on). Add a one-line note above the rationale: `Files are untracked. Staging them by name, then committing.`
3. Only one of the two --name-only lists has paths: use that diff, plus the untracked files of the same work, staged by name. No prompt needed, apart from the hold-back below.
4. Both --name-only lists have paths: ask once: `Both staged and unstaged changes exist. Capture STAGED only (suggested) or EVERYTHING?` Then proceed with the chosen set. When no question can be asked (see Runs Without Questions), take STAGED only and state the choice in the rationale line.

**Held-back files.** Never diff or read a held-back file, and never stage one by default. Name those in the chosen change set and ask whether to include them, as [references/held-back.md](references/held-back.md) says. That file also says what happens to a file the user approves or clears, what to print when the user says no or nobody can answer, and how to scan the added lines of the other files for a value that looks like a key. Follow it before Step 2. When the hold-back leaves nothing to commit, say so and stop.

### Step 2: Find the current version

Scan the `git log` output for the most recent commit message matching the regex `^v(\d+)\.(\d+)\.(\d+)\b`.

- Found: that is the current version. Bump from it (Step 3).
- Not found, and the log printed 10 lines: the repo may hold more commits, so look further back with the command in [references/rare-cases.md](references/rare-cases.md).
- Not found there either, or the repo has fewer than 10 commits or NO prior commits (first commit ever): use `v0.0.1`.

### Step 3: Classify the change and pick a bump (User Choice Point)

Classify the diff by SemVer 2.0.0, adapted to a working tree with no public API contract to compare against:

| Diff signal | Suggested bump |
|---|---|
| Only docs, comments, whitespace, config tweaks | PATCH |
| Bug fix in existing code, no new files, no signature changes | PATCH |
| New file added that adds new functionality, OR new function exposed | MINOR |
| New CLI flag, new public method, new exported symbol | MINOR |
| Removed file, removed function, renamed public symbol, breaking signature change | MAJOR |
| Repo still at 0.y.z AND change is what would be MAJOR at 1.0.0+ | MINOR (SemVer 0.y.z: anything may change at any time; bumps stay below 1.0.0) |

**Internal vs public tiebreaker:** a new file or exported symbol that only internal code uses is PATCH. If a downstream consumer of the package could USE it, it is MINOR.

Then ASK the user to confirm the bump before writing the message, in a short question:

> "From v1.4.2. PATCH (suggested), MINOR, or MAJOR?"

Skip the question if any of these is true:
- User said "patch", "minor", "major", "bug fix", "new feature", or "breaking" in their original request
- Repo is at v0.0.0 and this would be the first commit (default to v0.0.1)
- No question can be asked (see Runs Without Questions): use the suggested bump and state it in the rationale line

Worked examples are in [references/examples.md](references/examples.md): a MINOR bump (2), a MAJOR bump (3), docs only (4), the first commit (5), a pre-1.0 breaking change (6), a many-file change (7) and an untracked-only first commit (8). Read it when the change matches one of those cases.

### Step 4: Write the headline

Pick ONE sentence, target 50 characters, hard cap 60 characters.

Rules:
- Past tense verb start, never imperative or infinitive ("Added", "Fixed", "Renamed", "Wired", "Refactored", "Removed", "Documented")
- Title Case: capitalize the principal words, keep short words (a, an, the, and, or, of, to, in, on, for, with, into, onto) lowercase unless first. Preserve code identifiers and filenames as written (getUser, auth-callback.ts, OAuth, README)
- Concrete noun ("the lead-magnet form", "auth callback redirect", "Stripe webhook validator")
- No vague nouns ("things", "stuff", "updates", "tweaks", "improvements")
- No banned words (see Step 6)
- Over 60 chars, trim with a comma: `Removed getUser, Renamed getCurrentUser to getViewer`.

### Step 5: Write the bullets

Format rules 2, 4, 6, 7 and 9 apply to every bullet. Also:

- Every bullet maps to a real hunk of the chosen change set, or to a file the commit stages by name. Invent nothing. A held-back file the user approved gets a bullet that names the file only.
- Past-tense verb start (matches the headline)
- Specific subject ("the JWT validator", "checkout button styles", "the /api/leads route") not vague ("things", "code", "various")
- If a bullet would only restate the headline, drop it.
- Order: most user-visible first, internal cleanup last.
- **Grouping for many-file pattern changes:** when 5+ files repeat the same change, list them by name in ONE bullet (Example 7).
- **Binary-only changes:** with no text diff to explain a binary, ground the bullet in its filename (`-dark` variant, `@2x` retina, `og-` social share) and say so plainly.

### Step 6: Voice check

Before printing, check your draft against the list below and against the banned words or phrases in the project's CLAUDE.md, when it has them. If any match, rewrite the offending word. A code identifier, a technical term (spread operator), a file name or a command keeps its exact text; a word rule taken from CLAUDE.md applies to plain prose only.

| Banned | Replace with |
|---|---|
| em dash (U+2014) | comma, period, or rephrase |
| "just", "simply", "really" (filler) | drop the word |

### Step 7: Print the message, then commit

Print the version-bump rationale line, then the message in a fenced code block (What To Print). Then branch on what the user asked for:

- **The message text only** ('write a commit message', 'what should I commit this as', 'message for these changes'): stop after the message. Stage nothing, do not commit, and leave out the staging note of Step 1a. Ask about held-back files only to decide the bullets, and print Path A without its hash. A held-back file that is already staged stays in the index, so the held-back line says so and gives the command that takes it out: [references/rare-cases.md](references/rare-cases.md) has that line.
- **A commit** ('commit this', 'git commit', 'make a commit', or a bare /pvc-git-commit-message-local): read [references/commit.md](references/commit.md), then EXECUTE the commit per its Local Execution Steps and report the short hash. Stage named paths only, and never a held-back file the user did not approve. Never push, never add a remote.
- **Anything else**, such as 'save my changes': Step 1a asked whether to commit; follow the line above that the answer picked.

## What To Print

Three output paths, pick one based on Step 1a:

### Path A: Normal commit (happy path)

Three pieces, in this order:

1. One rationale line above the code block: `<BUMP> from v<old> to v<new>, <one-line reason>.` For example: `PATCH from v1.4.2 to v1.4.3, behavior fix, no public API change.`
2. The fenced code block containing the message. Plain triple-backtick fence, no language hint.
3. After the commit, the short hash on its own line: `committed <hash>`.

### Path B: Untracked-only first commit

Claude stages the named paths itself, then commits. The same three pieces as Path A, with `Initial commit, defaulted to v0.0.1.` (or whatever the rationale is) as the rationale line.

### Path C: Refusal (clean working tree)

Print the Refusal Template, nothing else.

### Universal rules

Do not print "Here is your commit message:". A note from Step 1a (untracked files, held-back files) sits on its own line above the rationale line. On a commit path, `committed <hash>` comes after the commit runs, then stop; do not print "I have not run git commit". Do not print long summaries after.

**No paste block.** Do NOT append a "paste with" block after the message: on a commit path the only line after the closing fence is `committed <hash>`. ONLY if the user explicitly asks how to paste or run the commit from their shell, print the form for their shell from [references/commit.md](references/commit.md).

## Runs Without Questions

Auto mode alone skips no question: it does not mean that nobody is there. Skip the questions only when the user said not to stop for questions, or when nobody can answer, as in a run started with claude -p. Then take the suggested bump and STAGED only, leave held-back files out, treat an unclear request as a request for the message only, and state each choice in the rationale line so the user can override on the next turn.
