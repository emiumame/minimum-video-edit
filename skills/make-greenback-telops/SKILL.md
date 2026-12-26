---
name: make-greenback-telops
description: Splits the script for a creator's next video into telops (on-screen text, captions, subtitles) that follow a saved video format, then exports them as green-screen images to lay over the video in any editing app, and as subtitle files (SRT, ASS) when asked, splitting off a telop role into its own SRT file only where telops overlap in time, with an empty box in the place of each emoji in the images. Works with scripts in any language. Use when the user asks for telops, captions, subtitles, an SRT or ASS file, or green-screen text for a new video. Requests in any language count.
---

# Make green-screen telops

## When to use

Use this skill when the user gives the script for a new video and wants telops made in the format learned by `learn-video-format`.

## Before you start

1. Check that ffmpeg is available in the code execution environment.
2. Check that a font covering the language of the script is available, for example with `fc-list :lang=ja` for Japanese or `fc-list :lang=th` for Thai, and use that font's name in the styles. If there is none, tell the user that images cannot be drawn, and offer subtitle files only (`--srt-only`), which need no font.
3. Answer in the language the user writes in.
4. If no format template has been made yet in this chat, ask the user to run `learn-video-format` first, or to paste their template.
5. Work only on the files the user attached. Do not download anything and do not send files anywhere.
6. This skill has no script files. The drawing program is Python source in `references/render-greenback-code.md`. Before the first export in a chat, save its code block, unchanged, as `render_greenback.py` in your own working folder, and tell the user in one line that you are saving and running it. Run only that saved copy.

## Splitting rules

Follow `references/split-rules.md` for a script in any language. It has one part for languages without spaces between words (such as Japanese, Chinese, and Thai) and one for languages with spaces (such as English).

## Steps

1. Split the script into telop cards with `references/split-rules.md`.
2. Give each card its role from the format template, then shape it for that role:
   - Divide the script into the template's sections first (opening, start cue, talk, reading part, ending). If a section has too much or too little text for its usual length, do not move or skip the section. Show the user a shorter or a longer version of that text and let them choose.
   - Talk: one thought per card, in the talk position and look.
   - Reading title and reading text: a title card in brackets first, then the passage, keeping its punctuation and the line limit of its box.
   - Opening and ending: short cards; use the user's fixed phrases from the template where they fit.
   - Start cue: one card with the template's wording.
   - Check that no card repeats something another section already said, except a request to like or subscribe, which may appear in both the opening and the ending.
   - Give each card a display time with the rules in `references/split-rules.md` and the template's timing.
   - When the script shows more than one speaker, give each talk card its speaker. If the script does not make clear who says a line, ask the user before exporting, and ask whether they want the subtitles split per speaker.
3. Show the list of cards to the user, with the speaker of each card when there are several, and wait for their OK before exporting.
4. Export each card as a green-screen image with the saved drawing code (see step 6 of "Before you start"; every value is explained in `references/render-greenback-guide.md`). Write the template's look for each role (font, size, color, outline, position) and the approved cards into one JSON file; run the saved code once with `--example` and a file name to see the layout. Then run it again with the finished cards file. Add `--video telops.mp4` when the user also wants one green-screen video that follows the display times. Add `--srt telops.srt` when the user also wants SRT subtitles. When no telops overlap in time, it writes just one file, `telops.srt`. When telops of different roles overlap (a speaker's talk and a reading shown in another font, for example), it splits the overlapping role into its own file, `telops_<role>.srt`, and keeps the rest in `telops.srt`, so no file has overlapping subtitles and each can be opened and edited on its own. The program prints which roles were split and why; tell the user in one line. Put each card's speaker in its `speaker` field. When the user wants the subtitles split per speaker even without overlaps (for example, a video with many speakers), add `--split-by speaker`: every speaker gets their own SRT file, ASS layer and `--layers` folder, and cards with no speaker are grouped by role. `--split-by role` gives every role its own file in the same way. When the user wants telops split by how they look, add `--split-by style`: every telop look (font, weight and text color) gets its own SRT file, ASS layer and `--layers` folder, and roles that look the same stay together. The default, `--split-by auto`, also separates speakers of the same role whose cards overlap. Add `--ass telops.ass` when the user wants one subtitle file that keeps every role as its own style (font, size, colors, outline, position) and its own layer number; many editing apps read ASS. When the user wants only subtitle files, add `--srt-only`, which makes no images and needs no font. When the cards have more than one role, also add `--layers`, so the images are also split into one layer per role in `layers/<role>/` (that role's images, and its own video and SRT file when asked), and the user can pick which layers to use. Look at two or three of the images before handing them over, and check that every character is drawn (an empty box where the script has no emoji means the font does not cover that character), and tell the user the file size of the video.
5. Hand over the SRT file (or, when roles were split, the main SRT file and each split-off file) and the ASS file, and, with `--layers`, one zip of images per layer, named after the role. Say in a line which file is which role.
6. When the cards have emoji, tell the user, from the program's message, which cards show an empty box in the place of an emoji, so they can add the emoji there in the editing app. The images never show the emoji themselves. The SRT and ASS files keep every emoji as text. Never drop a card because it has only emoji.
7. Tell the user what the images do not include: decorations such as a paper-style box and animated title cards. These are made in the editing app or by hand.

## Output

1. A numbered list of telop cards with role, speaker (when there are several), text, and display time.
2. Green-screen images, one per card, ready to download.
3. When asked, SRT subtitles (UTF-8) with the same cards and display times: one file, or, when telops of different roles overlap in time, a main file plus one file for each split-off role.
4. When asked, one ASS subtitle file with one style and one layer number per role.
5. When the cards have more than one role, one image layer per role (images, and its own video and SRT file when asked), so the user can pick what to use.
