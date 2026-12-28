<p align="center">
  <img src="docs/logo.svg" alt="findpic" width="520">
</p>

<p align="center">
  <b>Send a photo. Learn what took it, when and where, whether it is an untouched original,<br>and what it gives away about you.</b>
</p>

<p align="center">
  <a href="https://t.me/findpic_bot"><img alt="Open the bot in Telegram" src="https://img.shields.io/badge/Telegram-@findpic__bot-26A5E4?logo=telegram&logoColor=white"></a>
  <a href="https://github.com/vyahello/findpic/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/vyahello/findpic/actions/workflows/ci.yml/badge.svg"></a>
  <img alt="Python" src="https://img.shields.io/badge/python-3.10%2B-3776ab">
  <img alt="exiftool" src="https://img.shields.io/badge/exiftool-13.x-0b7285">
  <img alt="Languages" src="https://img.shields.io/badge/languages-EN%20%C2%B7%20UK-5eead4">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-blue">
</p>

<p align="center">
  <a href="https://t.me/findpic_bot"><b>Open the bot</b></a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="docs/BOT_SETUP.md">Run your own</a> ·
  <a href="docs/CLI.md">Command line</a>
</p>

---

findpic is a Telegram bot, and a command-line tool, that reads a photo's metadata and explains it in plain language. It is built on [`exiftool`](https://exiftool.org/): exiftool extracts the tags, and findpic turns 180 cryptic ones into a page you can act on. Everything is available in **English and Ukrainian**.

## Quick start

