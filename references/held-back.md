<!-- SPDX-License-Identifier: Apache-2.0 -->

# Held-Back Files

Step 1 of SKILL.md sends you here before any diff, on every run with a changed file. Run the name check on every path of the three name lists. The two parts after it belong to Step 1a.

## The name check

Check every listed path, tracked or not, by its file name and by the folders in its path:

- Held back: `.env`, `.env.*` and `*.env`, `.envrc` and `.envrc.*`, `*.pem`, `*.key`, `*.pfx`, `*.p12`, `*.jks`, `*.keystore`, `*.ppk`, `*.kdbx`, `id_rsa*`, `id_ed25519*`, `id_ecdsa*`, `id_dsa*`, `.npmrc`, `.pypirc`, `.netrc`, `.pgpass`, `.htpasswd`, `.git-credentials`, `.dockerconfigjson`, `kubeconfig`, `*.kubeconfig`, `wp-config.php`, `*.tfvars`, `*.tfvars.json`, `*.tfstate*`, and a path that ends in `.docker/config.json` or `.kube/config`.
- Held back unless it is source code such as tokenizer.py, PasswordInput.tsx, password_reset.html, lib/password.ts or utils/tokens.py: a file with secret, token, password or credential in its name, in any letter case, such as secrets.yaml, api-token.txt or passwords.csv, or one that otherwise looks like it holds a key or a credential. Code whose name says it holds secrets, such as secrets.py, api_keys.py or Credentials.swift, is held back too, unless its folder shows it holds no secrets: lang/en/passwords.php holds translation lines.
- Held back by its folder: every file under a folder named `.ssh` or `.gnupg`, and every file that is not source code under a folder named `secret`, `secrets`, `.secrets` or `credentials`, at any depth of the path. secrets/prod.yaml and config/credentials/gcp.json are held back, while pkg/secrets/manager.go and src/credentials/index.ts are code and are read.
- Held back as private, at any depth of the path: `CLAUDE.local.md`, `.claude/settings.local.json` and every file under `.claude/agent-memory-local/`, the local files of Claude Code. They belong in `.gitignore`: say so when you name them. A folder under `.claude/worktrees/` is another checkout of the repo: name it and never stage it, even when the user approves, and say that `.claude/worktrees/` belongs in `.gitignore`.

## What to do with a held-back file

Never diff or read a held-back file. Never stage one by default: name those in the chosen change set and ask whether to include them, and say once that a committed file stays in the git history after a later delete. A file the user approves is staged and committed with its diff never printed, and its bullet names the file only. A file you named that the user then says holds no secret is no longer held back: diff and read it like any other file. A file the user does not approve stays out of the change set and the bullets: it stays unstaged, or leaves the index first (Local Execution Steps in [commit.md](commit.md)). When the user says no, or nobody can answer, leave them out and say so in a line above the rationale: `Held back, may hold secrets: .env, id_rsa.` When the hold-back leaves nothing to commit, say so and stop.

## The scan of the added lines

Then read the added lines of the chosen change set in the printed diffs, staged ones included, and the new text files you stage, or would stage on a request for the message only, never a held-back one or an untracked database or dump file. When a line adds a value that looks like a key, a token, a password, a private key or a connection string with a password, hold that file back the same way and ask. Name the file and the line, never the value.

Run this scan before you ask about the held-back files, so that one question covers them all. A binary file gets no such scan. Never read an untracked database or dump file, such as app.sqlite, users.db, backup.dump or dump.sql: name it and ask before you stage it.
