# Tab 9 session of 2026-12-09

Three clips recorded for [#13](https://github.com/webarkit/artoolkit-nft-bench/issues/13) and for webarkit's
[webarkit#289](https://github.com/webarkit/webarkit/issues/289): `distance.mp4`, `edge.mp4` and `fast-locked.mp4`, with the
camera, app and settings of the [session of 2026-11-26](../tab9-2026-11-26/README.md), except for the exposure lock on
`fast-locked`. Their names are not among [docs/recording-guide.md](../../../docs/recording-guide.md)'s clip names (below). The
session departs from that guide, each time by choice for this session's purpose ([Limits](#limits)):

* **focus** "Continuous", not locked, in all three clips: `distance` and `edge` change the distance to the poster;
* **exposure** not locked in `distance` and `edge`, which hold no fast motion (it is locked in `fast-locked`);
* **the backdrop** is a white cabinet with vertical seams, not the plain white wall the guide and webarkit#289 ask for: it
  was the white surface available ([Scene and light](#scene-and-light)).

## Device, app and settings

* **Device:** the same Tab 9 as on 2026-11-26 (Android 15; M9's exports label it `Tab_9_WiFi`).
* **App:** Open Camera 1.56.2.
* **Settings:** 1280×720, fixed 30 fps, landscape, the same settings as on 2026-11-26 (the maintainer's statement):
  * **video stabilisation:** off (this Open Camera on the Tab 9 offers no stabilisation option in its video settings);
  * **zoom:** 1×;
  * **focus:** mode "Continuous", not locked;
  * **exposure:** automatic in `distance` and `edge`; **locked in `fast-locked` only**, with Open Camera's exposure lock, set
    after framing the poster in good light.

  HDR, white balance, ISO and the shutter time were not written down. **The exposure lock fixes the exposure, not the shutter
  time:** Open Camera's lock holds the exposure the auto-exposure had chosen, and that shutter time is unknown. It keeps the
  poster's brightness steady while the framing changes; it does not make the shutter short enough to freeze fast motion
  (the chat's checks below show the sharpness inside the poster falling to about a third on the fastest frames).
* **Date and order:** 2026-12-09, local time 17:53 (`distance`), 18:03 (`edge`), 18:13 (`fast-locked`).
* **What each clip is for** (webarkit#289):
  * `distance`: the poster's size in the image, from close to far and back, nearly frontal and centred;
  * `edge`: the poster held against the frame's right edge, at changing size;
  * `fast-locked`: fast motion, as `fast.mp4` of 2026-11-26, with the exposure locked.
* **Scene:** see below.

## Scene and light

**The backdrop is a white cabinet with vertical seams between its doors, not the plain white wall** that the recording guide
and webarkit#289 ask for. The poster is taped to one door; small pieces of tape show just above and below it.

What the clips show of the light, looked at on frames of the committed files (frame index, 0-based):

* `distance`, frames 0, 600 and 1200: at the near end (frame 0) the cabinet around the poster is evenly lit. At the far end
  (frames 600 and 1200) a lamp's bright, warm patch lies on the cabinet at the frame's left side, and the cabinet darkens
  towards the right; no bright patch on the poster. Seams in view to the poster's left and right (frame 1200) or right
  (frame 600).
* `edge`, frames 300 and 900: in frame 300 the lamp's patch is a strong, round highlight on the cabinet at the frame's left
  (about 25 px from the left edge at 640×360, below mid-height), well left of the poster, with a seam between them; in frame
  900 no patch is in view. No bright patch on the poster; the seams stay left of it.
* `fast-locked`, frames 300 and 600: no bright patch in view, on the cabinet or on the poster; a seam to the poster's right
  (frame 300).

The chat that prepared the import saw the same lamp patch to the poster's left in `distance`, and none on the poster.

## Measurements

Unchanged from 2026-11-26 (same print, same camera, app and resolution): the poster print is 127 × 159 mm (327 dpi), and the
chessboard's measurements and the calibration video are those of [tab9-2026-11-26/README.md](../tab9-2026-11-26/README.md)
(`calib-chessboard.mp4`). No calibration clip was recorded in this session.

## The originals

Kept outside every repository, on the maintainer's desktop in a `media-originals/tab9-2026-12-09/` folder beside the
repository clones, and never committed. Copied unchanged from the tablet's synced video folder; the SHA-256 were checked
before and after the copy.

| committed name | original file | local time | bytes | SHA-256 |
|---|---|---|---|---|
| `distance.mp4` | `VID_20261209_175319.mp4` | 17:53 | 50,516,576 | `9f4a8e2c7537340f6ed22865d1675443dae818bf203f43eb6c19fd8edaee3dc7` |
| `edge.mp4` | `VID_20261209_180343.mp4` | 18:03 | 38,690,982 | `7880f939a38232caac57f86972d8bf40a79bf792998431d93dca28f79c3f0df2` |
| `fast-locked.mp4` | `VID_20261209_181314.mp4` | 18:13 | 30,935,600 | `d50625d2fc16d10b7ee5f81392872cd214a74344cd37f323ee752140edd607b4` |

**The chat's checks on the originals.** Made in the chat that prepared the import, before it, with the chat's own tools: a
colour-and-texture segmentation of the poster on every 5th frame at 640×360, and phase-correlation motion between frames.
They are **not** `segment.py`'s figures.

* all three: 30 fps, no dropped frame (largest frame interval 33.9 ms); no rotation tag; an AAC audio track (stripped in the
  committed files); file creation times 16:54:11Z, 17:04:23Z and 17:13:45Z;
* `distance`: 49.5 s, 1,486 frames. The poster goes from about 94% of the frame's height down to about 45%, in two full
  cycles; its centre stays at 48–54% of the frame's width; its width-to-height ratio in the image is 0.81 (the print's is
  0.80), so it is nearly frontal; motion p50 0.9 px a frame at 1280×720; it touches the top edge only at about 0.3–0.5 s and
  at 49.5 s;
* `edge`: 37.9 s, 1,136 frames. The poster goes from about 87% of the height down to about 43%, in two cycles; its right side
  stays near the frame's right edge, with a median margin of about 48 px at 1280×720; it touches or nearly touches the right
  edge on about 9% of sampled frames (about 14, 17, 19.8–20.2, 32 and 37 s); the cabinet's seams stay left of the poster;
* `fast-locked`: 30.2 s, 905 frames. Motion p90 10.7 px a frame at 1280×720, max 16, with pauses (`fast.mp4` of 2026-11-26:
  p90 10.5); the poster between about 58% and 91% of the height, never touching an edge. **The exposure lock held:** the
  poster's inner luminance varies by 1.7% (coefficient of variation), while the wall's, outside the poster, varies by 8.4%
  with the framing. The sharpness inside the poster falls to about a third on the fastest frames: the lock fixes the exposure,
  not a short shutter.

**Dropped frames:** none.

## The committed files

Made from the originals by [`scripts/encode_session.sh`](../../../scripts/encode_session.sh) as PR #27 left it (ffmpeg 9.0.2,
libx264):

```bash
scripts/encode_session.sh <originals_dir> data/videos/tab9-2026-12-09 \
    distance.mp4=VID_20261209_175319.mp4:22 edge.mp4=VID_20261209_180343.mp4:22 \
    fast-locked.mp4=VID_20261209_181314.mp4:18
```

Video only, the camera's container and stream metadata removed, H.264 High (`libx264 -preset slow`), yuv420p, 1280×720,
`+faststart`, every frame's original timestamp kept, limited range and BT.709 declared in the container and the stream (the
reasons are in [tab9-2026-11-26/README.md](../tab9-2026-11-26/README.md#the-committed-files)). The encodes are deterministic:
the committed files are byte-identical to the tries of the same CRF below.

| file | CRF | bytes | SHA-256 | frames | duration |
|---|---|---|---|---|---|
| `distance.mp4` | 22 | 11,289,949 | `dba93cff48ffe6af8aeccde10b0d65b9187659ffa68c2c18caa50e3d52c5da6c` | 1,486 | 49.5 s |
| `edge.mp4` | 22 | 8,455,244 | `00bcf274cb4dd41941fc6c2587fd29d4bf8be8bd6561874ed7ef69a9658f9886` | 1,136 | 37.9 s |
| `fast-locked.mp4` | 18 | 13,799,686 | `a94ecff3cd759e662ba7173fb20b19d0414f261f1fb3fb1c3cac378f52be897d` | 905 | 30.2 s |
| total | | 33,544,879 (33.5 MB, limit 40 MB) | | | |

No clip is trimmed.

## Re-encode criteria and results

Checked by [`scripts/verify_encode.py`](../../../scripts/verify_encode.py) `poster` on each encode against its original
(OpenCV 5.0.0, ffmpeg 9.0.2):

```bash
<venv-python> scripts/verify_encode.py poster <originals_dir>/VID_20261209_175319.mp4 data/videos/tab9-2026-12-09/distance.mp4
<venv-python> scripts/verify_encode.py poster <originals_dir>/VID_20261209_180343.mp4 data/videos/tab9-2026-12-09/edge.mp4
<venv-python> scripts/verify_encode.py poster <originals_dir>/VID_20261209_181314.mp4 data/videos/tab9-2026-12-09/fast-locked.mp4
```

### The criteria, and when they were set

Fixed in the import brief before any encode was made, as those webarkit#279 used for `fast` and `static-tripod` (the
2026-11-26 README):

1. the same frame count and the same frame timestamps as the original, exactly;
2. `segment.py` accepts the same frames ±1% of the clip;
3. per-frame luma PSNR median ≥ 42 dB and minimum ≥ 38 dB, and SSIM median ≥ 0.98;
4. the corners: reported per corner, beside 2026-11-26's `static-tripod` noise floor; not a criterion.

Each clip starts at CRF 18, going down by 2 on a failure. The three committed files together must stay under 40 MB; if they
exceed it at their passing CRFs, `distance` and `edge` (slow clips) may go up to CRF 20 or 22, each only if it still passes.

### The tries

Every try: frames and timestamps identical to the original's, no decode error.

| clip | CRF | bytes | acceptance (orig / encode, differs, limit) | luma PSNR median / min | SSIM median (min) | result |
|---|---|---|---|---|---|---|
| `distance` | 18 | 20,913,909 | 1478 / 1478, 0, 14.9 | 46.92 / 42.57 dB | 0.9957 (0.9916) | pass |
| | 20 | 15,450,423 | 1478 / 1478, 0, 14.9 | 45.74 / 41.42 dB | 0.9949 (0.9905) | pass |
| | **22** | 11,289,949 | 1478 / 1478, 0, 14.9 | 44.70 / 40.23 dB | 0.9941 (0.9888) | **pass, kept** |
| `edge` | 18 | 15,811,396 | 1123 / 1123, 0, 11.4 | 46.78 / 43.70 dB | 0.9958 (0.9908) | pass |
| | 20 | 11,657,928 | 1123 / 1123, 0, 11.4 | 45.53 / 42.44 dB | 0.9950 (0.9899) | pass |
| | **22** | 8,455,244 | 1123 / 1123, 0, 11.4 | 44.45 / 41.35 dB | 0.9941 (0.9893) | **pass, kept** |
| `fast-locked` | **18** | 13,799,686 | 905 / 905, 0, 9.1 | 45.63 / 43.42 dB | 0.9952 (0.9918) | **pass, kept** |

**The size rule.** At CRF 18 the three files total 50,524,991 bytes (50.5 MB), over the limit. With `distance` and `edge` at
CRF 20 they total 40,908,037 bytes (40.9 MB), still over. Three passing combinations fit: `distance` 22 / `edge` 22
(33,544,879 bytes, 33.5 MB), `distance` 22 / `edge` 20 (36,747,563 bytes, 36.7 MB) and `distance` 20 / `edge` 22
(37,705,353 bytes, 37.7 MB). **The brief set no rule for choosing among them;** the import chose 22 / 22 after the tries
above had been read, for the widest margin under the limit and one CRF for both slow clips, as 2026-11-26's ruling kept the
highest passing CRF for its slow clip. Either mix would also meet every criterion. No CRF was raised past a failing criterion:
none failed. `fast-locked` stays at CRF 18. The maintainer confirmed the 22 / 22 pair on 2026-12-09.

### Frames where the poster touches the frame's edge

From `segment.py` on the committed files: every frame `segment_quad` rejects (confidence below 0.5) was classified by
repeating its own steps up to its "truncated by the frame border" test, which names the side the poster's region touches.
Frame indices are 0-based; times are the frames' timestamps.

| clip | frames | time | rejection |
|---|---|---|---|
| `distance` | 12–17 (6 frames) | 0.400–0.566 s | touches the top border |
| `distance` | 1484–1485 (2 frames) | 49.451–49.485 s | touches the top border |
| `edge` | 595–607 (13 frames) | 19.828–20.228 s | touches the right border |
| `fast-locked` | none | | |

These are all the frames `segment.py` rejects in the three clips. **They are excluded from any corner-based measurement,** as
`segment.py` already excludes them. In `distance` they are the near end, where the poster touches the top edge, against
webarkit#289's "never touching its edges"; `distance`'s far end reaches about 45% of the frame's height (the chat's check),
against webarkit#289's "about 40%". In `edge` the right edge is touched only at 19.8–20.2 s; the chat's other near-touches
(about 14, 17, 32 and 37 s) are frames `segment.py` accepts. These are stated limits, not reasons to drop the clips.

### Corners, reported (not a criterion)

Encode against original, on frames both accept (px at 1280×720), for the committed CRFs:

| clip | CRF | frames | TL median / p99 | TR median / p99 | BR median / p99 | BL median / p99 |
|---|---|---|---|---|---|---|
| `distance` | 22 | 1478 | 0.12 / 2.45 | 0.10 / 0.42 | 0.10 / 0.37 | 0.14 / 7.90 |
| `edge` | 22 | 1123 | 0.12 / 0.45 | 0.08 / 0.26 | 0.08 / 0.28 | 0.14 / 0.54 |
| `fast-locked` | 18 | 905 | 0.09 / 0.40 | 0.07 / 0.36 | 0.07 / 0.27 | 0.10 / 0.39 |

The other tries:

| clip | CRF | TL median / p99 | TR median / p99 | BR median / p99 | BL median / p99 |
|---|---|---|---|---|---|
| `distance` | 18 | 0.09 / 2.50 | 0.07 / 0.40 | 0.08 / 0.35 | 0.10 / 7.77 |
| | 20 | 0.10 / 2.51 | 0.08 / 0.40 | 0.08 / 0.36 | 0.12 / 7.98 |
| `edge` | 18 | 0.09 / 0.42 | 0.06 / 0.22 | 0.06 / 0.23 | 0.11 / 0.52 |
| | 20 | 0.10 / 0.45 | 0.06 / 0.23 | 0.07 / 0.24 | 0.13 / 0.60 |

Beside them, `segment.py`'s noise floor on the original `static-tripod.mp4` of 2026-11-26 (its own frame-to-frame corner
movement on a still clip, 413 pairs, px at 1280×720; [tab9-2026-11-26/README.md](../tab9-2026-11-26/README.md)):

| TL median / p99 | TR median / p99 | BR median / p99 | BL median / p99 |
|---|---|---|---|
| 0.34 / 1.28 | 0.25 / 1.20 | 1.29 / 8.16 | 0.57 / 2.28 |

`distance`'s TL and BL p99 (2.5 and 7.9 px) do not move with the CRF (18 to 22), as on 2026-11-26: they are `segment.py`'s
instability on a few frames of this footage, not what the encode loses.

### Sharpness, reported (not a criterion)

As on 2026-11-26: the encode's sharpness divided by the original's (variance of the Laplacian inside the original's segmented
poster), on every third frame the original accepts, at full size and at 480×270, webarkit's bench processing size; the last
two columns are the share of those frames with sharpness ≥ 60 at 1280×720.

| clip | CRF | frames | ratio at 1280×720: median / p10 / p90 | ratio at 480×270: median / p10 / p90 | sharp, original | sharp, encode |
|---|---|---|---|---|---|---|
| `distance` | 22 | 493 | 0.861 / 0.827 / 0.938 | 0.994 / 0.973 / 1.019 | 100% | 100% |
| `edge` | 22 | 375 | 0.863 / 0.826 / 0.947 | 0.993 / 0.973 / 1.014 | 100% | 100% |
| `fast-locked` | 18 | 302 | 0.916 / 0.883 / 0.984 | 0.997 / 0.984 / 1.008 | 100% | 100% |

## Checks on the committed files

From this branch, based on `dev` at `46bd6d6` (which contains PR #25's merge commit `5f2fa0f`):

```
$ <venv-python> scripts/check_recording.py videos data/videos/tab9-2026-12-09
ok    distance.mp4: 1280x720 30.01 fps, 1486 frames, 49.5 s
ok    edge.mp4: 1280x720 30.01 fps, 1136 frames, 37.9 s
ok    fast-locked.mp4: 1280x720 30.01 fps, 905 frames, 30.2 s
```

`quality` recognises clips by the recording guide's names (`static-tripod`, `approach`, `tilt`, `roll`, `fast`, `occlusion`,
`low-light`, `calib-chessboard`, `photo-*`); this session's names are not among them, so without a mapping it reports each
clip as `CHECK ... clip name not recognised` and exits 1. Run with `--kind`: `distance` and `edge` as `approach` (the default
thresholds), `fast-locked` as `fast` (exempt from the sharpness rule):

```
$ <venv-python> scripts/check_recording.py quality data/videos/tab9-2026-12-09 \
      --kind distance.mp4=approach --kind edge.mp4=approach --kind fast-locked.mp4=fast
ok    distance.mp4: ground truth 99%, sharp 100%, KPM not checked (pass --marker/--dpi)
ok    edge.mp4: ground truth 99%, sharp 100%, KPM not checked (pass --marker/--dpi)
ok    fast-locked.mp4: ground truth 100%, sharp 100%, KPM not checked (pass --marker/--dpi)
```

KPM was not checked: the 327 dpi dataset does not exist yet. ffprobe shows one video stream, no audio stream, and no rotation,
location or device tag in any committed file (only the muxer's and x264's own encoder tags).

## Limits

* Focus (Continuous) was not locked in any clip, although the recording guide asks for focus locked where the app allows it:
  `distance` and `edge` change the distance to the poster, and a locked focus would blur one end of the range. Focus may have
  changed within and between the clips.
* Exposure was not locked in `distance` and `edge`, which hold no fast motion: it may have changed with the framing.
* The backdrop is a white cabinet with vertical seams, not a plain white wall, and a lamp's bright patch lies on it to the
  poster's left in `distance` and `edge` ([Scene and light](#scene-and-light)).
* `fast-locked`'s shutter time is unknown: the exposure lock holds whatever the auto-exposure had chosen, and motion blur
  remains on the fastest frames.
* `edge` touches the frame's right edge on frames 595–607 (19.8–20.2 s) and `distance` the top edge on frames 12–17 and
  1484–1485 (0.40–0.57 s, 49.45–49.49 s); `segment.py` rejects those frames
  ([the list](#frames-where-the-poster-touches-the-frames-edge)). `distance`'s far end reaches about 45% of the frame's
  height, not webarkit#289's "about 40%".
* The chat's checks on the originals are the chat's own segmentation and motion estimate, not `segment.py`'s.
* No calibration clip and no photos in this session; the calibration video is 2026-11-26's.
