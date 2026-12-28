# Running your own findpic bot

[← Back to the README](../README.md)

This guide takes you from an empty @BotFather chat to a deployed bot, then covers settings, upgrades and troubleshooting.

**Set up**
- [How it fits together](#how-it-fits-together)
- [Before you start](#before-you-start)
- [1. Create the bot](#1-create-the-bot)
- [2. Publish its identity](#2-publish-its-identity)
- [3. Log the token out of the cloud API](#3-log-the-token-out-of-the-cloud-api)
- [4. Add the secrets to GitHub](#4-add-the-secrets-to-github)
- [5. Deploy](#5-deploy)

**Run it**
- [Settings](#settings)
- [Day-to-day operations](#day-to-day-operations)
- [Rotating the token](#rotating-the-token)
- [Security](#security)
- [Troubleshooting](#troubleshooting)

---

## How it fits together

```
 Telegram  ⇄  local Bot API server  ⇄  findpic-bot  →  exiftool
                                          │
                                          └─  SQLite database
```

| Part | What it does |
|---|---|
| **Local Bot API server** | Talks to Telegram for the bot. It raises the download limit from 20 MB to 2 GB. |
| **`findpic-bot`** | Receives messages, runs the analysis and replies. Carries its own pinned exiftool. |
| **`findpic-janitor`** | Clears this bot's part of the Bot API server's download folder. |
| **GitHub Actions** | Runs the tests, then deploys the exact commit that passed. |

## Before you start

You need:

- a Telegram account;
- a fork of this repository, with GitHub Actions enabled;
- a Linux server with Docker and the Compose plugin, and an SSH account in the `docker` group;
- a local Bot API server on that server.

`deploy/docker-compose.yml` expects the Bot API server on a Docker network called `remy_default`, under the name `remy-bot-api`, with its files in `/var/lib/telegram-bot-api`. If yours is set up differently, change `BOT_API_BASE`, the volume paths and the network name in that file.

The deploy account must be able to read the Bot API server's files. The container runs under that account's numeric user id, which the deploy detects for you.

---

## 1. Create the bot

Open [@BotFather](https://t.me/BotFather) in Telegram and send `/newbot`. It asks for two things:

| Prompt | What to enter |
|---|---|
| Name | Anything. Step 2 replaces it. |
| Username | Must be free, and must end in `bot`. |

BotFather replies with a token that looks like `8123456789:AAF…`.

> **The token is the entire credential.** Anyone holding it controls the bot. Do not paste it into a chat, a commit or an issue. If it leaks, [rotate it](#rotating-the-token).

Optional, but recommended: send `/setprivacy`, select the bot and choose **Enable**. If the bot is ever added to a group, it then sees only messages addressed to it. Direct messages are not affected.

## 2. Publish its identity

One command sets the name, both descriptions, the command menu and the avatar, in English and Ukrainian. Preview it first. This needs no token and contacts nobody:

```bash
pip install -e ".[bot]"
python -m findpic.bot --setup --dry-run
```

Then put the token where the command can read it, and publish:

```bash
cp deploy/.env.example deploy/.env
$EDITOR deploy/.env                      # set BOT_TOKEN=…
python -m findpic.bot --setup
```

`deploy/.env` is ignored by git. **Do not put the token in `deploy/.env.example`**: that file is tracked, and committing it would publish the token.

```
connected as @your_bot (id=8123456789)

  [ok]   English      name
  [ok]   English      short description
  [ok]   English      description
  [ok]   English      command menu
  [ok]   Українська   name
  [ok]   Українська   short description
  [ok]   Українська   description
  [ok]   Українська   command menu

  [ok]   avatar        docs/bot-icon.png
```

You can run it as often as you like. The texts are also published again on every start, so a change to them goes live with the next deploy. They live in `src/findpic/locales/en.json` and `uk.json`, under `bot.profile.*` and `bot.command.*`. The tests fail if one is longer than Telegram allows.

Telegram limits how often a **name** can change. A `[fail] name` line, or `could not set name` in the log, usually means it was changed recently. Nothing is broken.

## 3. Log the token out of the cloud API

**This step is required and easy to miss.** Telegram does not deliver messages to a local Bot API server until the token has been logged out of the cloud one. Run this once, on any machine:

```bash
curl -X POST "https://api.telegram.org/bot<YOUR_TOKEN>/logOut"
```

Expected reply:

```json
{"ok":true,"result":true}
```

If you skip it, the bot seems to start normally and never receives a message. After logging out, you cannot return to the cloud API for 10 minutes.

## 4. Add the secrets to GitHub

In your fork, open **Settings → Secrets and variables → Actions → New repository secret**.

| Secret | Required | Value |
|---|---|---|
| `BOT_TOKEN` | yes | The token from BotFather. |
| `VPS_HOST` | yes | The server's address. |
| `VPS_USER` | yes | The SSH account to deploy as. |
| `VPS_SSH_KEY` | yes | That account's private SSH key. |
| `VPS_APP_DIR` | yes | Where to keep the checkout on the server. The deploy resets this folder every time, so do not edit files in it. |
| `VPS_SSH_PORT` | if not 22 | The SSH port. Kept as a secret because GitHub hides secrets in its logs but prints variables. |
| `VPS_SSH_HOST_KEY` | recommended | Pins the server's host key instead of trusting it on first use. Get it with `ssh-keyscan -p <port> -H <host>`. |
| `ADMIN_USER_IDS` | recommended | Telegram ids that skip the rate limit and the daily quota. [@userinfobot](https://t.me/userinfobot) tells you yours. |
| `ALLOWED_USER_IDS` | no | Makes the bot **private** to these ids. Everyone else is shown their own id. Leave it unset for a public bot. |

Separate several ids with commas.

## 5. Deploy

Push to `main`, or run it by hand from **Actions → Deploy → Run workflow**.

A push is deployed only after the tests pass. The workflow then writes `deploy/.env` from your secrets, rebuilds the image and restarts the bot. It finishes by checking the log for `connected as @your_bot`, because a container can be running without being able to reach Telegram.

Send your bot `/start`, then a photo **as a file**. If a report comes back, you are done.

---

## Settings

Add these under **Settings → Secrets and variables → Actions → Variables**, then deploy. GitHub prints variables in its logs, so put anything private in a secret instead.

| Variable | Default | Meaning |
|---|---|---|
| `DAILY_QUOTA` | `50` | Photos per person per day. `0` removes the limit. |
| `THROTTLE_SECONDS` | `3` | Shortest gap between one person's photos, in seconds. |
| `MAX_FILE_MB` | `64` | Largest accepted file. Up to 2000 with a local Bot API server, 20 without one. |
| `BOT_DEFAULT_LANGUAGE` | `en` | `en` or `uk`. Used when a person's Telegram is in neither language. |
| `LOG_LEVEL` | `INFO` | `DEBUG` can put file identifiers in the log. |
| `ANALYTICS` | `1` | `0` turns the [usage log](../scripts/bot-stats.md) off. |
| `ANALYTICS_RETENTION_DAYS` | `90` | Days before a usage log entry expires. `0` keeps entries forever. |

Every deploy rewrites `deploy/.env`, so change settings in GitHub and not on the server.

## Day-to-day operations

On the server, from the `deploy` folder of your checkout:

```bash
docker compose ps                # is it running?
docker compose logs -f bot       # follow the log
docker compose restart bot       # restart
```

Messages sent while the bot is down are skipped when it starts again.

**See who uses it.** `scripts/bot-stats.py --docker` prints a usage report. See the [statistics guide](../scripts/bot-stats.md).

**Back up the database.** This works while the bot is running:

```bash
docker run --rm -v findpic_findpic-data:/data:ro alpine:3.20 \
    sh -c 'cd /data && tar -cf - findpic-bot.sqlite3*' > findpic-db.tar
```

**Undo a bad deploy.** Revert the commit and push. The previous image is removed after a deploy, so there is nothing on the server to roll back to:

```bash
git revert <commit>
git push origin main
```

**Upgrade the Bot API server or aiogram.** Upgrade the server first. aiogram is capped in `pyproject.toml` because a newer release can require fields that an older server does not send. See [Upgrading aiogram](DEVELOPMENT.md#upgrading-aiogram).

**Go back to the cloud API.** Stop the bot, call `http://127.0.0.1:8081/bot<TOKEN>/close` on the local server, then remove `BOT_API_BASE` and `BOT_API_IS_LOCAL` from `deploy/docker-compose.yml`. Files are then limited to 20 MB.

## Rotating the token

Replace the token at once if it is ever pasted into a chat, committed or caught in a screenshot. Anyone holding it controls the bot and can read every photo sent to it.

```bash
# 1. @BotFather → /revoke → select your bot → copy the new token
# 2. then:
./scripts/rotate-token.sh --deploy
```

The script asks for the token without showing it, and refuses the old one. It updates `deploy/.env` and the GitHub secret, logs the **new** token out of the cloud API, and deploys. Each new token needs its own log-out, which is easy to forget when doing this by hand.

The bot stops working when BotFather issues the new token, and comes back when the deploy finishes.

## Security

The bot opens files sent by strangers, so the container is locked down:

- it runs as an ordinary user with every Linux capability dropped;
- its filesystem is read-only, apart from its data and an in-memory scratch folder;
- exiftool is called without a shell, with a time limit per file;
- text found inside a photo is escaped before it reaches a message, so it cannot add links or lines to a report.

The janitor container does run as root, because it has to delete files owned by the Bot API server. It never opens them, and touches only this bot's folder.

## Troubleshooting

| What you see | What to do |
|---|---|
| **The bot never answers** | Run `docker compose logs bot \| grep "connected as"`. If there is no such line, the token is wrong or the Bot API server cannot be reached. |
| **`connected as` appears, but messages do nothing** | The token is still logged in to the cloud API. Do [step 3](#3-log-the-token-out-of-the-cloud-api), then restart the bot. |
| **The bot restarts over and over, with `ClientDecodeError` in the log** | aiogram is newer than the Bot API server supports. See [Upgrading aiogram](DEVELOPMENT.md#upgrading-aiogram). |
| **Every report is empty** | The pictures are being sent as photos. They have to be sent as **files**. |
| **`PermissionError` for every photo** | The container's user id cannot read the Bot API server's files. It must match the account that has access. |
| **`/var/lib/telegram-bot-api` keeps growing** | Check that the janitor is running: `docker compose ps janitor`. |
| **Deploy fails: `BOT_TOKEN secret is not set`** | Add it in [step 4](#4-add-the-secrets-to-github). |
| **Deploy fails: `connection refused`** | SSH is probably not on port 22. Set `VPS_SSH_PORT`. |
