# Code: find the scenes in a video

Finds the scene changes in one video and saves a small picture of each. This file holds the complete Python source, in one code block. The plugin has no script files: when the skill needs this program, Claude saves the code below to a file in its own working folder and runs that saved copy.

1. Save everything inside the code block, unchanged, as `find_scenes.py` in the working folder. Copy the block out of this file with a file operation instead of typing it again, so nothing changes on the way. The saved file has 226 lines.
2. Run the saved copy with Python 3 and the values described in `references/find-scenes-guide.md`.
3. Save it once per chat and use the same copy again after that.

The code uses only the Python standard library and ffmpeg. It downloads nothing and sends nothing anywhere.

```python
"""Find scene changes in a video and save a small picture of each.

Part of the Minimum Video Edit plugin (skill: learn-video-format).

What it does:
  1. Asks ffmpeg for the moments where the picture changes a lot (scene changes).
  2. Also takes a picture every N seconds, because quiet videos (drawing,
     cooking, crafts) can go for minutes without a cut, but the telops change.
  3. Saves one small JPEG per moment, contact sheets that put up to 20 of them
     on one image, and a list of the times (scenes.csv and scenes.json).

It uses only the Python standard library and ffmpeg. It reads only the video
you name, writes only into the output folder, and sends nothing anywhere.

Pass it the video file. The options are --out, --threshold, --every, --min-gap
and --width; each is explained in the help text of the parser below.
"""

import argparse
import csv
import json
import os
import re
import shutil
import subprocess
import sys
import tempfile

SHEET_COLUMNS = 5
SHEET_ROWS = 4
IMAGE_FORMAT = "jpg"  # the format of every picture this program writes


def fail(message):
    print("ERROR: " + message, file=sys.stderr)
    sys.exit(1)


def run(cmd):
    """Run a command and return (exit code, stdout, stderr) as text."""
    result = subprocess.run(cmd, capture_output=True, text=True, errors="replace")
    return result.returncode, result.stdout, result.stderr


def hms(seconds):
    """1234.5 -> '20:34.5' (or '1:20:34.5' when over an hour)."""
    seconds = max(0.0, seconds)
    h = int(seconds // 3600)
    m = int(seconds % 3600 // 60)
    s = seconds % 60
    if h:
        return "%d:%02d:%04.1f" % (h, m, s)
    return "%d:%04.1f" % (m, s)


def video_duration(video):
    """Length of the video in seconds, from ffprobe or, if missing, ffmpeg."""
    if shutil.which("ffprobe"):
        code, out, _ = run(["ffprobe", "-v", "error", "-show_entries",
                            "format=duration", "-of", "csv=p=0", video])
        try:
            return float(out.strip())
        except ValueError:
            pass
    _, _, err = run(["ffmpeg", "-hide_banner", "-i", video])
    match = re.search(r"Duration:\s*(\d+):(\d+):(\d+(?:\.\d+)?)", err)
    if not match:
        fail("could not read the length of the video. Is it a video file?")
    h, m, s = match.groups()
    return int(h) * 3600 + int(m) * 60 + float(s)


def scene_changes(video, threshold):
    """Return [(time, score)] for every frame whose scene score is over threshold.

    The video is checked at 10 frames per second and 320 px wide, which is
    plenty to see a cut and much faster than full size.
    """
    filters = ("fps=10,scale=320:-2,select='gt(scene\\,%s)',metadata=print:file=-"
               % threshold)
    code, out, err = run(["ffmpeg", "-hide_banner", "-nostats", "-i", video,
                          "-an", "-sn", "-vf", filters, "-f", "null", "-"])
    if code != 0:
        fail("ffmpeg could not read the video:\n" + err[-800:])
    found = []
    time = None
    for line in out.splitlines():
        t = re.search(r"pts_time:([0-9.]+)", line)
        if t:
            time = float(t.group(1))
            continue
        s = re.search(r"lavfi\.scene_score=([0-9.]+)", line)
        if s and time is not None:
            found.append((time, float(s.group(1))))
            time = None
    return found


def merge_close(changes, min_gap):
    """Keep only the strongest change when several are closer than min_gap s."""
    kept = []
    for time, score in changes:
        if kept and time - kept[-1][0] < min_gap:
            if score > kept[-1][1]:
                kept[-1] = (time, score)
        else:
            kept.append((time, score))
    return kept


def save_picture(video, time, path, width):
    code, _, err = run(["ffmpeg", "-hide_banner", "-loglevel", "error", "-y",
                        "-ss", "%.3f" % time, "-i", video, "-frames:v", "1",
                        "-vf", "scale=%d:-2" % width, "-q:v", "4", path])
    return code == 0 and os.path.exists(path)


def save_sheets(pictures, out_dir):
    """Put the pictures on contact sheets, up to 20 per sheet, in time order."""
    per_sheet = SHEET_COLUMNS * SHEET_ROWS
    sheets = []
    for start in range(0, len(pictures), per_sheet):
        group = pictures[start:start + per_sheet]
        rows = (len(group) + SHEET_COLUMNS - 1) // SHEET_COLUMNS
        sheet = os.path.join(out_dir, "sheet_%02d.%s" % (len(sheets) + 1, IMAGE_FORMAT))
        with tempfile.TemporaryDirectory() as tmp:
            for i, picture in enumerate(group):
                shutil.copy(picture, os.path.join(tmp, "%03d.%s" % (i, IMAGE_FORMAT)))
            code, _, _ = run(["ffmpeg", "-hide_banner", "-loglevel", "error", "-y",
                              "-framerate", "1", "-i",
                              os.path.join(tmp, "%03d." + IMAGE_FORMAT),
                              "-vf", "tile=%dx%d:padding=4:color=white"
                              % (SHEET_COLUMNS, rows),
                              "-frames:v", "1", "-q:v", "4", sheet])
        if code == 0:
            sheets.append(sheet)
    return sheets


def main():
    parser = argparse.ArgumentParser(
        description="Find scene changes in a video and save a small picture of each.")
    parser.add_argument("video", help="the video file to look at")
    parser.add_argument("--out", help="output folder (default: <video name>_scenes "
                                      "in the current folder)")
    parser.add_argument("--threshold", type=float, default=0.3,
                        help="how big a change counts as a scene change, "
                             "0 to 1 (default 0.3; try 0.15 for soft cuts)")
    parser.add_argument("--every", type=float, default=30,
                        help="also take a picture every N seconds (default 30, "
                             "0 = off)")
    parser.add_argument("--min-gap", type=float, default=2.0,
                        help="join scene changes closer than this, in seconds "
                             "(default 2)")
    parser.add_argument("--width", type=int, default=320,
                        help="width of each picture in pixels (default 320)")
    args = parser.parse_args()

    if not shutil.which("ffmpeg"):
        fail("ffmpeg was not found. This script needs ffmpeg.")
    if not os.path.isfile(args.video):
        fail("file not found: " + args.video)
    if not 0 < args.threshold < 1:
        fail("--threshold must be between 0 and 1.")

    stem = os.path.splitext(os.path.basename(args.video))[0]
    out_dir = args.out or os.path.join(os.getcwd(), stem + "_scenes")
    pictures_dir = os.path.join(out_dir, "pictures")
    os.makedirs(pictures_dir, exist_ok=True)

    duration = video_duration(args.video)
    print("Video: %s (%s)" % (args.video, hms(duration)))
    print("Looking for scene changes...")
    cuts = merge_close(scene_changes(args.video, args.threshold), args.min_gap)

    moments = [(0.0, "start", None)]
    moments += [(t, "cut", s) for t, s in cuts]
    if args.every > 0:
        t = args.every
        while t < duration - 1:
            if all(abs(t - m[0]) >= args.min_gap for m in moments):
                moments.append((t, "interval", None))
            t += args.every
    moments.sort(key=lambda m: m[0])

    rows = []
    pictures = []
    for number, (time, kind, score) in enumerate(moments, start=1):
        name = "%03d_%s_%s.%s" % (number, hms(time).replace(":", "-"), kind,
                                    IMAGE_FORMAT)
        path = os.path.join(pictures_dir, name)
        # A picture a moment after the change shows the new scene, not a blend.
        shot = min(time + 0.2, max(0.0, duration - 0.1)) if kind == "cut" else time
        if save_picture(args.video, shot, path, args.width):
            pictures.append(path)
        else:
            path = ""
        rows.append({"no": number, "time_s": round(time, 2), "time": hms(time),
                     "kind": kind, "score": round(score, 3) if score else "",
                     "picture": os.path.relpath(path, out_dir) if path else ""})

    sheets = save_sheets(pictures, out_dir)

    with open(os.path.join(out_dir, "scenes.csv"), "w", newline="", encoding="utf-8") as f:
        writer = csv.DictWriter(f, fieldnames=list(rows[0].keys()))
        writer.writeheader()
        writer.writerows(rows)
    with open(os.path.join(out_dir, "scenes.json"), "w", encoding="utf-8") as f:
        json.dump({"video": os.path.basename(args.video), "duration_s": round(duration, 2),
                   "threshold": args.threshold, "every_s": args.every,
                   "moments": rows,
                   "sheets": [os.path.relpath(s, out_dir) for s in sheets]},
                  f, ensure_ascii=False, indent=1)

    print()
    print("No.  Time      Kind      Score")
    for row in rows:
        print("%3d  %-9s %-9s %s" % (row["no"], row["time"], row["kind"], row["score"]))
    print()
    print("%d scene changes, %d pictures, %d contact sheets (20 pictures each, "
          "in time order, left to right)." % (len(cuts), len(pictures), len(sheets)))
    print("Saved in: " + out_dir)


if __name__ == "__main__":
    main()
```
