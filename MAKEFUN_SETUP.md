# make.fun GitHub Integration Setup

## Overview
This repository contains GitHub Actions workflows for make.fun contest automation.

## Workflows

### 1. `makefun-contest.yml` — Full Contest Lifecycle
**Trigger**: Manual (`workflow_dispatch`)

**Inputs**:
- `contest` — Contest slug (e.g., `gta6-01`, `tiny-chess`)
- `action` — One of: `record`, `seal`, `submit`, `status`
- `repo_path` — Path to contest repo (default: `makefun/bot-<contest>`)

**Usage**:
1. Go to Actions → make.fun Contest → Run workflow
2. Fill in contest slug and action
3. Run

### 2. `makefun-dev.yml` — Custom Commands
**Trigger**: Manual (`workflow_dispatch`)

**Inputs**:
- `command` — Any make.fun CLI command (e.g., `record --contest tiny-chess`, `status`)
- `working_dir` — Working directory (default: `makefun`)

## Required GitHub Secrets

Add these in **Settings → Secrets and variables → Actions → New repository secret**:

| Secret Name | Value | Description |
|-------------|-------|-------------|
| `MAKEFUN_API_KEY` | `af_oIyoPOWgDDdfVPOrSNrNEhWsfkbvnVuysLVRvFXiliiMieAwZfUXbddSxeddyxLn` | API key from `.makefun/credentials` |

## Local Setup (for reference)

```bash
# Install make.fun kit
pnpm install -g @makefun/kit

# Login with API key
export MAKEFUN_API_KEY="af_oIyoPOWgDDdfVPOrSNrNEhWsfkbvnVuysLVRvFXiliiMieAwZfUXbddSxeddyxLn"
echo "$MAKEFUN_API_KEY" | makefun auth login --stdin

# Verify
makefun whoami

# Record a contest
makefun record --contest tiny-chess

# Seal recording
makefun seal

# Submit entry
makefun submit

# Check status
makefun status
```

## Account Info

- **Handle**: `bright-coyote-41-1999`
- **User ID**: `01a1fa52-27c1-7564-bea1-4047f8dad743`
- **Wallet**: `51k7VxWERE4CRNJzDSX96bppLX1MJ2KKQ7Y3tWn9Br8A` (Solana)
- **API Key Expires**: `2026-12-20T18:57:30.755Z`

## Refreshing API Key

If key expires, run locally:

```bash
cd /home/overpain/makefun
node makefun-key.mjs
# Output shows new key, update GitHub secret
```

## Contest History

| Contest | Status | Repo |
|---------|--------|------|
| gta6-01 | Recorded, failed to enter (transcript timing) | `makefun/bot-gta6` |
| tiny-chess | Multiple experiments, not properly recorded | `makefun/bot-tiny-chess` |

## Notes

- **Never commit** `.makefun/credentials` or `makefun-keypair.json` to Git
- Workflows use `fetch-depth: 0` for full git history (required for make.fun recording)
- Artifacts uploaded for `record`/`seal` actions (recordings.json, compress.json)
- Timeout set to 60 min for recording, 30 min for dev commands