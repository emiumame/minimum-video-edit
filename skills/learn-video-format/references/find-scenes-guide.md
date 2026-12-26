# Guide: find the scenes in a video

The program is in `references/find-scenes-code.md`. Save its code block as a file in the working folder first, then run the saved copy with the values below.

## What it does

Finds the scene changes in one video and saves a small picture of each, so Claude can see how the video is built without watching all of it.

## Values to pass

Pass the video file, and add an option only when its default does not fit the video:

1. The video: the file the user attached. A low-resolution copy is enough (default guide: up to 500 MB).
2. `--out`: the output folder. Default: `<video name>_scenes` in the current folder.
3. `--threshold`: how big a change counts as a scene change, from 0 to 1. Default 0.3. Use 0.15 for videos with soft cuts or fades.
4. `--every`: also take a picture every N seconds (default 30, `0` turns it off). Quiet videos, such as drawing or cooking, can run for minutes without a cut while the telops keep changing, so these pictures show the telops between cuts.
5. `--min-gap`: scene changes closer together than this many seconds count as one (default 2).
6. `--width`: width of each picture in pixels (default 320).

It writes into the output folder:

1. `pictures/`: one small picture per moment, named with its number, time, and kind (`start`, `cut`, or `interval`).
2. Numbered contact sheets (sheet 1, sheet 2, and so on): overview images with up to 20 pictures each, in time order, left to right and top to bottom. Look at these first.
3. `scenes.csv` and `scenes.json`: the list of moments with their times and scene-change scores.

It also prints the list. A 13-minute, 400 MB video took about one minute.

## Rules for the code

1. Readable Python source, kept in one code block in this plugin.
2. Uses only ffmpeg and the Python standard library already in Claude's code execution environment. No package installs, no downloads.
3. Runs only as a copy that Claude saved in its own working folder.
4. Reads only the video it is given and writes only into its output folder. Attached files are often read-only, so the results go into the current folder by default. Nothing is sent anywhere.
