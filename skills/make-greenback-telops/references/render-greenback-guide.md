# Guide: draw the green-screen telops

The program is in `references/render-greenback-code.md`. Save its code block as a file in the working folder first, then run the saved copy with the values below.

## What it does

Draws each telop card on a plain green background and saves one image per card. It can also join the cards into one green-screen video that follows the display times, and write subtitle files from the same cards (SRT, split by role only where telops overlap in time, and one ASS file with a style and layer per role). With `--layers` it also writes one image layer per role. Emoji are drawn in the images.

## Values to pass

There are three ways to run the saved code:

- To see the layout of the cards file, pass only `--example` and the name of the JSON file to write.
- To make the images, pass the cards file, and add any of the options `--out`, `--video`, `--srt`, `--ass`, `--layers`, and `--split-by`.
- To make only subtitles, pass the cards file, `--srt` or `--ass` (or both) with a file name, and `--srt-only`.

What each value means:

1. `--example FILE`: writes an example JSON file showing the layout, then stops.
2. `cards.json`: the image size, the background color, one style per telop role, and the cards.
   - `size`: `[width, height]`, for example `[1920, 1080]`.
   - `background`: `#00FF00` unless the user asks for another color.
   - `styles`: for each role, `size` (font size in px), `x` and `y` (where the text sits), `anchor` (`top`, `middle`, or `bottom`: which edge of the text block `y` marks), `align` (`left`, `center`, or `right`: which point of each line `x` marks), `color`, `border` and `border_color` (outline), `line_spacing`, `max_width`, `font` and `weight` (for example the family Noto Sans CJK JP in Bold). `shadow` and `shadow_color` are optional.
   - `cards`: each with `role`, `text`, `start`, and `end` (seconds), and `speaker` (optional, a name such as `A`) when the video has several speakers. Use a line break or `／` (the full-width slash, U+FF0F) between lines.
3. `--out`: the output folder. Default: `telops_greenback` in the current folder.
4. `--video NAME`: also make one green-screen video (30 fps, H.264) in the output folder. Cards appear at their start time and disappear at their end time; the rest is plain green.
5. `--srt NAME`: also write SRT subtitles (UTF-8) in the output folder. When no telops overlap in time, it writes one file, `<srt name>.srt`. When telops of different roles overlap, it splits roles off into their own files, `<srt name>_<role>.srt`, and keeps the rest in `<srt name>.srt`, so no file has overlapping subtitles. Roles are taken in order of how many cards they have, most first; a role stays in the main file unless it overlaps a role already there. It prints which roles were split and which roles they overlap. Subtitles are numbered in order of start time, and `／` or a line break becomes a line break. Every card needs `start` and `end`. Emoji are kept, because SRT is plain text. Cards of the same role that overlap each other stay in one file, with a note.
6. `--ass NAME`: also write one ASS subtitle file (UTF-8). Each role becomes its own style, with the font, size, colors, outline, shadow, and position of that role, and its own layer number (in the order the roles first appear), so overlapping roles stay apart in one file. Each line carries the role's position with `\an` and `\pos`. Emoji are kept as text.
7. `--srt-only`: with `--srt` and/or `--ass`, write only the subtitle files. No images are drawn, so ffmpeg and fonts are not needed.
8. `--layers`: also write one image layer per telop role in `layers/<role>/`: that role's images (same file names as in the combined set) and its own `cards.csv`; with `--video`, its own green-screen video `<video name>_<role>.mp4`; with `--srt`, an SRT file of that role alone. The combined set in the output folder stays as it is. Because each role has its own layer, roles that overlap in time can be shown together in the editing app.
9. `--split-by MODE`: how SRT files, ASS layers, and `--layers` folders are grouped. `auto` (default): one SRT file, with groups split off only where they overlap in time; groups are roles, except that a role whose cards overlap each other with different speakers is separated by speaker (for example `talk_A`). `role`: every role gets its own SRT file, `<srt name>_<role>.srt`. `speaker`: every speaker gets their own SRT file, `<srt name>_<speaker>.srt`; cards with no speaker are grouped by role. `style`: every telop look (font, weight, and text color from `styles`) gets its own SRT file; roles that look the same share one, named after them joined with `-` (for example `<srt name>_opening-talk.srt`). In the ASS file each group gets its own layer number, the style stays the role's, and the Name field holds the speaker (or the role).

It writes numbered telop images (card 1, card 2, and so on, in the order of the cards) and `cards.csv` (number, role, speaker, start, end, text, file name), plus the subtitle files when asked. It warns when a line may be wider than `max_width` or a card runs past the edge of the image.

Things it does not do:

1. It stops if the cards contain Japanese or Chinese characters and no Japanese font is installed. For other languages it does not check the font, so name a font in `styles` that covers the language and look at the images.
2. Emoji: when a color emoji font with pictures (such as Noto Color Emoji) is installed, each emoji's color picture is read from the font and placed in the line. An emoji that has no picture there, or every emoji when no color emoji font is installed, is left out of the images with a note, rather than swapped for a look-alike that could not be fixed later in the editing app. Emoji made of several joined emoji, such as a family, are drawn as their first emoji, and a country flag as crossed flags. Symbols such as ★ and ♪ that the text font has stay as text. The SRT and ASS files keep every emoji as written.
3. It draws text only: no boxes, paper backgrounds, or animation.

Sixteen 1920×1080 images took about 2 seconds; a 5-minute green-screen video took about 50 seconds more.

## Rules for the code

1. Readable Python source, kept in one code block in this plugin.
2. Uses only ffmpeg and the Python standard library already in Claude's code execution environment. No package installs, no downloads.
3. Runs only as a copy that Claude saved in its own working folder.
4. Writes images only into its output folder, in the current folder by default, because attached files are often read-only. Nothing is sent anywhere.
