# `bot-stats.py` — who used the bot

[← Back to the README](../README.md)

One script, three ways to reach the bot's database. Which one you want depends
only on **where the database is relative to where you are typing**.

```
on the server        scripts/bot-stats.py --docker
from your laptop     scripts/bot-stats.py --ssh you@server
on a copy            scripts/bot-stats.py --db findpic-bot.sqlite3
```

Everything after that — the filters, the CSV — is identical in all three.

---

## Why `--docker` on the server

Because on the server the database is **not a file you can point at**.

The bot runs in a container, and its `/data` is a Docker *named volume*
(`findpic_findpic-data`). Docker keeps that volume's contents under
`/var/lib/docker/volumes/…`, owned by `root`. So there is no
`findpic-bot.sqlite3` anywhere in your home directory, in `~/findpic`, or
anywhere else a script would think to look.

Run it with no flags on the server and it tells you exactly that:

```console
$ scripts/bot-stats.py
no database found. Pass --db PATH, or --ssh HOST to pull it off the server.
  looked in: /data/findpic-bot.sqlite3, findpic-bot.sqlite3,
             deploy/findpic-bot.sqlite3, ~/.local/share/findpic/findpic-bot.sqlite3
```

`/data/findpic-bot.sqlite3` is the *container's* path. It does not exist on the
host.

`--docker` gets at it the way the volume is meant to be read: a throwaway
container that mounts the volume **read-only** and writes the database to
stdout as a tar.

```
docker run --rm -v findpic_findpic-data:/data:ro alpine:3.20 \
    sh -c 'cd /data && tar -cf - findpic-bot.sqlite3*'
```

Two things that follow from doing it that way:

- **No `sudo`.** Membership of the `docker` group is enough. Reading
  `/var/lib/docker/…` directly would need root.
- **The running bot is not disturbed.** The mount is `:ro`, and the script
  works on the unpacked copy, never the live file. The worst case is catching
  the database mid-write, which SQLite's write-ahead log exists to survive —
  and the `-wal` file is pulled along with it, so recent activity is not lost.

---

## From your laptop: `--ssh`

`--ssh` runs **the same `docker run` command** at the far end, over ssh, and
unpacks the result locally. You do not add `--docker` as well — `--ssh`
already implies it.

```bash
scripts/bot-stats.py --ssh you@server
```

If the server's ssh is not on port 22:

```bash
scripts/bot-stats.py --ssh you@server --ssh-port PORT
```

Set it once instead of typing it every time:

```bash
export FINDPIC_BOT_HOST=you@server
export FINDPIC_BOT_PORT=PORT
scripts/bot-stats.py --all          # picks both up from the environment
```

Requirements at the far end: an ssh account that is **in the `docker` group**,
and `docker` on its `PATH`. Nothing is installed and nothing is written — the
script only reads.

---

## On a copy: `--db`

Once you have a `findpic-bot.sqlite3` on your own disk — from a backup, or
copied off the server — point at it directly. Nothing is needed here but the
Python standard library.

```bash
scripts/bot-stats.py --db findpic-bot.sqlite3
```

With no `--db` and no other flag, these are searched in order:

```
/data/findpic-bot.sqlite3                     (inside the container only)
./findpic-bot.sqlite3
deploy/findpic-bot.sqlite3
~/.local/share/findpic/findpic-bot.sqlite3
```

---

## Python

Standard library only, no dependencies, no virtualenv. On the server the
system `python3` runs it as-is:

```bash
cd ~/findpic
python3 scripts/bot-stats.py --docker
```

On your own machine `scripts/bot-stats.py` works directly (it is executable and has
a `#!/usr/bin/env python3` line). It does **not** need the `findpic` venv —
that is only for the `findpic` command itself.

---

## What you get

The report opens with the **ledger**: one line per photograph, in arrival
order, refusals included. Everything below it summarises those same lines —
so the totals and the ledger can never disagree.

```
scripts/bot-stats.py --docker --photos --limit 0     # the ledger, all of it
scripts/bot-stats.py --docker                        # ledger + summaries
```

The sample below is synthetic, from a seeded database. A report about who uses a
bot should not demonstrate itself on real people's accounts.

