# Developing findpic

[← Back to the README](../README.md)

- [Set up](#development)
- [Adding a rule](#adding-a-rule)
- [Adding a language](#adding-a-language)
- [Changing what the bot says](#changing-what-the-bot-says)
- [Upgrading aiogram](#upgrading-aiogram)
- [Layout](#layout)

## Development

```bash
pip install -e ".[bot,dev]"
pytest                      # full suite
pytest -m "not samples"     # skip tests needing real photos in samples/
```

Fixture images are generated at test time from ImageMagick and exiftool, so no binaries — and no one's real photographs — live in the repository.

The samples in these guides are built the same way:

```bash
python scripts/make-demo.py demo.jpg
findpic demo.jpg
```

Regenerate them after touching a renderer. Every stale line in this file got there by someone changing a renderer and having no way to notice.

### Adding a rule

A rule produces facts, never sentences:

```python
@rule("my_check", Category.PRIVACY)
def my_check(context: Context) -> Iterable[Finding]:
    if not context.meta.has("Some:Tag"):
        return
    yield Finding(
        id="privacy.my_check",
        category=Category.PRIVACY,
        severity=Severity.WARNING,
        confidence=Confidence.HIGH,
        params={"value": context.meta.str("Some:Tag")},
        weight=15,
        **_fix(context, ("-Some:Tag=",)),
    )
```

Then add `finding.privacy.my_check.title` and `.detail` to `locales/en.json` and `locales/uk.json`. The test suite fails if a key exists in one catalogue and not the other, so a half-translated release cannot ship.

A rule that raises is caught and reported as a findpic bug — it never costs you the rest of the report.

### Adding a language

Copy `src/findpic/locales/en.json`, translate the values, and add a plural rule to `PLURAL_RULES` in `i18n.py` if the language needs more than two forms. Nothing else changes.

### Changing what the bot says

Every sentence lives in `src/findpic/locales/`, in both languages. The bot's public name, descriptions and command menu are there too, under `bot.profile.*` and `bot.command.*`. Preview them without contacting Telegram:

```bash
python -m findpic.bot --setup --dry-run
```

### Upgrading aiogram

`pyproject.toml` caps aiogram on purpose. A newer release can require fields that an older Bot API server never sends, and the bot then crashes on its first call. The test suite does not talk to a real server, so it cannot catch this. Upgrade the Bot API server first, then raise the cap, and check that the log says `connected as @your_bot` after deploying.

## Layout

```
src/findpic/
  exif.py          hardened exiftool subprocess wrapper
  container.py     JPEG/PNG structure walker (finds appended data)
  geocode.py       Nominatim reverse geocoding, cached and rate-limited
  i18n.py          catalogue loading, plural rules, translated units
  interpret.py     raw measurements  →  sentences (bearing, speed, light, distance)
  jpegprint.py     compression structure  →  which encoder wrote this
  recover.py       capture times that outlived the tags (filenames)
  restore.py       metadata backup and restore (the only code that writes)
  locales/         en.json, uk.json
  models.py        Report, Finding, Verdict — the only thing renderers see
  tables.py        editors, AI generators, filename patterns, encoder digests
  analysis/
    extract.py     raw tags  →  structured fields
    registry.py    the @rule decorator
    rules_*.py     authenticity, privacy, structure, ai, platform, recovery
    verdict.py     the three-axis scoring model
  render/
    terminal.py    the rich report
  bot/
    filenames.py   what a stranger called their file, made safe to be a path
    handlers.py    commands, buttons, media routing
    format.py      the report as a Telegram message
    keyboards.py   reply and inline keyboards, callback factories
    middlewares.py language, usage record, allowlist, rate limit
    service.py     fetches a file and runs the analysis
    setup.py       publishes name, descriptions, menu and avatar
    storage.py     the bot's SQLite database
scripts/
  bot-stats.py     who used the bot — stdlib only, runs anywhere
  make-demo.py     rebuilds the sample photo used in the docs
  rotate-token.sh  replaces the bot token everywhere it is stored
```
