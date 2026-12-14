# GalaxyPass for Claude

Let Claude Code use the SSH keys, API keys, database logins, `.env` files and key files (signing keystores, PGP, PEM keys and certificates) you keep in [GalaxyPass](https://pass.galaxyorb.cloud), without pasting them into the chat.

## Install

In Claude Code:

```
/plugin marketplace add GalaxyOrb-cloud/galaxypass-claude
/plugin install galaxypass@galaxypass
```

Then ask Claude to "sign in to GalaxyPass". It shows a link and a code; open the link, type the code, choose the vaults for Claude and approve.

Needs Node.js 22 or newer, on Linux or macOS. `ssh_run` also needs the `ssh` command.

## What it can do

| Tool | What it does |
| --- | --- |
| `list_secrets` | Names and types of what Claude was given, never values |
| `ssh_run` | Runs a command on a server you allowed, signing in with a stored key |
| `http_request` | Calls an API you allowed; GalaxyPass adds the key |
| `run_with_secrets` | Runs a command with secrets in its environment (for example `DATABASE_URL`); key files come as a temporary file deleted afterwards |
| `write_env` | Writes a `.env` file (0600), never over an existing one unless asked |
| `get_secret` | Shows one value, only if you allowed this connection to read values |
| `save_secret` | Saves a new API key, SSH key, database login, `.env` file or key file (if you allowed saving), read straight from its file |
| `sign_in`, `finish_sign_in`, `status`, `sign_out` | The connection |

## What Claude can see

Be clear about this before you share anything:

- **Claude only gets vaults made for it.** A vault for Claude holds SSH keys, API keys, databases, `.env` files and key files only, and can't be shared with anyone.
- **The plugin can read everything in those vaults.** It runs on your computer and holds the key to them, so Claude could get at the values even with "Claude may read values" off. That switch turns off the tool that shows values; it isn't a wall. Put in only what you'd give Claude.
- **Values are kept out of the chat on purpose.** The tools use them without showing them, and mask known values (6 characters or longer) in command and server output. A command can still print a value in a changed form (encoded, split up), so masking is a safety net, not a promise.
- **Your rules apply to SSH and API calls.** With `ssh_run`, a key works only on the hosts in its `agent: hosts` field, as the user in `agent: ssh user`, and only for the commands in `agent: commands` if you set it. With `http_request`, an API key works only on its `agent: hosts`. These rules don't limit `run_with_secrets` and `write_env`: any secret in the vault can go into a command or a `.env` file on your computer.
- **Saving reads files.** If you allowed saving, `save_secret` reads the files Claude points it at, with your user's permissions, and stores them in your vault for Claude. It only adds new secrets; it never changes or deletes one.
- **Key files go to commands as files.** `run_with_secrets` writes a key file or SSH private key to a temporary file only your user can read, and deletes it when the command ends.
- **You see what it did.** Each use is recorded, encrypted so only you can read it, under GalaxyPass → AI & machines. You can pause or remove the connection there at any time.
- **Post-quantum handover.** The vault keys and sign-in tokens the plugin receives, and the records it writes for you, are sealed with ML-KEM-1024 (the NIST post-quantum standard) together with X25519, so a recording of them can't be opened later by a quantum computer that breaks only the classic part. Plugin 0.2.0 or newer is needed; older versions can no longer connect.

Your sign-in and the connection's key are stored in `~/.config/galaxypass` (only your user can read them). `sign_out` removes the connection and deletes them.

## Limits

Basic: 5 secrets in vaults for Claude and 1 connection. Plus: 50 and 3. Pro: unlimited.

Terms: https://galaxyorb.cloud/terms#galaxypass · Privacy: https://galaxyorb.cloud/privacy#galaxypass

---
Copyright © 2026 GalaxyOrb LLC. All rights reserved. You may install and use this plugin with GalaxyPass; no licence is granted to copy, modify or redistribute the code. The open-source packages bundled in `server.mjs` keep their own licences: see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
