# Code: draw the green-screen telops

Draws the telop cards as green-screen images, and writes the video and subtitle files. This file holds the complete Python source, in one code block. The plugin has no script files: when the skill needs this program, Claude saves the code below to a file in its own working folder and runs that saved copy.

1. Save everything inside the code block, unchanged, as `render_greenback.py` in the working folder. Copy the block out of this file with a file operation instead of typing it again, so nothing changes on the way. The saved file has 968 lines.
2. Run the saved copy with Python 3 and the values described in `references/render-greenback-guide.md`.
3. Save it once per chat and use the same copy again after that.

The code uses only the Python standard library and ffmpeg. It downloads nothing and sends nothing anywhere.

```python
"""Export telop cards as green-screen images (one image per card) and/or an SRT file.

Part of the Minimum Video Edit plugin (skill: make-greenback-telops).

Input is a JSON file with the image size, one style per telop role, and the
cards. The --example option writes a sample of it that shows the layout. The
other options are --out, --video, --srt, --ass, --layers, --split-by and
--srt-only; each is explained in the help text of the parser below.

For each card it draws the text with ffmpeg on a plain green background and
saves one numbered image per card, plus cards.csv (number, role, times,
text, file). With --video it also joins the cards into one green-screen video
that follows each card's start and end time.

With --srt it writes one SRT file when no telops overlap in time. When telops
of different roles overlap (a speaker's talk and a reading shown in another
font, for example), it splits the overlapping role into its own SRT file
(telops_<role>.srt) and keeps the rest in the main file, so no file has
subtitles that overlap and each can be opened and edited on its own in an
editing app. It prints which roles were split and why. With --ass it writes
one ASS subtitle file that keeps each role as its own style (font, size,
colors, outline, position) and each group as its own layer number.

A card may name its "speaker". --split-by chooses how SRT files, ASS layers
and --layers folders are grouped: auto (the default) splits only where telops
overlap, as above, and also separates speakers of the same role whose cards
overlap; role gives every role its own file; speaker gives every speaker its
own file (cards with no speaker are grouped by role); style gives every telop
look (font, weight and text color) its own file, with roles that look the
same kept together. role, speaker and style split even with no overlaps. --srt-only writes just the subtitle files and needs neither
ffmpeg nor a font. With --layers it also writes one image layer per role in
layers/<role>/ (that role's images, its own video with --video, and its own
SRT file with --srt).

Emoji are drawn in the images when a color emoji font (Noto Color Emoji) is
installed: the emoji's own color picture is taken from the font and placed in
the line. An emoji that cannot be drawn that way is left out of the image
(not swapped for a look-alike, which could not be fixed later in the editing
app). The SRT and ASS files keep every emoji as text.

It uses only the Python standard library and ffmpeg (with its drawtext and
overlay filters). It reads only the JSON file it is given and the installed
fonts, writes only into the output folder, downloads nothing, and sends
nothing anywhere. If the cards contain Japanese and no Japanese font is
installed, it stops and says so.
"""

import argparse
import csv
import json
import os
import re
import shutil
import struct
import subprocess
import sys
import tempfile
import unicodedata

EXAMPLE = {
    "size": [1920, 1080],
    "background": "#00FF00",
    "styles": {
        "opening": {"font": "Noto Sans CJK JP", "weight": "Bold", "size": 44,
                    "color": "#FFFFFF", "border_color": "#141414", "border": 4,
                    "anchor": "top", "x": 960, "y": 34, "align": "center",
                    "line_spacing": 1.3, "max_width": 1700},
        "talk": {"font": "Noto Sans CJK JP", "weight": "Bold", "size": 52,
                 "color": "#FFFFFF", "border_color": "#141414", "border": 4,
                 "anchor": "bottom", "x": 560, "y": 1046, "align": "center",
                 "line_spacing": 1.3, "max_width": 1080},
        "reading": {"font": "Noto Sans CJK JP", "weight": "Black", "size": 50,
                    "color": "#523420", "border_color": "#FFFFFF", "border": 5,
                    "anchor": "middle", "x": 400, "y": 656, "align": "center",
                    "line_spacing": 1.45, "max_width": 700}
    },
    "cards": [
        {"role": "opening", "start": 0.5, "end": 5.0,
         "text": "Thank you for watching."},
        {"role": "talk", "speaker": "A", "start": 72.0, "end": 79.0,
         "text": "Today I'm coloring\na small garden. 🌸"},
        {"role": "reading", "start": 270.0, "end": 275.5,
         "text": "【Seeing what you see】"}
    ]
}

ANCHORS = ("top", "middle", "bottom")
ALIGNS = ("left", "center", "right")
IMAGE_FORMAT = "png"  # the format of every image this program writes

def fail(message):
    print("ERROR: " + message, file=sys.stderr)
    sys.exit(1)


def run(cmd):
    result = subprocess.run(cmd, capture_output=True, text=True, errors="replace")
    return result.returncode, result.stdout, result.stderr


def has_japanese(text):
    return any(unicodedata.name(ch, "").startswith(("CJK", "HIRAGANA", "KATAKANA"))
               or "\u3000" <= ch <= "\u30ff" or "\uff00" <= ch <= "\uffef"
               for ch in text)


def is_emoji_base(ch):
    code = ord(ch)
    return (0x1F000 <= code <= 0x1FAFF or 0x2600 <= code <= 0x27BF
            or 0x2B00 <= code <= 0x2BFF or code in (0x203C, 0x2049, 0x2934, 0x2935))


def is_emoji_part(ch):
    """A mark that belongs to the emoji before it (variation, skin tone, joiner)."""
    code = ord(ch)
    return code in (0xFE0E, 0xFE0F, 0x200D, 0x20E3) or 0x1F3FB <= code <= 0x1F3FF


class Font:
    """Reads what the script needs from a TrueType/OpenType font file.

    It reads the character map, the advance widths, and, in a color emoji font,
    the PNG picture of each emoji (CBDT/CBLC tables). It never changes the file.
    For a font collection it reads face 0, the face ffmpeg uses.
    """

    def __init__(self, path):
        with open(path, "rb") as f:
            self.data = f.read()
        base = 0
        if self.data[:4] == b"ttcf":
            base = struct.unpack(">I", self.data[12:16])[0]
        count = struct.unpack(">H", self.data[base + 4:base + 6])[0]
        self.tables = {}
        for i in range(count):
            tag, _, offset, length = struct.unpack(
                ">4sIII", self.data[base + 12 + 16 * i:base + 28 + 16 * i])
            self.tables[tag.decode("latin-1")] = (offset, length)
        self.cmap = self._read_cmap()
        self.units = self._u16(self.tables["head"][0] + 18) if "head" in self.tables else 1000
        self.advances = self._read_advances()
        self.bitmaps = self._read_bitmap_index() if "CBLC" in self.tables else {}

    def _u16(self, at):
        return struct.unpack(">H", self.data[at:at + 2])[0]

    def _u32(self, at):
        return struct.unpack(">I", self.data[at:at + 4])[0]

    def _read_cmap(self):
        if "cmap" not in self.tables:
            return {}
        start = self.tables["cmap"][0]
        best = {}
        for i in range(self._u16(start + 2)):
            platform, encoding, offset = struct.unpack(
                ">HHI", self.data[start + 4 + 8 * i:start + 12 + 8 * i])
            if platform not in (0, 3):
                continue
            sub = start + offset
            fmt = self._u16(sub)
            if fmt == 12 and 12 not in best:
                best[12] = sub
            elif fmt == 4 and 4 not in best:
                best[4] = sub
        result = {}
        if 4 in best:
            sub = best[4]
            segs = self._u16(sub + 6) // 2
            ends = sub + 14
            starts = ends + 2 * segs + 2
            deltas = starts + 2 * segs
            ranges = deltas + 2 * segs
            for s in range(segs):
                end, first = self._u16(ends + 2 * s), self._u16(starts + 2 * s)
                delta, range_offset = self._u16(deltas + 2 * s), self._u16(ranges + 2 * s)
                for code in range(first, end + 1):
                    if code == 0xFFFF:
                        continue
                    if range_offset == 0:
                        glyph = (code + delta) & 0xFFFF
                    else:
                        at = ranges + 2 * s + range_offset + 2 * (code - first)
                        glyph = self._u16(at)
                        if glyph:
                            glyph = (glyph + delta) & 0xFFFF
                    if glyph:
                        result[code] = glyph
        if 12 in best:
            sub = best[12]
            for g in range(self._u32(sub + 12)):
                first, last, glyph = struct.unpack(
                    ">III", self.data[sub + 16 + 12 * g:sub + 28 + 12 * g])
                for code in range(first, last + 1):
                    result[code] = glyph + code - first
        return result

    def _read_advances(self):
        if "hhea" not in self.tables or "hmtx" not in self.tables:
            return []
        count = self._u16(self.tables["hhea"][0] + 34)
        start = self.tables["hmtx"][0]
        return [self._u16(start + 4 * i) for i in range(count)]

    def has(self, ch):
        return ord(ch) in self.cmap

    def width(self, text, size):
        """Width of the text in pixels at this font size."""
        total = 0
        for ch in text:
            glyph = self.cmap.get(ord(ch), 0)
            if self.advances:
                total += self.advances[min(glyph, len(self.advances) - 1)]
            else:
                total += self.units
        return total * size / float(self.units)

    def _read_bitmap_index(self):
        """Map glyph number to (image format, offset in CBDT) for the largest size."""
        start = self.tables["CBLC"][0]
        best, best_ppem = None, -1
        for i in range(self._u32(start + 4)):
            record = start + 8 + 48 * i
            if self.data[record + 45] > best_ppem:
                best, best_ppem = record, self.data[record + 45]
        if best is None:
            return {}
        array = start + self._u32(best)
        found = {}
        for i in range(self._u32(best + 8)):
            first, last, extra = struct.unpack(">HHI", self.data[array + 8 * i:array + 8 * i + 8])
            sub = array + extra
            index_format, image_format, image_offset = struct.unpack(
                ">HHI", self.data[sub:sub + 8])
            if index_format == 1:
                for g in range(first, last + 1):
                    found[g] = (image_format, image_offset + self._u32(sub + 8 + 4 * (g - first)))
            elif index_format == 3:
                for g in range(first, last + 1):
                    found[g] = (image_format, image_offset + self._u16(sub + 8 + 2 * (g - first)))
            elif index_format == 2:
                size = self._u32(sub + 8)
                for g in range(first, last + 1):
                    found[g] = (image_format, image_offset + size * (g - first))
            elif index_format == 4:
                for n in range(self._u32(sub + 8)):
                    g, offset = struct.unpack(">HH", self.data[sub + 12 + 4 * n:sub + 16 + 4 * n])
                    found[g] = (image_format, image_offset + offset)
            elif index_format == 5:
                size = self._u32(sub + 8)
                count = self._u32(sub + 20)
                for n in range(count):
                    found[self._u16(sub + 24 + 2 * n)] = (image_format, image_offset + size * n)
        return found

    def emoji_png(self, ch):
        """Return the PNG bytes of an emoji picture, or None if there is none."""
        glyph = self.cmap.get(ord(ch))
        if glyph is None or glyph not in self.bitmaps:
            return None
        image_format, offset = self.bitmaps[glyph]
        at = self.tables["CBDT"][0] + offset
        skip = {17: 5, 18: 8, 19: 0}.get(image_format)
        if skip is None:
            return None
        length = self._u32(at + skip)
        png = self.data[at + skip + 4:at + skip + 4 + length]
        return png if png[:8] == b"\x89PNG\r\n\x1a\n" else None


def find_font(family, weight, need_japanese):
    """Return a font file for the family and weight, using fontconfig.

    Notes: for the Noto Sans CJK font collections, face 0 is the Japanese one, which is
    the face ffmpeg uses.
    """
    if not shutil.which("fc-match"):
        fail("fc-match (fontconfig) was not found, so no font can be chosen.")
    pattern = "%s:style=%s" % (family, weight) if weight else family
    if need_japanese:
        pattern += ":lang=ja"
    code, out, _ = run(["fc-match", "-f", "%{file}|%{lang}", pattern])
    path, _, langs = out.partition("|")
    if code != 0 or not os.path.isfile(path):
        fail("no font was found for '%s'." % pattern)
    if need_japanese:
        _, ja_fonts, _ = run(["fc-list", ":lang=ja", "file"])
        if not ja_fonts.strip() or "ja" not in langs.split("|"):
            fail("the cards contain Japanese, but no Japanese font is installed "
                 "in this environment. Telops cannot be drawn.")
    return path


def find_color_emoji_font():
    """Return a Font for an installed color emoji font with pictures, or None."""
    if not shutil.which("fc-list"):
        return None
    _, out, _ = run(["fc-list", ":color=true", "file"])
    paths = [line.split(":")[0].strip() for line in out.splitlines() if line.strip()]
    paths.sort(key=lambda p: "emoji" not in p.lower())
    for path in paths:
        try:
            font = Font(path)
        except (OSError, KeyError, struct.error, IndexError):
            continue
        if font.bitmaps:
            return font
    return None


def load_font(path):
    try:
        return Font(path)
    except (OSError, KeyError, struct.error, IndexError):
        return None


def text_width(line, size):
    """Rough width in pixels: full-width characters 1 em, others about 0.55 em."""
    width = 0.0
    for ch in line:
        width += size if unicodedata.east_asian_width(ch) in "WF" else size * 0.55
    return width


def color(value):
    value = value.strip()
    if not re.fullmatch(r"#[0-9A-Fa-f]{6}", value):
        fail("colors must look like #RRGGBB, got: %s" % value)
    return "0x" + value[1:]


def escape_path(path):
    """Escape a file path for use inside an ffmpeg filter."""
    return path.replace("\\", "/").replace(":", "\\:").replace("'", "\\'")


def split_segments(line, text_font):
    """Split a line into ("text", str) and ("emoji", base character) parts.

    A symbol such as ★ or ♪ that the text font can draw, written without the
    emoji mark (U+FE0F), stays in the text.
    """
    parts = []
    i = 0
    while i < len(line):
        ch = line[i]
        nxt = line[i + 1] if i + 1 < len(line) else ""
        if (is_emoji_base(ch) and ord(ch) < 0x1F000 and nxt != "\uFE0F"
                and text_font is not None and text_font.has(ch)):
            parts.append(("text", ch))
            i += 1
            continue
        if is_emoji_base(ch):
            j = i + 1
            while j < len(line):
                if is_emoji_part(line[j]):
                    j += 1
                elif line[j - 1] == "\u200D" and is_emoji_base(line[j]):
                    j += 1
                elif (j == i + 1 and 0x1F1E6 <= ord(ch) <= 0x1F1FF
                      and 0x1F1E6 <= ord(line[j]) <= 0x1F1FF):
                    j += 1
                else:
                    break
            if 0x1F1E6 <= ord(ch) <= 0x1F1FF:
                ch = "\U0001F38C"  # a country flag: drawn as crossed flags
            parts.append(("emoji", ch))
            i = j
            continue
        if is_emoji_part(ch):
            i += 1
            continue
        parts.append(("text", ch))
        i += 1
    merged = []
    for kind, value in parts:
        if kind == "text" and merged and merged[-1][0] == "text":
            merged[-1] = ("text", merged[-1][1] + value)
        else:
            merged.append((kind, value))
    return merged


class Card:
    """Collects the ffmpeg filters and emoji pictures for one card image."""

    def __init__(self, tmp, number):
        self.tmp, self.number = tmp, number
        self.text_filters = []
        self.pictures = []  # (png path, size, x, y)
        self.files = 0

    def text_file(self, text):
        path = os.path.join(self.tmp, "c%03d_%d.txt" % (self.number, self.files))
        self.files += 1
        with open(path, "w", encoding="utf-8") as f:
            f.write(text)
        return path

    def picture_file(self, png):
        path = os.path.join(self.tmp, "c%03d_%d.%s" % (self.number, self.files, IMAGE_FORMAT))
        self.files += 1
        with open(path, "wb") as f:
            f.write(png)
        return path


def drawtext(card, text, style, font_file, x_expr, y):
    options = [
        "fontfile='%s'" % escape_path(font_file),
        "textfile='%s'" % escape_path(card.text_file(text)),
        "fontsize=%d" % int(style["size"]),
        "fontcolor=%s" % color(style.get("color", "#FFFFFF")),
        "x=%s" % x_expr,
        "y=%g" % y,
        "y_align=font",
    ]
    border = int(style.get("border", 0))
    if border:
        options += ["borderw=%d" % border,
                    "bordercolor=%s" % color(style.get("border_color", "#000000"))]
    if style.get("shadow"):
        options += ["shadowx=%d" % int(style["shadow"]),
                    "shadowy=%d" % int(style["shadow"]),
                    "shadowcolor=%s@0.6" % color(style.get("shadow_color", "#000000"))]
    card.text_filters.append("drawtext=" + ":".join(options))


def draw_card(card, lines, style, font_file, text_font, emoji_font, height, notes):
    """Lay out the lines of one card, with emoji drawn in place.

    An emoji whose own color picture can be drawn is placed in the line. Any
    other emoji is left out of the image, because a stand-in could not be fixed
    later in the editing app; the subtitle files keep it as text.
    """
    size = int(style["size"])
    step = size * float(style.get("line_spacing", 1.3))
    block = size + step * (len(lines) - 1)
    anchor = style.get("anchor", "bottom")
    y0 = float(style["y"])
    top = {"top": y0, "middle": y0 - block / 2, "bottom": y0 - block}[anchor]
    x = float(style["x"])
    align = style.get("align", "center")
    widths = []
    for i, line in enumerate(lines):
        y = top + i * step
        segments = split_segments(line, text_font)
        pics = {}
        if emoji_font is not None and text_font is not None:
            for kind, value in segments:
                if kind == "emoji" and value not in pics:
                    pics[value] = emoji_font.emoji_png(value)
        kept = []
        for kind, value in segments:
            if kind == "emoji" and not pics.get(value):
                notes.add("left out %s (its picture cannot be drawn here)" % value)
                continue
            if kind == "text" and kept and kept[-1][0] == "text":
                kept[-1] = ("text", kept[-1][1] + value)
            else:
                kept.append((kind, value))
        if any(kind == "emoji" for kind, _ in kept):
            # Color emoji: place each text part and each picture by measured width.
            emoji_size = int(round(size * 1.05))
            gap = size * 0.08
            parts = []
            for kind, value in kept:
                w = text_font.width(value, size) if kind == "text" else emoji_size + 2 * gap
                parts.append((kind, value, w))
            total = sum(w for _, _, w in parts)
            left = {"left": x, "center": x - total / 2, "right": x - total}[align]
            for kind, value, w in parts:
                if kind == "text":
                    if value.strip():
                        drawtext(card, value, style, font_file, "%g" % left, y)
                else:
                    path = card.picture_file(pics[value])
                    card.pictures.append((path, emoji_size, left + gap,
                                          y + (size - emoji_size) / 2.0 + size * 0.06))
                left += w
            widths.append(total)
            continue
        text = re.sub(r"  +", " ", "".join(value for _, value in kept)).strip()
        if not text:
            widths.append(0)
            continue
        x_expr = {"left": "%g" % x, "center": "%g-text_w/2" % x,
                  "right": "%g-text_w" % x}[align]
        drawtext(card, text, style, font_file, x_expr, y)
        widths.append(text_font.width(text, size) if text_font else text_width(text, size))
    if top < 0 or top + block > height:
        print("  warning: card %d goes past the top or bottom of the image" % card.number)
    return widths


def render_card(card, background, width, height, out_path):
    """Run ffmpeg once to draw the card's text and place its emoji pictures."""
    cmd = ["ffmpeg", "-hide_banner", "-loglevel", "error", "-y", "-f", "lavfi",
           "-i", "color=c=%s:s=%dx%d" % (background, width, height)]
    for path, _, _, _ in card.pictures:
        cmd += ["-i", path]
    chain = ",".join(card.text_filters) or "null"
    graph = ["[0:v]%s[t0]" % chain]
    for n, (_, size, px, py) in enumerate(card.pictures, start=1):
        graph.append("[%d:v]format=rgba,scale=%d:%d:flags=lanczos[e%d]" % (n, size, size, n))
        graph.append("[t%d][e%d]overlay=x=%d:y=%d:format=auto[t%d]"
                     % (n - 1, n, int(round(px)), int(round(py)), n))
    cmd += ["-filter_complex", ";".join(graph), "-map", "[t%d]" % len(card.pictures),
            "-frames:v", "1", "-pix_fmt", "rgb24", out_path]
    return run(cmd)


def load_cards(path):
    try:
        with open(path, encoding="utf-8") as f:
            data = json.load(f)
    except (OSError, ValueError) as error:
        fail("could not read %s: %s" % (path, error))
    for key in ("size", "styles", "cards"):
        if key not in data:
            fail("the JSON file has no '%s'. Run with --example to see the layout." % key)
    for name, style in data["styles"].items():
        for key in ("size", "x", "y"):
            if key not in style:
                fail("style '%s' has no '%s'." % (name, key))
        if style.get("anchor", "bottom") not in ANCHORS:
            fail("style '%s': anchor must be one of %s." % (name, ", ".join(ANCHORS)))
        if style.get("align", "center") not in ALIGNS:
            fail("style '%s': align must be one of %s." % (name, ", ".join(ALIGNS)))
    for i, card in enumerate(data["cards"], start=1):
        if card.get("role") not in data["styles"]:
            fail("card %d uses role '%s', which has no style." % (i, card.get("role")))
        if not str(card.get("text", "")).strip():
            fail("card %d has no text." % i)
        if "speaker" in card and not isinstance(card["speaker"], (str, int)):
            fail("card %d: speaker must be a name, such as \"A\"." % i)
    return data


def layer_name(role):
    """A safe folder and file name for a telop role."""
    name = re.sub(r"[^\w\-]+", "_", str(role)).strip("_")
    return name or "role"


def roles_in_order(cards):
    roles = []
    for card in cards:
        if card["role"] not in roles:
            roles.append(card["role"])
    return roles


def srt_time(seconds):
    """Format seconds as an SRT time stamp, HH:MM:SS,mmm."""
    millis = int(round(float(seconds) * 1000))
    hours, rest = divmod(millis, 3600000)
    minutes, rest = divmod(rest, 60000)
    secs, millis = divmod(rest, 1000)
    return "%02d:%02d:%02d,%03d" % (hours, minutes, secs, millis)


def write_srt(cards, srt_path, numbers=None):
    """Write the cards as an SRT subtitle file, in order of start time.

    Line breaks and the ／ mark become line breaks in the subtitle. Emoji are
    kept, because an SRT file is plain text. numbers gives each card's number
    in the full list, for messages.
    """
    entries = []
    for i, card in enumerate(cards):
        number = numbers[i] if numbers else i + 1
        start, end = card.get("start"), card.get("end")
        if start is None or end is None:
            fail("--srt needs a start and end time on every card (card %d has none)." % number)
        start, end = float(start), float(end)
        if end <= start:
            fail("card %d ends before it starts (%g to %g)." % (number, start, end))
        text = str(card["text"]).replace("／", "\n")
        lines = [line.strip() for line in text.split("\n") if line.strip()]
        entries.append((start, end, number, lines))
    entries.sort(key=lambda entry: (entry[0], entry[2]))
    for previous, current in zip(entries, entries[1:]):
        if current[0] < previous[1]:
            print("  note: card %d starts before card %d ends; most editors show both "
                  "at once." % (current[2], previous[2]))
    with open(srt_path, "w", encoding="utf-8", newline="\n") as f:
        for index, (start, end, _, lines) in enumerate(entries, start=1):
            f.write("%d\n%s --> %s\n%s\n\n"
                    % (index, srt_time(start), srt_time(end), "\n".join(lines)))
    return len(entries)


def ass_time(seconds):
    """Format seconds as an ASS time stamp, H:MM:SS.cc."""
    centis = int(round(float(seconds) * 100))
    hours, rest = divmod(centis, 360000)
    minutes, rest = divmod(rest, 6000)
    secs, centis = divmod(rest, 100)
    return "%d:%02d:%02d.%02d" % (hours, minutes, secs, centis)


def ass_color(value, alpha=0):
    """#RRGGBB to the ASS form &HAABBGGRR."""
    value = color(value)[2:]
    return "&H%02X%s%s%s" % (alpha, value[4:6], value[2:4], value[0:2])


def ass_text(text):
    """Card text to an ASS line: ／ and line breaks become \\N; braces and
    backslashes are swapped for full-width marks so they stay plain text."""
    text = str(text).replace("\\", "＼").replace("{", "｛").replace("}", "｝")
    text = text.replace("／", "\n")
    return "\\N".join(line.strip() for line in text.split("\n") if line.strip())


def write_ass(data, ass_path, keys):
    """Write one ASS file: one style per telop role, one layer number per group.

    The Name (actor) field holds the card's speaker, or its role when it has none.
    """
    width, height = (int(v) for v in data["size"])
    roles = roles_in_order(data["cards"])
    out = ["[Script Info]", "; Made by Minimum Video Edit (render_greenback.py)",
           "ScriptType: v4.00+", "PlayResX: %d" % width, "PlayResY: %d" % height,
           "WrapStyle: 2", "ScaledBorderAndShadow: yes", "",
           "[V4+ Styles]",
           "Format: Name, Fontname, Fontsize, PrimaryColour, SecondaryColour, "
           "OutlineColour, BackColour, Bold, Italic, Underline, StrikeOut, ScaleX, "
           "ScaleY, Spacing, Angle, BorderStyle, Outline, Shadow, Alignment, MarginL, "
           "MarginR, MarginV, Encoding"]
    numpad = {("bottom", "left"): 1, ("bottom", "center"): 2, ("bottom", "right"): 3,
              ("middle", "left"): 4, ("middle", "center"): 5, ("middle", "right"): 6,
              ("top", "left"): 7, ("top", "center"): 8, ("top", "right"): 9}
    alignment = {}
    for role in roles:
        style = data["styles"][role]
        bold = -1 if str(style.get("weight", "")).lower() in (
            "bold", "black", "heavy", "extrabold", "semibold") else 0
        alignment[role] = numpad[(style.get("anchor", "bottom"), style.get("align", "center"))]
        out.append("Style: %s,%s,%d,%s,%s,%s,%s,%d,0,0,0,100,100,0,0,1,%d,%d,%d,0,0,0,1" % (
            layer_name(role), style.get("font", "Noto Sans CJK JP"), int(style["size"]),
            ass_color(style.get("color", "#FFFFFF")), ass_color(style.get("color", "#FFFFFF")),
            ass_color(style.get("border_color", "#000000")),
            ass_color(style.get("shadow_color", "#000000"), 0x66), bold,
            int(style.get("border", 0)), int(style.get("shadow", 0)), alignment[role]))
    out += ["", "[Events]",
            "Format: Layer, Start, End, Style, Name, MarginL, MarginR, MarginV, Effect, Text"]
    groups = keys_in_order(keys)
    events = []
    for number, card in enumerate(data["cards"], start=1):
        start, end = card.get("start"), card.get("end")
        if start is None or end is None:
            fail("--ass needs a start and end time on every card (card %d has none)." % number)
        role = card["role"]
        style = data["styles"][role]
        events.append((float(start), number, "Dialogue: %d,%s,%s,%s,%s,0,0,0,,{\\an%d\\pos(%d,%d)}%s" % (
            groups.index(keys[number - 1]), ass_time(start), ass_time(end), layer_name(role),
            str(card.get("speaker") or role).replace(",", "，"),
            alignment[role], int(round(float(style["x"]))), int(round(float(style["y"]))),
            ass_text(card["text"]))))
    out += [line for _, _, line in sorted(events)]
    with open(ass_path, "w", encoding="utf-8-sig", newline="\n") as f:
        f.write("\n".join(out) + "\n")
    return len(events), len(groups)


def overlapping(a, b):
    """True when two cards are on screen at the same time."""
    return float(a["start"]) < float(b["end"]) and float(b["start"]) < float(a["end"])


def style_groups(styles, cards):
    """Name each role by the roles that share its look (font, weight, color).

    Roles drawn in the same font, weight and text color form one group, named
    after its roles joined with "-" (for example "opening-talk")."""
    def look(role):
        s = styles[role]
        return (str(s.get("font", "Noto Sans CJK JP")).lower(),
                str(s.get("weight", "")).lower(), str(s.get("color", "#FFFFFF")).upper())
    roles = roles_in_order(cards)
    names = {}
    for role in roles:
        same = [r for r in roles if look(r) == look(role)]
        names[role] = "-".join(str(r) for r in same)
    return names


def group_keys(cards, mode, styles=None):
    """Return the group name of each card for the chosen --split-by mode."""
    if mode == "style":
        names = style_groups(styles, cards)
        return [names[c["role"]] for c in cards]
    if mode == "speaker":
        return [str(c.get("speaker") or c["role"]) for c in cards]
    if mode == "role":
        return [str(c["role"]) for c in cards]
    # auto: by role, but a role whose cards overlap each other with different
    # speakers is separated by speaker.
    by_speaker = set()
    for i, a in enumerate(cards):
        for b in cards[i + 1:]:
            if (a["role"] == b["role"] and a.get("speaker") and b.get("speaker")
                    and a.get("speaker") != b.get("speaker") and overlapping(a, b)):
                by_speaker.add(a["role"])
    return ["%s_%s" % (c["role"], c["speaker"]) if c["role"] in by_speaker
            and c.get("speaker") else str(c["role"]) for c in cards]


def keys_in_order(keys):
    order = []
    for key in keys:
        if key not in order:
            order.append(key)
    return order


def plan_srt_files(cards, keys):
    """Decide which groups go into the main SRT file and which get their own.

    With no overlaps, every group stays in the main file. When cards of
    different groups overlap in time, groups are taken in order of how many
    cards they have (most first); a group stays in the main file unless one of
    its cards overlaps a card of a group already there, and then it gets its
    own file. So no file mixes groups that overlap, and as few files as
    possible are split off. Returns (main groups, split groups, reasons).
    """
    for number, card in enumerate(cards, start=1):
        if card.get("start") is None or card.get("end") is None:
            fail("--srt needs a start and end time on every card (card %d has none)." % number)
    groups = keys_in_order(keys)
    members = {g: [c for c, k in zip(cards, keys) if k == g] for g in groups}
    order = sorted(groups, key=lambda g: (-len(members[g]), groups.index(g)))
    main, split, reasons = [], [], {}
    for group in order:
        clash = [other for other in main
                 if any(overlapping(a, b) for a in members[group] for b in members[other])]
        if clash:
            split.append(group)
            reasons[group] = clash
        else:
            main.append(group)
    main.sort(key=groups.index)
    split.sort(key=groups.index)
    return main, split, reasons


def write_subtitles(data, out_dir, srt_name, ass_name, layers, mode):
    """Write the subtitle files: the SRT file(s) and the ASS file."""
    cards = data["cards"]
    keys = group_keys(cards, mode, data["styles"])
    if srt_name:
        stem = os.path.splitext(os.path.basename(srt_name))[0]

        def subset(groups, path):
            numbers = [n for n, key in enumerate(keys, start=1) if key in groups]
            return write_srt([cards[n - 1] for n in numbers], path, numbers)

        if mode == "auto":
            main, split, reasons = plan_srt_files(cards, keys)
            path = os.path.join(out_dir, os.path.basename(srt_name))
            count = subset(main, path)
            if not split:
                print("Saved the SRT file with all %d subtitles (no telops overlap in "
                      "time, so one file is enough): %s" % (count, path))
            else:
                print("Saved the main SRT file with %d subtitles (%s): %s"
                      % (count, ", ".join(main), path))
                for group in split:
                    group_path = os.path.join(out_dir, "%s_%s.srt" % (stem, layer_name(group)))
                    group_count = subset([group], group_path)
                    print("Split %s into its own SRT file with %d subtitles, because it "
                          "overlaps in time with %s: %s"
                          % (group, group_count, ", ".join(reasons[group]), group_path))
        else:
            for group in keys_in_order(keys):
                group_path = os.path.join(out_dir, "%s_%s.srt" % (stem, layer_name(group)))
                group_count = subset([group], group_path)
                print("Saved the SRT file for %s with %d subtitles: %s"
                      % (group, group_count, group_path))
        if layers:
            for group in keys_in_order(keys):
                folder = os.path.join(out_dir, "layers", layer_name(group))
                os.makedirs(folder, exist_ok=True)
                subset([group], os.path.join(folder, "%s_%s.srt" % (stem, layer_name(group))))
    if ass_name:
        path = os.path.join(out_dir, os.path.basename(ass_name))
        count, layer_count = write_ass(data, path, keys)
        print("Saved the ASS file with %d subtitles in %d layers: %s"
              % (count, layer_count, path))


def make_video(rows, out_dir, video_path, width, height, background, fps=30):
    """Join the card images into one green-screen video, following the times."""
    blank = os.path.join(out_dir, "blank." + IMAGE_FORMAT)
    run(["ffmpeg", "-hide_banner", "-loglevel", "error", "-y", "-f", "lavfi",
         "-i", "color=c=%s:s=%dx%d" % (background, width, height),
         "-frames:v", "1", blank])
    timeline = []
    now = 0.0
    for row in sorted(rows, key=lambda r: (r["start"] is None, r["start"] or 0, r["no"])):
        start, end = row["start"], row["end"]
        if start is None or end is None:
            fail("--video needs a start and end time on every card.")
        if start > now:
            timeline.append((blank, start - now))
        timeline.append((row["path"], max(end - max(start, now), 1.0 / fps)))
        now = max(now, end)
    list_file = os.path.join(out_dir, "timeline.txt")
    with open(list_file, "w", encoding="utf-8") as f:
        for path, duration in timeline:
            f.write("file '%s'\nduration %.3f\n" % (path.replace("'", "'\\''"), duration))
        f.write("file '%s'\n" % timeline[-1][0].replace("'", "'\\''"))
    temporary = video_path + ".part.mp4"
    code, _, err = run(["ffmpeg", "-hide_banner", "-loglevel", "error", "-y",
                        "-f", "concat", "-safe", "0", "-i", list_file,
                        "-vf", "fps=%d,format=yuv420p" % fps, "-c:v", "libx264",
                        "-preset", "veryfast", "-tune", "stillimage", "-crf", "18",
                        "-movflags", "+faststart", temporary])
    if code != 0:
        fail("the video could not be made:\n" + err[-800:])
    os.replace(temporary, video_path)
    os.remove(list_file)
    os.remove(blank)


def main():
    parser = argparse.ArgumentParser(description="Export telop cards as green-screen images.")
    parser.add_argument("cards", nargs="?", help="the JSON file with styles and cards")
    parser.add_argument("--out", help="output folder (default: telops_greenback in "
                                      "the current folder)")
    parser.add_argument("--video", help="also make one green-screen video with this name")
    parser.add_argument("--srt", help="also write an SRT subtitle file with this name "
                                      "(roles that overlap in time are split into "
                                      "their own files)")
    parser.add_argument("--ass", help="also write one ASS subtitle file with one style "
                                      "and layer per role")
    parser.add_argument("--srt-only", action="store_true",
                        help="write only the subtitle files (no images; needs --srt "
                             "or --ass)")
    parser.add_argument("--split-by", choices=("auto", "role", "speaker", "style"),
                        default="auto",
                        help="how to group SRT files, ASS layers and --layers folders: "
                             "auto splits only where telops overlap (default), role "
                             "gives each role its own, speaker gives each speaker its "
                             "own, style gives each telop look (font and color) its own")
    parser.add_argument("--layers", action="store_true",
                        help="also write one layer per telop role in layers/<role>/")
    parser.add_argument("--example", metavar="FILE",
                        help="write an example JSON file and stop")
    args = parser.parse_args()

    if args.example:
        with open(args.example, "w", encoding="utf-8") as f:
            json.dump(EXAMPLE, f, ensure_ascii=False, indent=1)
        print("Wrote an example: " + args.example)
        return
    if not args.cards:
        parser.error("give the JSON file with the cards, or --example FILE")
    if args.srt_only and not (args.srt or args.ass):
        parser.error("--srt-only needs --srt FILE or --ass FILE")
    if args.srt_only and args.video:
        parser.error("--srt-only makes no images, so it cannot make --video")
    if args.srt_only:
        data = load_cards(args.cards)
        out_dir = os.path.abspath(args.out or os.path.join(os.getcwd(), "telops_greenback"))
        os.makedirs(out_dir, exist_ok=True)
        write_subtitles(data, out_dir, args.srt, args.ass, args.layers, args.split_by)
        return
    if not shutil.which("ffmpeg"):
        fail("ffmpeg was not found. This script needs ffmpeg.")
    code, filters, _ = run(["ffmpeg", "-hide_banner", "-filters"])
    if " drawtext " not in filters:
        fail("this ffmpeg has no drawtext filter, so it cannot draw text.")

    data = load_cards(args.cards)
    width, height = (int(v) for v in data["size"])
    background = color(data.get("background", "#00FF00"))
    out_dir = os.path.abspath(args.out or os.path.join(os.getcwd(), "telops_greenback"))
    os.makedirs(out_dir, exist_ok=True)

    emoji_font = None
    if any(is_emoji_base(ch) for card in data["cards"] for ch in str(card["text"])):
        emoji_font = find_color_emoji_font()
        print("  emoji: " + ("drawn in color from the installed emoji font; any emoji "
                             "it has no picture for is left out of the images."
                             if emoji_font else
                             "no color emoji font is installed, so emoji are left out "
                             "of the images (the subtitle files keep them)."))
    fonts = {}
    rows = []
    with tempfile.TemporaryDirectory() as tmp:
        for number, card_data in enumerate(data["cards"], start=1):
            style = data["styles"][card_data["role"]]
            text = str(card_data["text"]).replace("／", "\n")
            lines = [line.strip() for line in text.split("\n") if line.strip()]
            japanese = has_japanese(text)
            key = (style.get("font", "Noto Sans CJK JP"), style.get("weight", ""), japanese)
            if key not in fonts:
                path = find_font(key[0], key[1], japanese)
                fonts[key] = (path, load_font(path))
            font_file, text_font = fonts[key]
            card = Card(tmp, number)
            notes = set()
            widths = draw_card(card, lines, style, font_file, text_font, emoji_font,
                               height, notes)
            for note in sorted(notes):
                print("  note: card %d %s." % (number, note))
            limit = float(style.get("max_width", width * 0.92))
            for line, w in zip(lines, widths):
                if w > limit:
                    print("  warning: card %d line '%s' may be wider than %d px"
                          % (number, line, limit))
            name = "card_%03d.%s" % (number, IMAGE_FORMAT)
            code, _, err = render_card(card, background, width, height,
                                       os.path.join(out_dir, name))
            if code != 0:
                fail("card %d could not be drawn:\n%s" % (number, err[-800:]))
            rows.append({"no": number, "role": card_data["role"],
                         "speaker": card_data.get("speaker", ""),
                         "start": card_data.get("start"), "end": card_data.get("end"),
                         "text": "／".join(lines), "file": name,
                         "path": os.path.join(out_dir, name)})

    fields = ["no", "role", "speaker", "start", "end", "text", "file"]
    with open(os.path.join(out_dir, "cards.csv"), "w", newline="", encoding="utf-8") as f:
        writer = csv.DictWriter(f, fieldnames=fields, extrasaction="ignore")
        writer.writeheader()
        writer.writerows(rows)
    print("Saved %d green-screen images in: %s" % (len(rows), out_dir))

    if args.video:
        video_path = os.path.join(out_dir, os.path.basename(args.video))
        make_video(rows, out_dir, video_path, width, height, background)
        print("Saved the green-screen video: %s (%.1f MB)"
              % (video_path, os.path.getsize(video_path) / 1048576))

    if args.layers:
        keys = group_keys(data["cards"], args.split_by, data["styles"])
        for role in keys_in_order(keys):
            folder = os.path.join(out_dir, "layers", layer_name(role))
            os.makedirs(folder, exist_ok=True)
            layer_rows = [row for row, key in zip(rows, keys) if key == role]
            for row in layer_rows:
                shutil.copyfile(row["path"], os.path.join(folder, row["file"]))
            with open(os.path.join(folder, "cards.csv"), "w", newline="",
                      encoding="utf-8") as f:
                writer = csv.DictWriter(f, fieldnames=fields, extrasaction="ignore")
                writer.writeheader()
                writer.writerows(layer_rows)
            print("Saved the %s layer (%d images) in: %s" % (role, len(layer_rows), folder))
            if args.video:
                stem, ext = os.path.splitext(os.path.basename(args.video))
                video_path = os.path.join(folder, "%s_%s%s" % (stem, layer_name(role),
                                                               ext or ".mp4"))
                make_video(layer_rows, folder, video_path, width, height, background)
                print("Saved the %s layer video: %s (%.1f MB)"
                      % (role, video_path, os.path.getsize(video_path) / 1048576))

    if args.srt or args.ass:
        write_subtitles(data, out_dir, args.srt, args.ass, args.layers, args.split_by)


if __name__ == "__main__":
    main()
```
