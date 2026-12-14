# InkToFilm technical guide

The public README presents the prompt-only agent experience in Claude Code and Codex. This document
covers the engine, command-line interface, and integration points for contributors and automated
workflows.

## Install from source

InkToFilm requires Python 3.9 or newer. FFmpeg and FFprobe provide media inspection and editing.
The `fal` extra installs the default MiniMax provider.

```bash
git clone https://github.com/yingwang/inktofilm.git
cd inktofilm
python3 -m pip install -e '.[fal]'
inktofilm doctor
```

The primary command is `inktofilm`. The legacy `vidspec` command and Python import path remain
available for compatibility.

## Produce a short film

```bash
export FAL_KEY="..."
inktofilm produce screenplay.md --plan-only -o productions/my-film
inktofilm produce screenplay.md -o productions/my-film
```

The production bundle contains the source screenplay, structured plan, character portraits under
`references/`, shot stills under `stills/`, generated attempts, evidence frames, quality report,
manifest, and `final.mp4`. Planning and semantic review default to the locally authenticated Codex
CLI. Video generation defaults to `minimax/h3-max/text-to-video` through the user's fal account, and
to `minimax/h3-max/image-to-video` for any shot that has a still.

`--judge-claude` judges each shot with the locally authenticated Claude Code CLI instead of Codex, so
the whole run needs only Claude Code and a fal key. In Claude Code the running agent can also judge
in the loop rather than as a subprocess: it writes the plan and suite itself, inspects the sampled
evidence frames, and replays its reviewed verdicts through `--semantic-results`. That costs one
model rather than two and lets the agent notice what no assertion happened to ask about, which is
worth keeping in mind, because either judge only scores the assertions the plan actually wrote.

`--plan-only` performs no paid video generation. Normal production preserves every attempt and can
retry failed shots. A take that was judged in an earlier run keeps its verdict
(`assets/attempt-N/<shot>/verdict.json`) and is not sent to the judge again; delete that file to
re-judge it. The plain cut is assembled with every clip scaled and padded to the first clip's frame,
one frame rate, a stereo 48 kHz track (silence where a clip has none) and an x264 encode at CRF 16
with the slow preset, so clips from different providers cut together and the film that leaves
`produce` is not the lossy one. A retry re-shoots the clip and keeps the still, since the still is the settled
composition and only the motion failed. Credentials are read from the environment and are not written
to the bundle.

### Plan a single take or change the shot duration limit

The default planner targets 5–10 shots lasting 5–15 seconds each. To keep a sequence
of timed actions in one continuous shot, give its exact duration in whole seconds:

```bash
inktofilm produce scene.md --single-take 34 --plan-only -o productions/long-take
```

For any one-shot plan, `--plan-only` also writes the first video prompt to `prompt.txt`
and records its path in `manifest.json`. This lets you inspect the prompt or use it
with a separate generator. The duration check applies to the plan. The generator
still determines the actual clip length and whether the take stays continuous.

For a sequence of shots, use `--max-shot-seconds 45` instead to allow 1–45 seconds
per shot. Both options accept positive whole seconds and apply to Codex, custom
planners, and supplied JSON. Repeat the same option when reusing the plan:

```bash
inktofilm produce scene.md --plan productions/long-take/plan.json \
  --single-take 34 --plan-only -o productions/replay
```

This second command runs offline. The default MiniMax H3 endpoints retain their
15-second limit. For longer shots, choose a compatible `--video-command`. InkToFilm
checks the built-in provider limit before rendering portraits or stills for a video run.

### Staged and resumable production

The bundle records the parsed plan as `plan.json` and the screenplay as `script.md`, overwriting files of those names in the output directory, so keep an authored plan elsewhere or read the written copy back before editing it. The bundle is resumable: a portrait, still, or shot attempt that already exists in the output
directory is reused, so the same command can be run again after a review and only the missing work
is generated. Four flags turn that into a workflow an agent can drive one stage at a time:

```bash
inktofilm produce screenplay.md --plan plan.json --stills-only -o productions/my-film
inktofilm produce screenplay.md --plan plan.json --no-judge -o productions/my-film
inktofilm frames productions/my-film/shots/shot-02-attempt-1.mp4
inktofilm run productions/my-film/suite.json --semantic-results reviewed.json -o productions/my-film/review
inktofilm produce screenplay.md --plan plan.json --no-judge --reshoot shot-02 -o productions/my-film
```

- `--plan PLAN_JSON` uses a production plan the agent wrote itself instead of running a planner.
- `--stills-only` renders the portraits and stills, then stops before any video credit is spent.
  Delete a still that failed review, sharpen its prompt, and run again; the others are kept.
- `--no-judge` shoots without a semantic evaluator: media checks still run, the newest attempt of
  each shot is selected, `suite.json` is written for the selected clips, and `final.mp4` is a plain
  cut. Judging then happens by replaying reviewed results on that suite.