1. Open **[@findpic_bot](https://t.me/findpic_bot)** and press **Start**.
2. Send a picture **as a file**, not as a photo.
3. Read the report, then use the buttons under it.

Step 2 decides whether any of this works. Telegram re-compresses ordinary photos and removes their metadata before the bot sees them, so there is nothing left to read.

| Where you are | How to send the original |
|---|---|
| **Android, iPhone** | In the chat with the bot: **paperclip → File**, then pick the photo. |
| **Computer** | Drag the picture into the chat and untick **Compress images**. |
| **"Share" from your gallery** | Does not work. That route cannot send an original. |

**Українською:** відкрийте [@findpic_bot](https://t.me/findpic_bot), натисніть **скріпка → Файл** і оберіть фото. Мову можна змінити кнопкою 🌐 **Мова**.

## What you get

```
🔎 demo.jpg
238.5 KB · JPEG · 4032×3024

✂️ MODIFIED
Edited, cropped or re-saved after capture.

📱 DEVICE
Apple iPhone 15 Pro · iOS 17.5.1
24 mm equiv.

🕓 WHEN
14 July 2024, 19:42:08
Sunday evening

📍 WHERE
Avenue Gustave Eiffel, Paris, Ile-de-France, France
48.858370, 2.294481
Accurate to ±6 m — to the building
38 m above sea level
The camera was pointing west-north-west (291°)
You were standing still
🗺 Open on the map

📸 THE SHOT
12.2 MP · 4032 × 3024 · 4:3
ISO 64 · f/1.78 · 1/120 s · 6.765 mm
Overcast or shade
Flash did not fire

⚠️ WHAT THIS GIVES AWAY
• The exact coordinates of where it was taken
• Identifiers shared by every photo from this device
• Owner's name: Demo Owner
```

The report opens with the one question nothing else on the screen answers: is this the picture that came out of the camera? Everything after that is stated once, as a sentence rather than a tag. `GPSImgDirection 291` becomes *the camera was pointing west-north-west*.

### Buttons under the report

| Button | What it does |
|---|---|
| 🧹 **Send me a clean copy** | Returns the same picture without the metadata that identifies you. Orientation and colour are kept, so it still displays correctly. Shown only when there is something worth removing. |
| 🔍 **Show every raw tag** | Sends every tag exiftool found as a text file, including the ones the report leaves out. |
| 💾 **Backup the metadata** | Sends an `.mie` file holding all the metadata, so removing it can be undone later. |

The buttons work for 24 hours. After that, send the photo again.

### Commands

| Command | Menu button | What it does |
|---|---|---|
| `/start` | | Introduces the bot. |
| `/help` | 📖 How to use | Explains how to send a photo and how to read the report. |
| `/lang` | 🌐 Language | Switches between English and Ukrainian. Your choice is remembered. |
| `/about` | ℹ️ About | Shows the version, and what the bot cannot tell you. |

### Formats and limits

| | |
|---|---|
| **Formats** | JPEG, HEIC, PNG, WebP, AVIF, TIFF, GIF, BMP, and camera raw: DNG, CR2, CR3, NEF, ARW, ORF, RAF, RW2, PEF, SRW |
| **File size** | up to 64 MB |
| **Per day** | 50 photos per person |
| **Pace** | one photo every 3 seconds |

These are the defaults. If you [run your own bot](docs/BOT_SETUP.md), you can change the limits.

## What it looks for

**Device and capture** — make, model, OS version, lens, capture mode (portrait, Live Photo, HDR+), and how long the phone had been switched on. Apple, Samsung, Google, Xiaomi, Canon, Nikon, Sony, GoPro, DJI and more.

**Originality** — editor signatures in `Software`; **JPEG quantization-table fingerprints**, which identify the encoder even when every Exif tag looks pristine; XMP edit history and `DerivedFrom` chains; `ModifyDate` diverging from `DateTimeOriginal`; crop-versus-resize detected by comparing Exif's remembered dimensions against the real ones; the Adobe APP14 marker; progressive encoding a camera would not produce; missing MakerNotes; camera claims too thin to be genuine; and a GPS clock that disagrees with the camera clock.

**Privacy** — coordinates (with accuracy radius, altitude, bearing and speed), written place names, names/emails/copyright, body and lens serial numbers, per-device UUIDs that link your photos to each other, face regions and tagged people, keywords, captions, your time zone, and device uptime. Each with the exact command that removes it.

**Structure** — data appended past the image's end marker, format/extension mismatches, code-like content in metadata fields, right-to-left filename spoofing, double extensions, oversized fields, and decompression-bomb ratios.

**Provenance** — C2PA Content Credentials, IPTC `DigitalSourceType`, AI generator signatures, Stable Diffusion parameter blocks, and messenger/social-platform fingerprints.

## Honest limits

Worth being blunt about, because a tool that overclaims is worse than none:

- **findpic cannot tell you whether an image is AI-generated.** It can tell you when a file *declares* that it is. A stripped AI image and a stripped photograph are identical to anything that only reads metadata.
- **It cannot prove a photo is genuine.** Every tag it reads can be forged with the same exiftool it uses. Consistent metadata means "nothing contradicts itself", not "this is real".
- **It cannot separate "stripped by a platform" from "stripped deliberately".** Both look the same.
- **It does not verify C2PA signatures.** It reports that a manifest exists. Use [`c2patool`](https://github.com/contentauth/c2patool) to check one.
- **It does not detect steganography** and does not pretend to. It flags structural anomalies and points you at a dedicated tool.
- **It never decodes pixels.** Everything comes from headers and metadata, which is what keeps it safe to point at untrusted files.
- **Enum values exiftool decodes** (`Flash`, `Orientation`, `Program`) stay in exiftool's canonical English. findpic translates its own prose, not exiftool's vocabulary.
- **Place names come from OpenStreetMap.** When a photo carries coordinates, they are sent to its Nominatim service to be turned into an address.

## FAQ

**Why does the report say there is no metadata?**
The picture was probably sent as a photo rather than as a file, or it had already been through a messenger or a website that removes metadata. Send the original as a file.

**Can deleted metadata be recovered?**
Not from the picture itself. findpic can often still tell how the file was processed, and sometimes finds the date in the filename. [How that works](docs/CLI.md#when-the-metadata-is-gone).

**Does a clean copy lose quality?**
No. Only the metadata is removed. The picture is not compressed again.

**Does "original" mean the photo is real?**
No. It means nothing in the file contradicts itself. Metadata can be forged, so treat it as evidence and not as proof.

**The bot says I have reached my limit.**
The daily limit is per person. Try again tomorrow.

**Something is broken, or a camera is described wrongly.**
Please [open an issue](https://github.com/vyahello/findpic/issues). Do not attach a private photo: issues are public, and so is everything inside the file.

## Run your own

The bot ships as a container with its own pinned exiftool, and GitHub Actions deploys it to your server once the tests pass. It runs unprivileged on a read-only filesystem, because it parses files that arrive from strangers. You can restrict it to chosen accounts, set quotas, and see [who is using it](scripts/bot-stats.md).

Start with the **[setup guide](docs/BOT_SETUP.md)**.

## Command line

The same analysis runs locally, on one photo or on a whole folder:

```bash
findpic photo.jpg              # full report
findpic album/ -r --summary    # one line per file
findpic photo.jpg --clean      # write a copy without metadata
findpic photo.jpg --json       # for scripts
```

See the **[command-line guide](docs/CLI.md)**.

## Documentation

| Guide | For |
|---|---|
| [Setup and operations](docs/BOT_SETUP.md) | Running your own bot: deployment, settings, upgrades, troubleshooting |
| [Usage statistics](scripts/bot-stats.md) | Seeing who uses your bot |
| [Command line](docs/CLI.md) | Installing and using `findpic` in a terminal |
| [Development](docs/DEVELOPMENT.md) | Tests, code layout, adding a rule or a language |

## Licence

MIT.
