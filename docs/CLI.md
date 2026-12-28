# findpic on the command line

[← Back to the README](../README.md)

Point it at a photo and get a straight answer: what took it, when, where, whether it is an untouched original, and what it gives away about you.

- [Install](#install)
- [Use](#use)
- [What it looks like](#what-it-looks-like)
- [Three verdicts](#three-verdicts-deliberately-separate)
- [When the metadata is gone](#when-the-metadata-is-gone)
- [Safety](#safety)

## Install

Requires Python 3.10+ and exiftool.

```bash
sudo apt install libimage-exiftool-perl     # Debian / Kali / Ubuntu
brew install exiftool                       # macOS

git clone https://github.com/vyahello/findpic && cd findpic
pip install -e .
```

## Use

```bash
findpic photo.jpg                  # full report
findpic photo.jpg --lang uk        # звіт українською
findpic *.jpg --summary            # one line per file
findpic album/ --recursive         # walk a directory
findpic photo.jpg --json           # machine-readable
findpic photo.jpg --json --raw     # …including every raw tag
findpic album/ -r --ndjson         # one object per line, as each file finishes
findpic photo.jpg --quiet          # hide informational findings
findpic photo.jpg --no-geocode     # never touch the network
findpic photo.jpg --clean          # write a metadata-free copy beside it
```

Language is taken from `FINDPIC_LANG`, then your locale, then English. `--lang` overrides.

Exit codes, so it composes in scripts: `0` nothing notable · `1` notable findings ·
`2` error · `130` interrupted.

**`--json` is always a list**, one entry per file you asked for, whether that is one file or
two hundred — so `findpic *.jpg --json | jq '.[].file.name'` does not change behaviour on the
morning the glob happens to match a single file. A file that could not be read appears in the
list too, as `{"file": {"path": …}, "error": …}`, so a consumer can tell *no location* apart
from *never opened*.

Use `--ndjson` for a stream: one compact object per line, flushed as each file finishes, which
is what you want when the directory is large enough that waiting for a closing `]` is the
problem.

In `--json`, `id` is stable across languages and `title`/`detail` follow `--lang`, so scripts
key on the id and humans read the prose. Each verdict carries `reason_ids` alongside `reasons`
for the same reason: the prose is translated, the ids join back to `findings[].id`.

## What it looks like

Real output, unedited. The demo photo is built by **`python scripts/make-demo.py`** — synthetic pixels, Eiffel Tower coordinates, an owner called *Demo Owner*. A privacy tool should not demonstrate itself on somebody's home, and a sample nobody can regenerate is a sample nobody can check.

```console
$ findpic demo.jpg
```
```
╭────────────────────────────────────────────────────────────────────────────────────────╮
│  findpic  ·  demo.jpg                                                                  │
│  JPEG · 238.5 KB · 94 metadata tags                                                    │
╰────────────────────────────────────────────────────────────────────────────────────────╯

  !   Originality      MODIFIED              This file has been edited or re-saved since
                                             it was taken.
  x   Privacy          HIGH EXPOSURE         Sharing this file as-is hands over your
                                             location, device, or identity.
  +   Structure        CLEAN                 The file structure is exactly what a normal
                                             image looks like.

 DEVICE
 Camera         Apple iPhone 15 Pro
 System         iOS 17.5.1
 Lens           iPhone 15 Pro back triple camera 6.765mm f/1.78  (24 mm equivalent)
 Owner          Demo Owner
 Body serial    DEMO-SN-0001

 WHEN
 Taken          2024-07-14 19:42:08 +02:00   (Sunday evening)
 Time zone      UTC+02:00  (from the camera's own offset tag)
 Modified       unchanged since capture
 GPS clock      2024-07-14 17:42:08 UTC
 File saved     2024-07-14 20:42:08 +03:00

 WHERE
 Coordinates    48.858370, 2.294481   ±6 m
 DMS            48°51'30.13"N 2°17'40.13"E
 Place          Avenue Gustave Eiffel, Paris, Ile-de-France, France
 Altitude       38.4 m above sea level
 Facing         291° WNW  (relative to true north)
 Movement       stationary at the moment of capture
 Map            open in OpenStreetMap

 IMAGE
 Dimensions     4032 × 3024   (12.2 MP)
 Exposure       ISO 64 · f/1.78 · 1/120 s · 6.765 mm
 Flash          Off, Did not fire
 Colour         Uncalibrated
 Encoding       Baseline DCT, Huffman coding

 FINDINGS
 Originality
  ! Re-encoded by a general-purpose JPEG library, not by the camera  (low confidence)
    The compression tables belong to libjpeg, which ImageMagick, Pillow, GIMP and most
    website upload pipelines use. It proves the pixels were compressed again after the
    camera wrote them, but it does not say which program did it. Estimated quality
    setting: 92.

  - Claims to be Apple iPhone 15 Pro but the vendor's private data block is gone  (medium
    confidence)
    Cameras write a proprietary block full of internal settings. Almost nothing preserves
    it except the original file, so its absence means the file was re-saved — or the
    camera name was written in by hand.

 Privacy
  x Exact location is embedded: Avenue Gustave Eiffel, Paris, Ile-de-France, France
    Anyone who receives this file can read the coordinates 48.858370, 2.294481 straight
    out of it. The camera rated the fix accurate to about 6 metres. If this is your home,
    your workplace, or anywhere you go regularly, that is now known to every recipient.
    fix: exiftool -gps:all= -xmp:geotag= -o photo.clean.jpg photo.jpg

  ! 2 identifiers that tie this photo to one specific device
    Values like Camera body serial number, Per-image unique ID are stable across photos.
    Anyone holding two of your pictures can prove they came from the same camera, even if
    nothing else matches.
    fix: exiftool -SerialNumber= -ImageUniqueID= -o photo.clean.jpg photo.jpg

  ! The file names a person: Artist: Demo Owner, Camera owner: Demo Owner
    These fields are usually filled in once, in a camera's setup menu or an editor's
    preferences, and then quietly attach to every photo afterwards.
    fix: exiftool -Artist= -OwnerName= -o photo.clean.jpg photo.jpg

  - The location record also includes altitude 38 m, camera bearing 291°
    Beyond the coordinates, the file records which way you were facing and how high you
    were — enough to work out which window, which floor, or which direction you were
    travelling.

  i The time zone you were in is recorded (UTC+02:00)
    Even with coordinates removed, the offset narrows you to a band of the world, and
    across several photos it maps out your travel.
    fix: exiftool -OffsetTime= -OffsetTimeOriginal= -OffsetTimeDigitized= -o
    photo.clean.jpg photo.jpg

    remove all of the above: exiftool -gps:all= -xmp:geotag= -SerialNumber=
    -ImageUniqueID= -Artist= -OwnerName= -OffsetTime= -OffsetTimeOriginal=
    -OffsetTimeDigitized= -o photo.clean.jpg photo.jpg
    Keep a copy of what you are about to delete: findpic photo.jpg --backup

 FILE
 SHA-256        e43e23e337a2194e8b0e217f9a497d3aa97b7ce0a4d41352ca56e59c97bcebda
 MD5            6725f2967f4c8885ec8b91e27c838e76
 MIME           image/jpeg
```

Every finding is a sentence, not a tag dump — and every privacy finding ends with the exact
command that removes that leak: the real filename, shell-quoted, with an output name taken from
the input, naming exactly the tags the finding above it just reported. The block closes with a
single line that does all of them at once, because the individual ones write to the same output
and cannot be run in sequence.

### Українською

`--lang uk` translates the whole report. Shell commands are never translated, because a translated command would not run.

```console
$ findpic demo.jpg --lang uk
```
```
╭────────────────────────────────────────────────────────────────────────────────────────╮
│  findpic  ·  demo.jpg                                                                  │
│  JPEG · 238.5 КБ · 94 теги метаданих                                                   │
╰────────────────────────────────────────────────────────────────────────────────────────╯

  !   Оригінальність   ЗМІНЕНО               Цей файл редагували або перезберігали після
                                             зйомки.
  x   Приватність      СЕРЙОЗНИЙ ВИТІК       Надіславши цей файл як є, ви видаєте, де
                                             були, чим знімали і хто ви.
  +   Структура        ЧИСТО                 Структура файлу саме така, як у звичайного
                                             зображення.

 ПРИСТРІЙ
 Камера         Apple iPhone 15 Pro
 Система        iOS 17.5.1
 Об'єктив       iPhone 15 Pro back triple camera 6.765mm f/1.78  (еквівалент 24 мм)
 Власник        Demo Owner
 Серійний №     DEMO-SN-0001

 КОЛИ
 Знято          2024-07-14 19:42:08 +02:00   (неділя, вечір)
 Часовий пояс   UTC+02:00  (з власного тега камери)
 Змінено        не змінювався після зйомки
 Годинник GPS   2024-07-14 17:42:08 UTC
 Збережено      2024-07-14 20:42:08 +03:00

 ДЕ
 Координати     48.858370, 2.294481   ±6 м
 Градуси        48°51'30.13"N 2°17'40.13"E
 Місце          Avenue Gustave Eiffel, Париж, Іль-де-Франс, Франція
 Висота         38.4 м над рівнем моря
 Напрямок       291° ЗхПнЗх  (відносно істинної півночі)
 Рух            нерухомо в момент зйомки
 Карта          відкрити в OpenStreetMap

 ЗОБРАЖЕННЯ
 Розміри        4032 × 3024   (12.2 Мп)
 Експозиція     ISO 64 · f/1.78 · 1/120 с · 6.765 мм
 Спалах         Off, Did not fire
 Колір          Uncalibrated
 Кодування      Baseline DCT, Huffman coding

 ЗНАХІДКИ
 Оригінальність
  ! Перекодовано універсальною бібліотекою JPEG, а не камерою  (впевненість: низька)
    Таблиці стиснення належать libjpeg — її використовують ImageMagick, Pillow, GIMP і
    майже всі сайти, куди завантажують фото. Це доводить, що пікселі стиснули ще раз після
    того, як їх записала камера, але не вказує, яка саме програма це зробила. Приблизна
    якість стиснення: 92.

  - Заявлено Apple iPhone 15 Pro, але службовий блок виробника зник  (впевненість:
    середня)
    Камери записують службовий блок із внутрішніми налаштуваннями. Майже жодна програма
    його не зберігає, тож якщо блоку немає — файл перезберігали або назву камери вписали
    вручну.

 Приватність
  x У файлі записано точне місце зйомки: Avenue Gustave Eiffel, Париж, Іль-де-Франс,
    Франція
    Координати 48.858370, 2.294481 прочитає з цього файлу будь-хто, кому ви його
    надішлете. Камера оцінила похибку приблизно в 6 м. Якщо це ваш дім, робота чи місце,
    де ви буваєте регулярно, — ви віддаєте цю адресу разом зі знімком.
    як прибрати: exiftool -gps:all= -xmp:geotag= -o photo.clean.jpg photo.jpg
```

Ukrainian plurals decline properly — `1 обличчя`, `2 обличчя`, `5 облич` — because a tool that gets that wrong reads as machine-translated.

### A whole folder at a glance

```console
$ findpic *.jpg --summary
```
```
!x+  demo.jpg                   Apple iPhone 15 Pro  2024-07-14 19:42  Avenue Gustave Eiff
!~+  d2.jpg                     Apple iPhone 15 Pro  2024-07-14 19:42  no location
?++  naked.jpg                  Unknown device       no timestamp      no location
^^^  originality, privacy, structure  →  + good  ~ fair  ! poor  x bad  ? unknown
```

The legend goes to **stderr**, so it explains the glyphs to you and stays out of whatever you pipe the rest into.

## Three verdicts, deliberately separate

Most tools collapse everything into one score. That destroys the information you actually want, because the axes are independent:

| Axis | Question | Bands |
|---|---|---|
| **Originality** | Has this been edited or re-saved since capture? | `ORIGINAL` · `LIKELY ORIGINAL` · `MODIFIED` · `INCONSISTENT` · `UNKNOWN` |
| **Privacy** | What does it give away about you? | `CLEAN` · `LOW` · `MODERATE` · `HIGH EXPOSURE` |
| **Structure** | Is anything hiding in the file? | `CLEAN` · `MINOR ANOMALIES` · `SUSPICIOUS` · `HIGH RISK` |

A holiday photo straight off your phone is a perfect original *and* a serious privacy leak. A scrubbed meme is a privacy non-event *and* completely unverifiable. One number cannot say that.

**`UNKNOWN` is a real answer.** A file with no metadata gets `UNKNOWN` for originality — never "suspicious". Absence of evidence is reported as absence of evidence.

All three are shown in the CLI, where a banner costs three lines of a tall terminal. The bot shows originality alone and folds privacy into **what this gives away** — on a phone, three coloured labels push the actual content below the fold to summarise information the message is about to show anyway.

## When the metadata is gone

A photo that came back from a messenger has had its Exif rebuilt from nothing. No camera, no timestamp, no coordinates — every question findpic normally answers is answered by tags that are not there.

**They cannot be recovered from the file.** findpic checks rather than assumes: it walks the Exif block and marks every byte reachable from the directory graph, and on a properly stripped file the unreferenced remainder is two bytes of zero padding. The GPS pointer is not present-and-zeroed, it is absent from the directory. There is no slack space to carve.

What survives is the compression, because the compression is the picture. The quantization tables, the restart interval and the segment order are chosen by whoever wrote the file and cannot be removed without encoding it again. So findpic reads those instead, and draws the distinction the reader actually cares about:

```
 FINDINGS
 Originality
  - The file was repackaged, but the picture was not compressed again
    The compression tables belong to the device that took the photo, while the wrapper
    around them — a JFIF header, the tables split across several segments and placed
    after the frame — belongs to a general-purpose library. So the compressed picture
    was copied through untouched and only the container was rebuilt. That is what
    removing metadata looks like from the inside. Your image has lost no quality; it has
    lost its tags.

  - The embedded preview was carried through untouched
    The preview and the picture disagree about how a JPEG should be laid out — the
    preview keeps the device's arrangement, the picture around it has the rewriter's. So
    whatever rebuilt this file copied the preview across as an opaque block without
    looking inside it.
```

Two facts come out of the tables with no signature database at all. Whether they **are** the library's — libjpeg and everything built on it scale the two example tables from Annex K of the JPEG standard, so an exact match names the quality outright, and a near miss is reported as no match rather than as "about 92". And whether the first two rows of the luma table repeat, which no scaling of Annex K can produce, so a table where they do was not written by a library.

Where a timestamp genuinely does survive, findpic says so and hands you the command:

```
  - The capture time survives in the filename: 2023:08:13 14:54:35
    ...that came from the same clock as the deleted tag. This is the one piece of what
    was removed that you can genuinely put back.
    put it back: exiftool '-AllDates=2023:08:13 14:54:35' -o
    IMG_20230813_145435.dated.jpg IMG_20230813_145435.jpg
```

`IMG-20230813-WA0002.jpg` gets a date and an explicit "the hour is not known" — the trailing digits are a counter. `IMG_2781.JPG` gets nothing at all, because Apple has never put a date in a filename and a confident guess there would be pure invention.

### Back it up before you need it

Metadata is restorable only if a copy exists. `--backup` writes a sidecar in exiftool's own MIE format:

```bash
findpic photo.jpg --backup                    # writes photo.jpg.mie beside it
findpic stripped.jpg --restore photo.jpg.mie  # writes stripped.restored.jpg
findpic stripped.jpg --restore original.jpg   # any donor that still has its tags
```

### Strip it in one go

`--clean` writes a metadata-free copy beside the original, keeping the container:

```bash
findpic photo.heic --clean                    # writes photo.clean.heic
findpic album/ --recursive --clean --out out/ # each keeps its own name
```

Orientation and the ICC profile are put back afterwards — they decide which way up the picture
goes and what its colours mean, and neither identifies anybody. The original is opened read-only
and is never an output path, an existing target is refused rather than replaced, and the result
is read back before you are told it worked: exiftool cannot delete IFD0 from a TIFF, so on a
`.tif` or a raw file it exits 0 having left the camera's name in place, and `--clean` reports
that as a failure instead of repeating the claim.

Measured on a real iPhone photo: 20 KB of sidecar restores **165 tags of 166**, every value byte-identical, binary MakerNotes included. The one casualty is Apple's `AROT` HDR block, an APP10 segment exiftool can read and cannot write.

Both operations write a new file and neither touches an input. An existing output is refused rather than overwritten — whoever is running this has already lost data once.

> A plain tag dump is **not** a backup. Values are formatted for reading, binary tags are described rather than included, and exiftool reads the result as a list of filenames. findpic's Telegram bot says so on the dump itself and offers the sidecar beside it.

## Safety

The `findpic` command is built to be pointed at files you do not trust.

- **Read-only.** It never writes to, moves, or modifies the images you give it.
- **No shell.** exiftool is invoked with an argv list, never `shell=True`. Paths are resolved to absolute, so a filename starting with `-` cannot become an option and shell metacharacters are inert. There are tests for exactly this.
- **Bounded.** Per-file timeout and a file-size ceiling.
- **No pixel decoding**, so a decompression bomb costs a few seeks.
- **One network call, and only one.** Reverse geocoding sends coordinates to OpenStreetMap's Nominatim, cached and rate-limited to their policy. `--no-geocode` makes the tool completely offline — a test asserts no socket is opened.
