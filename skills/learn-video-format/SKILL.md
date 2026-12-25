---
name: learn-video-format
description: Learns the format of a creator's past videos from low-resolution copies they attach - the sections, their order, and the role of each telop (on-screen text) - and saves it as a format template for the next video. Use when the user attaches past videos and asks to learn, analyze, or copy their structure, format, or telop style. Requests in any language count.
---

# Learn video format

## When to use

Use this skill when the user attaches two or three past videos (low-resolution copies are enough) and wants Claude to learn how those videos are built, so the next video's telops can follow the same format.

## Before you start

1. Check that ffmpeg is available in the code execution environment. If it is not, tell the user and stop.
2. Answer in the language the user writes in, whatever it is. Fill in the template in that language too if the user prefers it.
3. Work only on the files the user attached. Do not download anything and do not send files anywhere.
4. This skill has no script files. The scene finder is Python source in `references/find-scenes-code.md`. Before the first video in a chat, save its code block, unchanged, as `find_scenes.py` in your own working folder, and tell the user in one line that you are saving and running it. Run only that saved copy.

## Steps

1. Find scene changes and telop positions in each video with the saved scene finder (its values are explained in `references/find-scenes-guide.md`). Run it once per video. It writes a list of scene-change times and a small picture of each, plus pictures taken at a regular interval, because quiet videos (such as drawing or cooking) can run for minutes without a cut. Open the contact sheet first, then single pictures where you need detail.
2. List the sections and their order. Group the pictures by what the screen shows and how the telops look: an opening, a start cue, the main part (for example a close-up part and a fast-forward part), a reading or lesson part, the ending, and an end screen. For each section, write its start and end time, its length, and what happens in it. Note the gaps with no telop between sections.
3. Name the role of each kind of telop. A role is what the text is for: greeting, episode intro, start cue, talk, reading title, reading text, call to action, closing, or a new role if none fits. For each role, write where it sits on screen, how many lines a card has and how many characters per line, its font look, size, color, and outline (measured in a 1920×1080 frame), and an example card.
4. Measure the timing. Count the cards in each section and work out how long each card stays on screen and the gap between cards. If the time follows the length of the text, write it as a rule, such as "2 s + characters ÷ 3.5, at least 5 s". If the video has a voice, note that the cards follow the voice.
5. Compare the videos. Keep what is the same in every video as the format. Mark what changes from video to video as "varies". Write down fixed phrases that repeat in every video, such as a greeting or a request to subscribe, but without names, links, or other personal details.
6. Write the result into the template in `references/format-template.md` and show it to the user to confirm. Say clearly which values are estimates, such as the font name or the exact size. Change anything the user corrects, then show the final template again so it stays in this chat for `make-greenback-telops`.

## Output

A filled-in format template (see `references/format-template.md`) that the `make-greenback-telops` skill reads.

## Notes

- Keep the user's personal information (names, addresses, faces of other people) out of the template.
- Low-resolution copies are enough. The default guide is up to 500 MB per file.
- Text read from small pictures can be wrong. Treat it as an example of the style, not as text to reuse, unless the user confirms it.
