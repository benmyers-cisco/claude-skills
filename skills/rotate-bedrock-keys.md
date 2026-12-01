---
name: rotate-bedrock-keys
description: Rotate the static AWS Bedrock IAM credentials and update every copy of them on this machine.
user-invocable: true
---

# /rotate-bedrock-keys

Rotates Ben's static AWS IAM access key used for Claude Code's Bedrock auth, and pushes the new
value into every place a copy of it lives. These copies don't sync with each other automatically —
that's exactly what broke Hanuman Hub login on 2026-11-30/12-01 (see
`~/.claude/projects/-Users-benmyers/memory/reference-gui-app-minimal-path.md` and
`feedback_aws-rotation-automated.md` for the incident).

## The known copies (as of 2026-12-01)

1. **`~/.zshenv`** — source of truth for interactive shells. The `AWS_ACCESS_KEY_ID` /
   `AWS_SECRET_ACCESS_KEY` lines live **just after** the `# <<< claude-code-config <<<` end
   marker, deliberately outside the `bedrock_doctor.py --fix`-managed block — that tool
   regenerates the block from a template with no AWS key lines in it, so leaving them inside
   means a future `--fix` silently deletes them. Keep them outside that block.
2. **`~/Library/LaunchAgents/com.benmyers.claude-hub.plist`** — `EnvironmentVariables` dict,
   `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` keys. Needed because launchd gives this
   process a minimal environment and never sources `~/.zshenv`; the Hub's spawned `claude`
   child inherits this plist's env.
3. **`~/.claude/settings.json`** — top-level `env` block. Historically held a full copy of
   these creds (see the incident write-up), but was deliberately emptied on 2026-12-01. Only
   touch this file if it currently has an `env.AWS_ACCESS_KEY_ID` entry — don't reintroduce one
   that isn't there.

Before relying on this list, re-grep in case something new has started embedding a copy:
```
grep -rl "AWS_ACCESS_KEY_ID" ~/Library/LaunchAgents/*.plist ~/.claude/settings.json 2>/dev/null
```
If that turns up a file not listed above, update it too and add it to this list.

## Steps

1. Ask Ben for the new `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` (whatever Cisco's
   rotation issued). Do not try to fetch or guess these — they must come from him.
2. Update `~/.zshenv`: replace the values on the `AWS_ACCESS_KEY_ID='...'` and
   `AWS_SECRET_ACCESS_KEY='...'` lines placed right after `# <<< claude-code-config <<<`. If
   those lines are missing, add them there (not inside the marker block) with the comment
   block explaining why, matching the current file.
3. Update `~/Library/LaunchAgents/com.benmyers.claude-hub.plist`: replace the
   `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` string values inside `EnvironmentVariables`.
4. Validate the plist (`plutil -lint`), then reload the launchd job so the new env takes
   effect immediately:
   ```
   UID_N=$(id -u)
   launchctl bootout gui/$UID_N/com.benmyers.claude-hub
   launchctl bootstrap gui/$UID_N ~/Library/LaunchAgents/com.benmyers.claude-hub.plist
   ```
   Confirm it came back: `launchctl list | grep claude-hub` (new PID, status 0) and
   `lsof -nP -iTCP:3200 -sTCP:LISTEN`.
5. Check `~/.claude/settings.json` for `env.AWS_ACCESS_KEY_ID`. If present, update it to match.
   If absent, leave it absent.
6. Run `python3 ~/.bedrock/bedrock_doctor.py` and confirm sections 1, 7, 8, and 10 all PASS
   (env vars present, AWS identity live, Bedrock accessible, Claude Code successfully invoked
   a model via Bedrock).
7. Report back: what was updated, the doctor summary line, and confirmation Hanuman Hub works
   (ask Ben to try a message in the Hub, or do it yourself if you have a way to check without
   disrupting his session).

## What NOT to do

- Don't run `bedrock_doctor.py --fix` as part of this — it doesn't touch AWS keys at all (it
  only manages the model/CA-cert block and expired duo-sso profile cleanup), and running it
  isn't necessary for a key rotation.
- Don't put the new secret key in a commit, a memory file, or anywhere outside the three
  locations above.
- Don't restart `com.benmyers.claude-remote-slack` or `com.benmyers.claude-remote-telegram`
  for this — confirmed 2026-12-01 that neither has its own copy of these creds (no `.env`
  files, nothing in their plists).