- `--reshoot SHOT_ID` gives one shot a fresh attempt numbered after the ones on disk, and reuses
  everything else. Repeat the flag for more shots.
- `--select SHOT_ID=ATTEMPT` makes an existing attempt the shot's clip when a reviewer prefers it to
  the newest one. Nothing is generated for a selected shot, and it cannot also be reshot.
- `inktofilm frames VIDEO` samples the evenly spaced frames a semantic judge sees, so a reviewer can
  look at exactly the evidence the verdict will cite. `--count` matches the suite's `sample_frames`.

Each video prompt describes only the characters the shot lists under `characters`, which keeps a
single-character shot from acquiring the rest of the cast in its background.

## Reviewing takes by eye and by curve

`inktofilm frames take.mp4` writes the evenly spaced frames a judge would see. `inktofilm motion
take.mp4` prints a motion-energy curve: the mean absolute luminance change between consecutive
frames, averaged per half second (`--bucket` changes the width), with a bar per bucket. It answers
"does this fight have a rhythm" without playing the clip: bursts separated by a lull read as
tempo, a flat line reads as floating, and values near zero mean nothing moved.

`inktofilm music-peak bed.mp3` does the same for sound: it decodes the bed to mono and prints an
RMS level per half second with a bar per bucket, then the start of the loudest bucket. With
`--climax 47.0` it also prints the offset that puts that bar on the film's climax (start the bed
later, or trim its head). A music model asked for "a massive climax at the very end" may peak at
32 s of a 40 s bed and decay after; the curve shows it, and the cut to silence is then placed on
the measured bar rather than where the prompt promised it.

## Never scale a clip to a frame size that changes its aspect ratio

The image and video models this project uses do not return 16:9. At the time of writing they
return 1152 by 768, which is 3:2. An assembly step that ends with `scale=1920:1080` will
therefore stretch every frame horizontally by about eighteen per cent. The distortion is
uniform, so nothing looks obviously broken: backgrounds and props survive it, and the only
place a viewer reliably notices is a face, which reads as slightly too wide. Both the Telewise
and the WatchReader promos shipped with this fault before anyone caught it, and the person who
caught it described it as the people looking a little wide rather than as a technical error.

Scale proportionally and crop instead:

```
scale=1920:1080:force_original_aspect_ratio=increase:flags=lanczos,crop=1920:1080,format=yuv420p
```

Going from 3:2 to 16:9 this keeps the full width and removes a hundred rows from the top and
another hundred from the bottom of a 1280-row intermediate. Where a composition is tight on
headroom, bias the crop upward with `crop=1920:1080:0:(ih-1080)/2-40` rather than accepting a
clipped scalp.

Two habits follow from this. Probe the source before writing any filter, because the model's
output size is not a constant and will change as models change. And whenever a filter names
both dimensions, ask what happens if the input is not already that shape, since ffmpeg will
obey the instruction rather than protect the picture.

## Put AAC in the delivered MP4, never MP3

An assembly that takes the song straight from an MP3 and muxes it into an MP4 with `-c:a copy`
produces a file that probes perfectly: the audio stream is there, its duration matches the
video, and a PCM hash against the source comes out identical. It is still broken as a
deliverable. QuickTime Player, Finder's preview, and Safari do not decode MP3 inside an MP4
container, so on the machine the work is handed to, the film plays in silence with no error
message and nothing in the player to suggest a codec problem. The Yuguotianqing music video
shipped this way: the Telegram cut had been re-encoded to AAC for upload and played fine, the
high quality master kept the original MP3 stream, and the master was reported back as having
no audio at all two days later.

Copying the audio stream is the tempting choice because it is provably lossless, and a
verification step built around hashing the audio will actively reward it. Resist that: the
thing being verified is bit-fidelity, and the thing that matters is whether the file plays.
Encode to AAC on the way out and copy the video stream, which costs nothing in picture
quality and takes seconds on a finished master:

```
ffmpeg -i master-with-mp3.mp4 -map 0:v:0 -map 0:a:0 \
       -c:v copy -c:a aac -b:a 320k -movflags +faststart out.mp4
```

Then confirm it with a decoder that is not ffmpeg, because ffmpeg will happily play back the
exact combination the target platform refuses. On macOS `afinfo out.mp4` is enough: it reports
the data format if CoreAudio can read the track and fails outright if it cannot. Keeping the
MP3 master alongside as an archival copy is fine, as long as the file anyone is asked to watch
is the AAC one.

## Stills, faces, and chained shots

The plan decides these per shot, and the manifest records what each shot actually used.

- `reference_prompt` on a character renders one clean portrait. Every still that includes that
  character is edited from the portrait, which is what holds one face and one costume together across
  the film.
- `still_prompt` on a shot fixes its opening frame as an image before any video credit is spent. The
  shot is then generated from that still.
- `chain_to_next` hands the following shot's still to the video model as this shot's mandated last
  frame, so two clips meet on the same image rather than merely resembling each other. Both shots
  need a still, and the last shot cannot chain.
