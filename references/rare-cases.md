<!-- SPDX-License-Identifier: Apache-2.0 -->

# Rare Cases

SKILL.md names the part you need. Follow that part only.

## A clean working tree: the Refusal Template (Step 1a case 1)

The text is what stands inside the fence. Print it as plain lines, without the fence.

Print exactly this and stop. Do not produce a message, do not bump a version:

```
Nothing to commit. Working tree is clean.

Next steps:
- Stage changes: `git add <files>` and re-run.
- Or make edits in the working tree and re-run.
- Or stash exists and you meant to pop it: `git stash pop` and re-run.
```

## No version in the last 10 commits (Step 2)

When the log printed 10 lines, run `git log -n 3 -E --grep='^v[0-9]+[.][0-9]+[.][0-9]+' --format=%s`, which works the same in Bash and PowerShell. The grep also matches a line inside a message body, so take the first printed subject that matches the regex of Step 2. Still not found: this is the first PVC-format commit. Default the current version to `v0.0.0` and the new version to `v0.0.1` (treat the first PVC commit as a PATCH).

## A staged held-back file on a request for the message only (Step 7)

Nothing is staged or unstaged on such a request, so a held-back file that is already staged stays in the index, and the held-back line says so: `Held back, may hold secrets: cert.pfx (staged, run git restore --staged -- cert.pfx from the repo root before you commit).` When the repo has no commit yet, the line gives `git rm --cached -f -- cert.pfx` instead, since git restore --staged fails there.
