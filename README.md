# Minimum Video Edit

Minimum Video Edit helps video creators make on-screen text (called "telops" in Japan) for their next video. You show Claude two or three of your past videos in low resolution. Claude learns how your videos are built: which parts come in what order, and what each kind of on-screen text is for. Then you give Claude the script for your next video, and Claude splits it into telops that follow the same format and exports them as green-screen images you can lay over your video in any editing app. It can also export the same telops as subtitle files: an SRT file and an ASS file that keeps each role as its own style and layer. When telops overlap in time, such as a speaker's talk and a reading shown in another font, the overlapping kind is split into its own SRT file, so you can open and edit each one on its own; with no overlaps, you get one SRT file. For a video with many speakers, you can also ask for one subtitle file per speaker, and you can split telops by their look (font and color) in the same way. In the images, an empty box stands in the place of each emoji, while the subtitle files keep the emoji as text. The images can also be split into one layer per role.

It works with scripts in any language. Claude splits the text where a reader of that language would naturally pause: at punctuation, at the end of a sentence, where a speaker would take a breath, and between units of meaning. This covers languages with spaces between words, such as English, and languages without them, such as Japanese, Chinese, and Thai. The files in this plugin are written in English, but you can talk to Claude in your own language and it will answer in that language.

## Skills

1. **learn-video-format**: looks at your past low-resolution videos and writes down their format (sections, order, and the role of each telop).
2. **make-greenback-telops**: takes the script for your next video, splits it into telops using the saved format, and exports green-screen images, subtitle files (SRT, ASS), or both.

## How to use

1. Install the plugin in Claude.
2. In a new chat, attach two or three past videos in low resolution and ask Claude to learn their format.
3. Attach or paste the script for your next video and ask for green-screen telops, subtitle files (SRT or ASS), or both.
4. Download the images and place them on your video in your editing app, or load the SRT or ASS files in an app or video site that reads them.

## What it runs and sends

- The plugin contains no script files. It does contain the full source of two small Python programs, as readable code blocks in Markdown: `skills/learn-video-format/references/find-scenes-code.md` and `skills/make-greenback-telops/references/render-greenback-code.md`.
- When you use a skill, Claude saves that code to a file in its own working folder and runs it there with Python and ffmpeg, inside Claude's code execution environment, only on the files you attach in the chat and the telops made from your script.
- The plugin does not send your videos, scripts, or any other data to any outside server, and it does not download anything.
- No account, API key, or sign-in is needed.

## Requirements

- A Claude plan with code execution turned on.
- Works in Claude on macOS and Windows (the desktop app, or claude.ai in a browser).
- A font that covers the language of your script must be available in the environment. The skill checks this first and tells you if it is missing. Subtitle files (SRT, ASS) can be made without one.
- Emoji are not drawn in the images: each one is shown as an empty box, so you can add it there in your editing app. The subtitle files keep every emoji as text.
- Default guide for low-resolution videos: up to 500 MB per file, the Claude chat attachment limit.

## License

Licensed under the Apache License, Version 2.0. See `LICENSE` and `NOTICE`.

The names "Minimum Video Edit" and "asaame art design" are not covered by this license and may not be used to name or promote other works without permission.