```
  4 accounts known · 4 of them active, over the whole history
  92 interactions · 64 pictures sent · 59 analysed · 5 turned away
  26 arrived with no camera in them

WHAT WAS SENT  59 analysed · 5 turned away · 4 shown
  when (UTC)  who          camera            os         sent  type found
  ──────────────────────────────────────────────────────────────────────
  08-27 14:30 John Doe     Google Pixel 8    Android 14 file  JPEG serial edite…
  08-27 18:42 John Doe     —                 —          photo JPEG stripped
  08-27 23:29 John Doe     —                 —          photo JPEG stripped
  08-29 20:53 Sam          · too_big — file over the size limit
  … 60 earlier not shown — --limit 0 for all

WHO
  id          name         username     lang  camera              pics  last
  1002        John Doe     @jdoe        en    Google Pixel 8       22 08-27
  1004        Sam          @lurker      en    —                    17 08-29
  1003        Марко        —            uk    samsung SM-S918B     15 08-26
  1001        Olena K      @olena_k     uk    Apple iPhone 14 P…   10 08-28★
  ★ Telegram Premium · pics counts what they sent, refusals included

DEVICES  (read out of the photos, not from Telegram)
  camera                   pics  os                    who
  Google Pixel 8             14  Android 14 (14)       John Doe (14)
  samsung SM-S918B           10  One UI 6.1 (10)       Марко (10)
  Apple iPhone 14 Pro         9  iOS 17.4.1 (9)        Olena K (9)
  (no camera in the file)    26  stripped before it reached the bot

  how they sent it  as a file 47 · as a photo 12
  file types        JPEG 44 · HEIC 15

WHAT THE PICTURES WERE
  originality       unknown 26 · good 18 · fair 10 · poor 5
  privacy           good 26 · poor 14 · fair 11 · bad 8
  structure         good 59
  most found        platform.stripped 37 · privacy.gps_location 22
  carried           22 with GPS · 11 with a serial · 26 already stripped
  buttons pressed   clean offered on 33 → tags 5 · clean 5 · backup 3
  analysis took     median 1.1 s · slowest 2.4 s
  file size         median 5.4 MB · largest 7.4 MB
  tags per photo    median 122 · most 186

WHERE THE PICTURES WERE TAKEN  (from the photo's own tags)
  countries         US 8 · PL 7 · UA 7
  places            Portland, Oregon 8 · Kraków, Lesser Poland 7 · Lviv, Lviv…
  camera clock      +02:00 19 · -05:00 14
  26 of 59 carried no capture data at all

TURNED AWAY OR BROKEN
  quota            4  hit the daily limit         Марко (2), John Doe (1), Sam …
  too_big          1  file over the size limit    Sam (1)
```

### Two columns that are not what they look like

Telegram tells a bot **nothing** about a device, an operating system, an app
version, an IP address or a location. A bot sees an account — id, name,
username, the language the client asks for, the premium flag — and when each
message arrived. That is the complete list.

So:

- **Device and OS** are read out of the photographs by findpic. That is a claim
  about the *camera*, usually the phone in the sender's hand but not the same
  statement — and blank for anyone whose photos arrived already stripped.
- **Where** has three proxies of different quality, printed in three different
  places on purpose: the language the client asks for; the hours somebody is
  active, which is a guess and is printed with the width of the guess; and the
  country in a photograph's GPS tags, which is a fact about the picture and
  says nothing about where the sender was sitting.

Both are labelled in the report. Neither is a location.

---

## Narrowing it

The window is the last 30 days unless you say otherwise.

```bash
--all                     every record kept, ignoring the window
--days 7                  the last week
--since 2026-08-01        from a date
--until 2026-08-31        to a date, inclusive
--user @someone           one account, by @username or numeric id (repeatable)
--device iphone           cameras matching this text
--os "iOS 17"             OS versions matching this
--with-gps / --no-gps     only photos that carry coordinates, or only those that do not
--failed                  only refusals and failures
--sent-as file            how the picture arrived (file keeps metadata, photo does not)
--min-events 5            skip accounts quieter than this
```

Prefer the numeric id over `@username` for anything you keep: a username can be
given up and taken over, the id cannot.

---

## Getting it out

```bash
--json                    the whole report as JSON
--csv roster.csv          one row per account
--csv-photos photos.csv   one row per picture
--limit 0                 no row cap on any table
--no-color                plain text, for a pipe or a log
```

---

## When it does not work

| What you see | What it means |
|---|---|
| `no database found` | No `--docker`, `--ssh` or `--db`, and nothing at the four searched paths. On the server you want `--docker`. |
| `could not read … permission denied` | The account is not in the `docker` group. `sudo usermod -aG docker "$USER"`, then log out and back in. |
| `check the volume name (docker volume ls) — assumed 'findpic_findpic-data'` | The stack was brought up under a different Compose project name. Find the real one with `docker volume ls` and pass `--volume`. |
| `this database has no usage tables` | The database predates analytics. Redeploy the bot and it creates them on start. |
| `0 accounts` with a database that clearly has data | The default window is 30 days. Add `--all`. |
| ssh asks for a password | Fine, it just needs a working login — but an agent or a key is less tedious. |

---

## What it never does

- Never writes to the bot's database. Both remote paths unpack a copy into a
  temporary directory; the local path copies the file first. The live file is
  never opened.
- Never needs root. The `docker` group is the whole requirement.
- Never installs anything, locally or on the server.
- Never sends anything anywhere. Every byte stays on the machine you ran it on.
