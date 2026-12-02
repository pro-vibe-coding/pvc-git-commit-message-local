<!-- SPDX-License-Identifier: Apache-2.0 -->

# Running the Commit

Step 7 of SKILL.md sends you here on a request to commit, before you stage anything. The last part also serves a user who asks how to paste or run the commit from their own shell.

## Local Execution Steps

On a request to commit, Claude runs the commit itself in the host project:

1. Stage NAMED paths for the work at hand, and never a held-back file the user did not approve, also not through its folder. An approved held-back file is staged by name, with no diff printed. On a STAGED only answer (Step 1a case 4, also the default when no question can be asked) stage nothing and commit the index as it is. A staged held-back file the user did not approve comes out of the index first, with `git restore --staged -- ':(top)<file>'` (`git rm --cached -f -- ':(top)<file>'` before the first commit); its change stays in the working tree. When that call does not run, commit nothing: print the message and say in one line that the commit did not run and why. Avoid git add -A unless the repo is known-clean. Before staging a folder near folders meant to stay out of git, check with git check-ignore that they are ignored, and leave such a folder unstaged when the check shows it is not ignored, or when the check cannot run.
2. Commit with the shell tool in use: in the Bash tool, git commit -F - with a quoted heredoc (`<<'PVCMSG'`); in the PowerShell tool, git commit -m with a single-quoted here-string whose closing `'@` sits at column 0. Never a double-quoted -m string, and never one -m per line, since git puts a blank line between -m values.
3. LOCAL ONLY, absolute: never git push, never add a remote, never set an upstream. If the host project's CLAUDE.md allows pushing, this skill still never pushes on its own.
4. Report back Path A as usual PLUS the short hash per repo committed.

## When the commit does not run

When the commit does not run (the call is denied, as in a claude -p run where no rule, hook or auto mode classifier approved git add and git commit, a pre-commit hook fails, or git has no user name and email), print the message, say in one line that the commit did not run and why, and print no hash.

## How Claude Runs the Commit

Both commit forms keep the newlines and take every character literally, and the message holds no double quote and no backtick, so the outer shell owns all quoting. Both carry Example 1, a bug fix, PATCH from v1.4.2 to v1.4.3.

### PowerShell tool

The closing `'@` MUST sit at column 0:

```powershell
git commit -m @'
v1.4.3 - Fixed Wrong Status Code on /api/leads Validation Error

- Returned 422 instead of 500 when payload missing required fields
- Added regression test covering the missing-email case
- Updated error response shape to include the failed field name
'@
```

### Bash tool (macOS, Linux, Git Bash on Windows)

The quoted PVCMSG delimiter stops every expansion:

```bash
git commit -F - <<'PVCMSG'
v1.4.3 - Fixed Wrong Status Code on /api/leads Validation Error

- Returned 422 instead of 500 when payload missing required fields
- Added regression test covering the missing-email case
- Updated error response shape to include the failed field name
PVCMSG
```