- `continue_from_previous` opens this shot on a frame taken from the previous shot's selected clip
  instead of on a still of its own: `true` takes the frame 0.4 seconds before the clip ends, a number
  takes it that many seconds before the end (a mid-clip frame is a number around half the previous
  duration). The frame is written to `stills/<shot>-from-<previous clip>.jpg` at the clip's own size,
  so selecting or reshooting the previous take produces a fresh frame rather than reusing a stale
  one, and the manifest records `continued_from`. A continued shot cannot also have a `still_prompt`,
  the first shot cannot continue, and a shot that continues cannot be the end frame of a
  `chain_to_next`. Nothing is grabbed or swapped for a shot whose attempts already exist.
- `face_reference` names the character, or a two-item list of characters, whose photographed faces
  are swapped onto this shot's opening frame, whether that frame is a still or a continuation frame.
  Supply the photos at the command line, never in the plan:

```bash
inktofilm produce screenplay.md --face traveler=~/photos/her.jpg -o productions/my-film
inktofilm produce screenplay.md --plan plan.json \
  --face heroine=~/photos/her.jpg --face hero=~/photos/him.jpg \
  --face-gender heroine=female --face-gender hero=male \
  --face-swap-model easel-ai/advanced-face-swap -o productions/my-film
```

Use it only where the face is large in frame. On a wide shot the face covers too few pixels for the
swap to survive downscaling, and the result reads as a deformed face rather than a likeness. When two
people share the frame, list them in `face_reference` in their left-to-right order: with
`easel-ai/advanced-face-swap` both faces go in one request (declare each with `--face-gender`); with
a single-face model the frame is cut into two vertical strips, each strip is swapped for its own
person, and the strips are laid back in place. The photo goes to the face-swap model and
to nothing else: it is never written into a prompt, never sent to the planner or judge, and never
copied into the bundle. `--no-stills` skips stills, swaps, continuation frames, and chaining entirely
and shoots every shot from text alone.

## Bring your own models

An explicitly selected command can replace each provider:

```bash
inktofilm produce screenplay.md \
  --planner-command "my-llm plan --json" \
  --video-command "my-video-model generate --json" \
  --judge-command "my-vlm judge --json" \
  -o productions/custom
```

The adapters exchange documented JSON through standard input and output. See
[provider protocols](provider-protocols.md) and the
[semantic evaluator protocol](semantic-evaluators.md).

## Evaluate existing video

```bash
inktofilm init
inktofilm run inktofilm.json --output reports/latest
inktofilm run inktofilm.json --semantic-codex --output reports/semantic
inktofilm run inktofilm.json --semantic-claude --output reports/semantic
inktofilm run inktofilm.json --semantic-results reviewed.json --output reports/semantic
```

The runner performs deterministic decode, duration, resolution, frame-rate, codec, black-frame, and
freeze checks. Semantic evaluation is opt-in and attaches sampled frames, scores, rationale, and
provider provenance to each assertion. Suite paths are resolved relative to the suite and may not
escape its directory.

`--semantic-codex` and `--semantic-claude` judge the sampled frames with the locally
authenticated Codex CLI or Claude Code CLI respectively.
`--semantic-results` replays reviewed verdicts from a JSON file, which is how an agent with vision,
such as Claude Code, acts as the judge itself: it samples the same evenly spaced frames, inspects
them, writes the per-case results with its own model named in the provenance, and runs the suite
against that file. The file format is documented in the
[semantic evaluator protocol](semantic-evaluators.md).

Reviewed results can be replayed without a live model:

```bash
inktofilm run suite.json \
  --semantic-results reviewed-results.json \
  --output reports/replay
```

## Compare runs

```bash
inktofilm compare \
  reports/baseline/report.json \
  reports/candidate/report.json \
  -o reports/comparison
```

`compare` returns exit code `1` when a case regresses or disappears. `run` supports `--fail-on never`,
`warn`, `fail`, or `error` for CI thresholds.

## Architecture

```mermaid
flowchart LR
    S[Prompt or screenplay] --> P[Agent planner<br/>Claude Code or Codex]
    P --> G[Video generator]
    G --> V[Shot attempts]
    V --> M[FFmpeg media checks]
    V --> E[Evidence frames]
    E --> J[Semantic judge]
    M --> R[Quality report]
    J --> R
    R -->|targeted correction| G
    R --> A[Editor]
    A --> F[final.mp4]
```

The core keeps provider boundaries narrow: structured planning, shot generation, media probing,
semantic evaluation, reporting, comparison, and editing can evolve independently. Learned judgments
remain auditable and never replace deterministic media checks.

## Development

```bash
python3 -m pip install -e '.[dev,fal]'
ruff check .
pytest -q
```

The real-media test generates healthy and intentionally broken FFmpeg fixtures. Contributions should
add inspectable evidence rather than only another opaque aggregate score. See
[CONTRIBUTING.md](../CONTRIBUTING.md).
