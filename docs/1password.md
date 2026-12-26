# Secrets — 1Password

This repo is public, so no real credential lives in it. **1Password is the source
of truth for secrets**; the private `Joabesv/workstation` repo holds the template
and `restore-secrets.sh` that recreates the local files from the items below.

Vault: `Personal` (the `nexus` vault is shared/work material).

## 1Password conventions

- **SSH keys** live as **SSH Key** items, imported through the 1Password desktop
  app (`New Item → SSH Key → Add Private Key → Import a Key File`; the CLI
  cannot import existing keys). Authentication goes through the **1Password SSH
  agent** (`Settings → Developer → SSH agent`), configured with
  `IdentityAgent ~/.1password/agent.sock` in `~/.ssh/config`. Private keys never
  need to live in `~/.ssh`; remove local copies after verifying the agent works.
- **GPG** has no native 1Password item type. Store the armored key as a
  **Document** item and import it with `gpg --import`.
- **API tokens / client secrets** are **API Credential** items (built-in
  `credential` field), created with `2password create api-credential`.
- **Passwords** are **Password** (or Login) items.
- **Wi-Fi / NetworkManager profiles** contain PSKs and 802.1x material, so they
  are stored as an encrypted `.tar.gz` **Document** item rather than tracked.
- OAuth refresh state and short-lived MCP state (`mcp-auth.json`, `account.json`)
  are recreated by logging in again where needed, not backed up.

## Items

| Item (vault `Personal`) | Category | Used by | Restored to |
| --- | --- | --- | --- |
| `GitHub CLI Token` | API Credential | `gh` | `gh auth login --with-token` |
| `GitHub Copilot OAuth Token` | API Credential | Copilot | `~/.config/github-copilot/apps.json` |
| `OpenCode Service Password` | Password | opencode | `~/.config/opencode/service.json` |
| `Opencode Go API Key` | Password | OpenCode provider | `~/.local/share/opencode/auth.json`, `account.json` |
| `Axiom API Key` | API Credential | Axiom CLI / MCP | `~/.axiom.toml` |
| `Gmail MCP OAuth Client Secret` | API Credential | OpenCode Gmail MCP | rendered into `~/.config/opencode/opencode.json` |
| `Linear OpenCode Agent Client Secret` | API Credential | OpenCode Linear MCP | repo-local env / prompt |
| `Cloudflare Token` | API Credential | Cloudflare CLI | on demand |
| `sqarecloud` | API Credential | Squarecloud | `~/.config/squarecloud/config.json` |
| `git_secret_password` | Secure Note | `git-secret` (see `secret_reveal` fish function) | on demand |
| `Machine Upgrade Backup Passphrase` | API Credential | encrypted backups | on demand |
| `GitHub Joabesv SSH Key` | SSH Key | GitHub (`id_ed25519`) | 1Password SSH agent (no file) |
| `next_prod_key SSH Key` | SSH Key | production host | 1Password SSH agent (no file) |
| `wpp-server-prod SSH Key` | SSH Key | production host | 1Password SSH agent (no file) |
| `GPG Key — gabriel monteiro (contato@ufabcnext.com)` | Document | GPG signing/encryption | `gpg --import` |
| `NetworkManager Wi-Fi Profiles` | Document | NetworkManager | `/etc/NetworkManager/system-connections/` |

## Use the `2password` CLI, not raw `op`

[`2password`](https://github.com/Joabesv/2password) wraps `op` so agents work
with secrets without seeing them and batches a task into one approval prompt.
This is the native Node.js 24+ fork (installed with
`pnpm add -g github:Joabesv/2password`); no Bun is required.

```bash
2password find github axiom copilot      # returns op:// refs, never values
2password env write .env.tpl "REDIS_PASSWORD=op://Personal/<item>/password"
2password env run .env.tpl -- pnpm dev  # plaintext never touches disk
2password create api-credential --title "Provider API Key" --vault Personal --stdin
2password doctor                         # versions + setup; never prompts
```

A `.env.tpl` holding only `op://` references is safe to commit; a resolved
`.env` is plaintext and never is.

Use raw `op` for other item categories, edits and documents. Pass plaintext
through JSON templates on stdin, never in command arguments.

## Restoring a machine

```bash
git clone git@github.com:Joabesv/workstation.git ~/dev/workstation
bash ~/dev/workstation/scripts/bootstrap.sh
```

The bootstrap installs packages/tools, stows these dotfiles, and calls
`scripts/restore-secrets.sh` to materialise the files above from 1Password.
SSH keys never get written to disk: import them once through the desktop app,
turn on the SSH agent, and let `ssh` use the agent.

## What stays out of this repo

`gh/hosts.yml`, `github-copilot/apps.json`, `claude/.credentials.json`,
`claude/.claude.json`, `opencode/service.json`, `opencode.json`,
`zedis/redis-servers.toml`, `squarecloud/config.json`, `axiom-sre/config.toml`,
`.axiom.toml`, `.ssh/*`, `secrets/*` and any `.env` are gitignored as a second
line of defence.
