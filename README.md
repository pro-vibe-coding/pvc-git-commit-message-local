# pvc-git-commit-message-local

> [!IMPORTANT]
> This repo is the old home of pvc-git-commit-message-local. New versions are released in [pvc-stack](https://github.com/pglbiscuite/pvc-stack/tree/main/.claude/skills/pvc-git-commit-message-local) under the MIT license, next to the other Pro Vibe Coding skills. The copy here stays at the skill text of v0.6.0 and gets no more updates.

<p align="center"><img src="assets/pvc-git-commit-message-local-banner.jpg" alt="pvc-git-commit-message-local"></p>

![version](https://img.shields.io/badge/version-v0.6.1-blue) ![type](https://img.shields.io/badge/Claude%20Code-skill-7C5CFF) ![license](https://img.shields.io/badge/license-Apache%202.0-green)

> Writes a git commit message in PVC format from `git status` and `git diff` and, when you ask for a commit, runs it locally. Never pushes.

A Claude Code skill for local-only repos where you want Claude to run the commit. Made by Pro Vibe Coding. The skill reads the working tree, picks a SemVer bump from the diff, writes the message in `vX.Y.Z - headline` format, stages the named paths, commits through a quoted heredoc or a PowerShell here-string, and reports the short hash. It never pushes, never adds a remote, never sets an upstream.

The `-local` in the name means Claude runs the commit in your repo. Ask only for the message and you get the text, with nothing staged or committed.

## Table of Contents

- [Key Features](#key-features)
- [Install](#install)
- [Usage](#usage)
- [The PVC Commit Format](#the-pvc-commit-format)
- [Local Execution](#local-execution)
- [Output Rubric](#output-rubric)
- [Known Limitations](#known-limitations)
- [Sources](#sources)
- [Changelog](#changelog)
- [License](#license)

## Key Features

- Reads the names of the changed files and `git log` first, then the diffs of the files that do not look like secrets, and commits locally when you ask for a commit.
- Bumps SemVer 2.0.0 from the last commit: PATCH for fixes and docs, MINOR for new functionality, MAJOR for breaking changes.
- Honors the 0.y.z initial-development phase. A "would be major" change pre-1.0.0 stays MINOR.
- Stages the named paths for the work at hand, never `git add -A` blindly.
- Holds back files that look like secrets, by name and by folder (`.env` files, keys, credentials, anything under `.ssh`, files that are not source code under a `secrets` folder), and the local files of Claude Code such as `CLAUDE.local.md`, new or changed: it never prints their diff, names them and asks before staging them.
- Commits through a quoted heredoc in Bash or a single-quoted here-string in PowerShell, so the multi-line message keeps its lines.
- Local only: never pushes, never adds a remote, never sets an upstream.
- Reports the short hash after each commit.
- Handles a normal commit, an untracked-only first commit, a request for the message only, and a clean tree, where it refuses and invents no message.
- Checks the words before committing: no em dashes, no filler words, no vague nouns, plus the banned words of your project's CLAUDE.md.

## Install

This is a Claude Code skill. Two install paths.

### Project-local (recommended)

Copy the skill folder into the local-only repo where you want Claude to commit:

```text
<your-repo>/.claude/skills/pvc-git-commit-message-local/
```

Name the folder exactly `pvc-git-commit-message-local`, the same as the `name` field in the frontmatter, since the Agent Skills spec asks the folder name to match it. The `name` field sets the command; a folder with another name only adds a second command for the same skill. The skill activates for any Claude Code session opened in that repo.

**From the GitHub release zip:** it unpacks to a folder named `pvc-git-commit-message-local-<version>` (for example `pvc-git-commit-message-local-0.6.0`). Rename that folder to `pvc-git-commit-message-local` before you place it, so the folder name matches the `name` field.

**From a `git clone`:** the clone has the right folder name, but a clone inside your project leaves a `.git` folder in the skill folder, and your repo then records only a link to that clone (a gitlink), not the skill files. Clone outside the project and copy the folder in, or delete that `.git` folder.

### Personal (available across all your projects)

Copy the skill folder to your user-level skills directory:

```text
Windows:        %USERPROFILE%\.claude\skills\pvc-git-commit-message-local\
macOS / Linux:  ~/.claude/skills/pvc-git-commit-message-local/
```

If you set `CLAUDE_CONFIG_DIR`, use the folder it names instead of `~/.claude`.

Because this skill runs the commit itself when you ask for one, install it personally only if you want that behavior in every repo you open. To keep it to chosen repos, use the project-local install and leave it out of the repos where you run commits by hand.

Claude Code picks up the new skill in the running session. If it does not show, run `/reload-skills`.

### Verify the install

Open Claude Code in the repo you copied the skill into, or in any project if you installed it personally, then ask:

```text
What skills are available?
```

Confirm `pvc-git-commit-message-local` appears in the list with its description. See [REQUIREMENTS.md](REQUIREMENTS.md) for what the machine needs (git and a repo).

## Usage

Make changes in a working tree, then ask Claude Code to commit. These phrasings usually load the skill and end in a commit:

```text
commit this
make a commit
git commit
/pvc-git-commit-message-local
```

To get the message without a commit, ask for the message. Claude prints it and stops: nothing gets staged or committed.

```text
write a commit message
what should I commit this as
message for these changes
```

Claude may load the skill on its own for these requests. That is on purpose: the skill commits only on a plain request to commit, and a request for the message alone needs it too. To have it run only when you type `/pvc-git-commit-message-local`, add the line `disable-model-invocation: true` to the frontmatter of its SKILL.md. Claude then no longer loads it on its own. The Claude Code docs suggest that line for a skill with side effects, such as a commit; this skill leaves it out so that a request for the message alone still loads it.

Agent response (happy path):

```text
PATCH from v1.4.2 to v1.4.3, behavior fix, no public API change.

v1.4.3 - Fixed Wrong Status Code on /api/leads Validation Error

- Returned 422 instead of 500 when payload missing required fields
- Added regression test covering the missing-email case
- Updated error response shape to include the failed field name

committed a1b2c3d
```

The skill stages the named paths, runs the commit, and reports the short hash. It never pushes and never adds a remote.

## The PVC Commit Format

```text
vX.Y.Z - Headline Summarizing the Main Change

- first concrete change
- second concrete change
- third concrete change
```

Rules:

1. First line is `vX.Y.Z - headline`. No quote characters in the headline, and no double quote anywhere. A blank line follows it, then the bullets begin (the git subject and body separator).
2. Body lines start with `- ` (hyphen, single space), one concrete change per bullet.
3. Past-tense verbs throughout (added, fixed, changed, removed, renamed, wired, refactored).
4. 3 to 7 bullets target. Under 3 is acceptable when the diff genuinely contains fewer changes. Over 7 forces grouping by file family.
5. No em dashes, no double quotes, no filler words, and none of the banned words of SKILL.md Step 6 or of your project's CLAUDE.md. A code identifier, a technical term (spread operator), a file name or a command keeps its exact text; a word rule taken from CLAUDE.md applies to plain prose only.
6. Inline code references inside bullets stay plain text, no backticks: in a double-quoted `-m` string a backtick has a special meaning in Bash and in PowerShell, while both forms the skill runs take every character literally. Quoted strings use single quotes.
7. No GitHub autolink triggers: no word starting with `@`, and no bare `#` before digits unless you mean that issue. GitHub shows such a word as a link to a user or an issue.
8. No trailers. The message ends at the last bullet, even when Claude Code's built-in commit instructions ask for a trailer, unless the managed settings of an organization set an attribution line: the skill keeps that line and says so.
9. No secret or private value in the headline, the bullets, the rationale line or a note. The skill names the setting, the variable or the file, never a key, a token, a password, a mail address or an internal host name.

### Turn off Claude Code's own trailer

Claude Code tells Claude that your own rule about attribution, such as one in CLAUDE.md or memory, takes precedence over its commit line, unless managed settings set that line. So rule 8 covers the default line and a line from user, project or local settings.

To stop Claude Code from adding its trailer, and the session link of cloud and Remote Control sessions, put this in the repo's `.claude/settings.json`, or in your personal `~/.claude/settings.json` (`%USERPROFILE%\.claude\settings.json` on Windows; with `CLAUDE_CONFIG_DIR` set, the `settings.json` in the folder it names):

```json
{
  "attribution": {"commit": "", "pr": "", "sessionUrl": false}
}
```

The shorter `"attribution": false` needs Claude Code v2.1.281 or later; an older version rejects it and skips the whole settings file that holds it. The older `includeCoAuthoredBy` key is deprecated. Claude Code reloads settings files when they change and applies most edits to the running session. To check that the file loaded, run `/status` and read the `Setting sources` line.

To leave out Claude Code's built-in commit and pull request instructions as well, set `"includeGitInstructions": false` in a settings file. That also leaves out the git status snapshot that Claude Code reads when a conversation starts, and the instruction to run a skill named `verify` or `simplify` before each commit.

## Local Execution

What this skill does at commit time:

- Stages the specific paths for the work at hand. It avoids `git add -A` unless the repo is known-clean, and if the repo holds folders meant to stay out of git it checks with `git check-ignore` that they are ignored before staging a folder near them, and leaves such a folder unstaged when the check shows it is not ignored. When you choose to commit only the staged changes, it stages nothing more.
- Holds back files that look like secrets, new, staged or changed, by four rules. A file with one of these names is held back, tracked or not: `.env`, `.env.*` and `*.env`, `.envrc` and `.envrc.*`, `*.pem`, `*.key`, `*.pfx`, `*.p12`, `*.jks`, `*.keystore`, `*.ppk`, `*.kdbx`, `id_rsa*`, `id_ed25519*`, `id_ecdsa*`, `id_dsa*`, `.npmrc`, `.pypirc`, `.netrc`, `.pgpass`, `.htpasswd`, `.git-credentials`, `.dockerconfigjson`, `kubeconfig`, `*.kubeconfig`, `wp-config.php`, `*.tfvars`, `*.tfvars.json`, `*.tfstate*`, and a path that ends in `.docker/config.json` or `.kube/config`. A file with secret, token, password or credential in its name, or one that otherwise looks like it holds a key or a credential, is held back when it is not source code: a data, config or text file such as `secrets.yaml`, `api-token.txt` or `passwords.csv`. Source code with such a word in its name, such as `tokenizer.py`, `PasswordInput.tsx`, `password_reset.html`, `lib/password.ts` or `utils/tokens.py`, is read like any other file, and the scan of the added lines still catches a key that someone wrote into it. Code whose name says it holds secrets, such as `secrets.py`, `api_keys.py` or `Credentials.swift`, is held back too, unless its folder shows it holds no secrets: `lang/en/passwords.php` holds translation lines and is read like any other file. A file is also held back by its folder: every file under a folder named `.ssh` or `.gnupg`, and every file that is not source code under a folder named `secret`, `secrets`, `.secrets` or `credentials`, so `secrets/prod.yaml` is held back and `pkg/secrets/manager.go` is read. The local files of Claude Code are held back as private, at any depth of the path: `CLAUDE.local.md`, `.claude/settings.local.json` and every file under `.claude/agent-memory-local/`; the skill says that they belong in `.gitignore`. A folder under `.claude/worktrees/` is another checkout of the repo, and the skill never stages it. The skill reads the file names before any diff and leaves the held-back files out of every diff it prints, so their content does not reach the session or its transcript. It names the held-back files of the chosen change set and asks whether to include them, and it says that a committed file stays in the git history after a later delete. A file you approve is staged and committed with no diff printed, and its bullet names the file only. A file you say holds no secret is no longer held back: the skill diffs it and reads it like any other file. It does not read an untracked database or dump file, such as `app.sqlite` or `dump.sql`: it names the file and asks before staging it. When you say no, or when nobody can answer, it leaves the held-back files out and says so. When nothing is left to commit, it says so and stops.
- Commits with the shell Claude Code uses: a quoted heredoc in Bash, a single-quoted here-string in PowerShell, so the multi-line message keeps its lines. Claude Code has no cmd.exe tool. To run a commit by hand in cmd.exe, which does not take a multi-line `-m` message well, use PowerShell or Git Bash, or run `git commit` with no `-m` and paste the message into the editor it opens.
- Never pushes, never adds a remote, never sets an upstream. If the host project's CLAUDE.md allows pushing, that rule belongs to the project, not to this skill; the skill still never pushes on its own.
- Reports the short hash for each repo committed.
- Asks its questions (whether to commit when the request names neither a commit nor the message, the bump, staged or everything, the held-back files) in auto mode too. It skips them only when you say not to stop for questions, or when nobody can answer, as in a `claude -p` run, and then names each choice it made.
- In a `claude -p` run, Claude Code denies a commit that nothing approved. Pre-approve it for the shell the session uses, for example with `--allowedTools "Bash(git status *),Bash(git diff *),Bash(git log *),Bash(git check-ignore *),Bash(git add *),Bash(git commit *),Bash(git restore --staged -- *),Bash(git rm --cached -f -- *),PowerShell(git status *),PowerShell(git diff *),PowerShell(git log *),PowerShell(git check-ignore *),PowerShell(git add *),PowerShell(git commit *),PowerShell(git restore --staged -- *),PowerShell(git rm --cached -f -- *)"`. The `git status`, `git diff` and `git log` rules cover the reads the skill starts with. Claude Code's own example of a commit in a `claude -p` run pre-approves these three too. The `git check-ignore` rule covers the check that the skill runs before it stages a folder near folders meant to stay out of git. The `git restore --staged --` and `git rm --cached -f --` rules let the skill take a staged held-back file out of the index, and the file on disk stays as it is; without them, such a file ends the run with no commit. They end in two dashes, the way the skill writes both commands, so they do not approve another form such as `git restore --staged --worktree`, which discards edits. The `git add *` rule also approves `git add -A`; the skill stages named paths. On Windows the commit runs in the PowerShell tool when that tool is on, and a Bash rule does not cover it. Windows without Git Bash has no Bash tool. When the commit does not run, for this reason, a failing pre-commit hook or a missing git identity, the skill prints the message and says that the commit did not run.

The never-push rule is an instruction to Claude. To have Claude Code refuse a push as well, add deny rules for both shells to your settings:

```json
{
  "permissions": {
    "deny": ["Bash(git push *)", "PowerShell(git push *)"]
  }
}
```

Keep both rules. On Windows with Git Bash, a Bash deny rule alone turns the PowerShell tool off for the session. A push written another way, such as `git -C . push`, does not match these rules.

Install this skill in the repos where you want Claude to run the commit for you.

## Output Rubric

Use these checks to judge a commit the skill made. They restate the rules of SKILL.md and its reference files.

| Dimension              | Pass criteria                                                                                                                      |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| format_exact           | First line matches `^v\d+\.\d+\.\d+ - .+$`. A blank line separates the headline from the body. Body lines match `^- .+$`. Zero double-quote and zero backtick characters in the body. |
| version_bump_valid     | Follows SemVer 2.0.0. A repo at 0.y.z never jumps to 1.0.0 without user opt-in.                                                    |
| bullet_count           | 3 to 7 bullets, or fewer when the diff supports it, or grouped when over 7.                                                        |
| concrete_subjects      | Every bullet names a specific file, function, route, or feature. Zero vague nouns.                                                 |
| voice_consistency      | Zero em dashes. Zero matches against SKILL.md Step 6 or the banned words of the project's CLAUDE.md. A code identifier, a technical term (spread operator), a file name or a command keeps its exact text; a word rule taken from CLAUDE.md applies to plain prose only. |
| grounded_in_diff       | Every bullet maps to a real hunk of the chosen change set, or to a file the commit stages by name. Zero hallucinated changes. |
| local_commit_executed  | On a commit request, the commit runs locally on named paths through a quoted heredoc or a single-quoted here-string, and the short hash is reported. A request for the message only commits nothing. Zero push, zero remote or upstream change. |
| edge_case_coverage     | Handles clean tree (refusal), first commit, no prior PVC version in log, staged plus unstaged ambiguity, files that look like secrets, binary-only diffs, many-file grouping. |
| internal_vs_public     | New internal-only files default to PATCH, not MINOR. New publicly-exported symbols are MINOR.                                      |
| headline_length        | Target 50 chars, hard cap 60. Past tense always. Title Case.                                                                                  |

## Known Limitations

- Does NOT push, add a remote, or set an upstream. Local commits only. Run `git push` yourself when you want the commits on a remote.
- Does NOT run `git add -A` blindly. It stages the named paths for the work at hand.
- Does NOT bump the version in `package.json`, `pyproject.toml`, or any source file. The version lives only in the commit message.
- Does NOT write CHANGELOG.md entries or release notes.
- Does NOT enforce Conventional Commits prefixes (`feat:`, `fix:`). The PVC format uses `vX.Y.Z` instead.
- Does NOT amend, reword, squash, revert or otherwise rewrite commits.
- The hold-back goes by file names and folder names. A secret in a file with an everyday name, such as `.mcp.json` or the `env` block of `.claude/settings.json`, or in source code under a `secrets` folder, is caught only by the scan of the added lines, after its diff was printed in the session. A database or dump file that git already tracks is diffed like any other file.

## Sources

Grounded in:

- [Semantic Versioning 2.0.0](https://semver.org/) for MAJOR, MINOR, PATCH bump rules and the 0.y.z phase
- [Conventional Commits 1.0.0](https://www.conventionalcommits.org/) for internal change classification
- Tim Pope, ["A Note About Git Commit Messages"](https://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html) (2008) for the short subject line and the blank line between subject and body
- [Keep a Changelog 1.1.0](https://keepachangelog.com/) for grouping categories (Added, Changed, Fixed, Removed)
- PVC voice rules, cut to the word rules that fit any commit message (SKILL.md Step 6)

## Changelog

- **v0.6.1 (2026-12-03).** This repo is retired. New versions of the skill are released in the [pvc-stack](https://github.com/pglbiscuite/pvc-stack/tree/main/.claude/skills/pvc-git-commit-message-local) repo under the MIT license. The skill text here is the one of v0.6.0: only the version line, the badge and the note at the top of this README changed.
- **v0.6.0 (2026-12-02).** Closes the three known limits of v0.5.5. The hold-back now also goes by folder: every file under a folder named `.ssh` or `.gnupg` is held back, and so is every file that is not source code under a folder named `secret`, `secrets`, `.secrets` or `credentials`, so `secrets/prod.yaml` is held back and `pkg/secrets/manager.go` is read. The list of secret file names has more names: `.envrc` and `.envrc.*`, `*.ppk`, `*.kdbx`, `id_dsa*`, `.pgpass`, `.htpasswd`, `.dockerconfigjson`, `kubeconfig`, `*.kubeconfig`, `*.tfvars.json`, and the paths that end in `.docker/config.json` or `.kube/config`. The local files of Claude Code, `CLAUDE.local.md`, `.claude/settings.local.json` and every file under `.claude/agent-memory-local/`, are held back as private, and the skill says that they belong in `.gitignore`; a folder under `.claude/worktrees/` is never staged. When it asks about a held-back file, the skill says that a committed file stays in the git history after a later delete, and it asks once, after the scan of the added lines; after a no it names the files it left out. It does not read an untracked database or dump file: it names the file and asks. On a clean working tree it stops after the name lists. The SKILL.md body went from 18,661 to 13,797 characters, about 4,800 tokens as measured on Claude Opus 5.5, so all of it fits in the first 5,000 tokens that a compaction keeps of a skill: the name check moved to `references/held-back.md`, which the skill reads on every run with a changed file, the commit steps and both commit forms moved to `references/commit.md`, which it reads on a request to commit, and three rare cases moved to `references/rare-cases.md`. Both unstage commands now end their options with two dashes, and so does the line that tells you how to unstage a held-back file by hand, which also says to run it from the repo root. The pre-approval rules of a `claude -p` run in this README are narrower for the two unstage commands and name `git check-ignore`. REQUIREMENTS.md names git 2.23 as the oldest git that works. This README no longer advises a new session after a settings change, and it names the `includeGitInstructions` setting. The description no longer names pvc-end-set, a skill that is not part of this repo.
- **v0.5.5 (2026-11-27).** The skill reads the names of the changed files before any diff and never prints the diff of a file that the name check holds back: each such file is left out of every diff, so its content does not reach the session or its transcript. The name check now covers changed tracked files and staged files too, not only new ones, and it has two rules. A file on the list of secret file names is held back, tracked or not, and the list has more names: `*.p12`, `*.jks`, `*.keystore`, `id_ecdsa*`, `.npmrc`, `.pypirc`, `.netrc`, `.git-credentials`, `wp-config.php`, `*.env`, `*.tfvars` and `*.tfstate*`. A file with secret, token, password or credential in its name is held back when it is not source code: `secrets.yaml` is held back, and `tokenizer.py` is read like any other file. Code whose name says it holds secrets, such as `secrets.py`, is held back too, unless its folder shows it holds no secrets: `lang/en/passwords.php` holds translation lines. The word credential takes the place of `credentials*.json`, so `credentials`, `credentials.yml` and `gcp-credentials.json` are held back too. A held-back file you approve is committed with no diff printed, and its bullet names the file only. A file you say holds no secret is no longer held back, and the skill reads it like any other file. Before the first commit, a staged held-back file leaves the index with `git rm --cached -f`, which also works on a file that was staged and then changed again. Both unstage commands take the path from the repo root, so they also run from a subfolder. A large diff is read file by file, never from a preview. No line the skill writes quotes a secret or a private value such as a mail address. The SKILL.md body is shorter, 18,661 characters where it had 21,165, and ordered by need: the output rules and the pointer to the worked examples moved up, and the attribution settings and the cmd.exe note moved to this README. Also: the skill says it does not amend or reword a commit, the commit forms name the shell tool, and this README explains why the skill may load on its own, the `disable-model-invocation` line, `CLAUDE_CONFIG_DIR`, a clone inside a project and the read and unstage rules of a `claude -p` run.
- **v0.5.4 (2026-11-27).** On a request for the message alone the skill stages and unstages nothing, so a held-back file that is already staged stays in the index. The held-back line now says so and gives the command that takes the file out, also in a repo with no commit yet. On such a request the skill also reads the new text files it would stage, so a key in a new file is named before you commit by hand.
- **v0.5.3 (2026-11-27).** The secrets hold-back also reads the added lines of the change set now, staged ones included, and holds back a file that adds a value that looks like a key, a token or a password; it names the file and the line. A bullet names the setting or the variable and never quotes a secret value. A held-back file that was already staged is unstaged before the commit, and its change stays in the working tree; when that cannot run, the skill commits nothing and says why.
- **v0.5.2 (2026-11-27).** SKILL.md no longer prints its first worked example a third time. The message stays in the two shell blocks, and its rationale line moved to the output rules. The body is shorter, so more of it stays in context after a compaction.
- **v0.5.1 (2026-11-27).** Fixed three points that a check against the Claude Code docs of 2026-11-27 found. Example 7 in `references/examples.md` no longer carries a bullet that reports a check where the format asks for a change. The note on a `claude -p` run gives the pre-approval rules for both shells, since on Windows the commit runs in the PowerShell tool. Format rule 8 keeps an attribution line that the managed settings of an organization set, and the skill says so in one line.
- **v0.5.0 (2026-11-25).** Fixed what a check against the Claude Code docs of 2026-11-25 found. A request for the message only, such as 'write a commit message', now prints the message and commits nothing; 'commit this' commits as before. For a request such as 'save my changes', the skill asks whether to commit before any other question. The description no longer claims 'wrap this up', 'save my changes' or 'commit the session', and it names pvc-end-set as the skill for closing a work set. Before staging new files, the skill holds back the ones that look like secrets, such as `.env` files and keys, names them and asks; when nothing is left to commit, it says so and stops. Auto mode no longer skips the questions: the skill skips them only when you say so or when nobody can answer, as in a `claude -p` run. Every bullet maps to a real change, and the skill invents none. The word check keeps only the rules that fit any commit message and takes further word rules from your project's CLAUDE.md for plain prose only, so a code identifier, a file name, a command or a technical term such as the spread operator keeps its exact text. A bullet may quote a string in single quotes; the headline holds no quote mark, and the message no double quote. A folder meant to stay out of git stays unstaged when `git check-ignore` shows it is not ignored. The commit runs through the shell Claude Code uses, Bash or PowerShell. The attribution setting in format rule 8 also turns off the session link. The version scan of a long history prints at most three lines. The SKILL.md body went from 481 to 258 lines: the trigger lists, the rubric, the sources and the install notes left it, seven of the eight worked examples moved to `references/examples.md`, and the Local Execution Steps moved up to follow Step 7, since Claude Code keeps only the first 5,000 tokens of a skill after compaction. The README says a new skill shows up in the running session, with `/reload-skills` as the fallback, and gives two deny rules that make Claude Code refuse a push. When a commit does not run, such as in a `claude -p` run that did not pre-approve it, the skill says so and prints no hash. The Install section now says that the `name` field sets the command.
- **v0.4.3 (2026-11-24).** Fixed small errors that a review found. REQUIREMENTS.md gives both git identity commands with a value in quotes, since the old commands only read the setting. Step 1 runs `git status --short --untracked-files=all`, so each new file inside a new folder shows by name. When you choose to commit only the staged changes, the skill stages nothing more. When only staged or only unstaged changes exist, new files of the same work get staged with them by name. The version scan reads the whole history when the last 10 commits hold no version. The Bash example commits through a quoted heredoc. Format rule 1 and the note on the paste block now match what Claude runs and prints. Two bullets of Example 2 and the Step 4 sample follow the past-tense and Title Case rules.
- **v0.4.1 (2026-09-22).** README shows the cream banner `assets/pvc-git-commit-message-local-banner.jpg` full width under the title, the card art on a sheet in its own paper color with the PVC five-bar mark bottom right; the social preview matches it with the mark bottom left. Docs only, no change to what the skill does.
- **v0.4.0 (2026-09-17).** First public release under Apache 2.0. Added the Apache License 2.0, a NOTICE file, an SPDX header in SKILL.md, a public TRADEMARK.md, REQUIREMENTS.md and the README artwork under `assets/`. Format rule 8 (no attribution trailers) added 2026-09-16. README rewritten for a public reader.
- **v0.3.0-local (2026-07-15).** First packaged release of the local-executing variant: single-dash bullets, Title Case headlines, the blank line between headline and body, and local commit execution on named paths.

## License

This project is licensed under the [Apache License 2.0](LICENSE). See [LICENSE](LICENSE) and [NOTICE](NOTICE) for details.

"Pro Vibe Coding" and "PVC" are trademarks. The license does not grant rights to use them. See [TRADEMARK.md](TRADEMARK.md).

Claude and Claude Code are trademarks of Anthropic. This project is independent. It is not affiliated with, endorsed by, or sponsored by Anthropic.
