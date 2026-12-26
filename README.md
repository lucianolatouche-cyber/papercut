# papercut

**Vox-style paper-collage documentaries, made with Claude and rendered on your own computer.**

One topic in, one finished vertical short out: halftone cut-outs that fill the frame, layered paper worlds, headlines and captions that build word by word with the voice, rubber stamps, maps, typewriter documents, stop-motion on twos and paper sound effects. No video or image model. The required ElevenLabs narration may use credits.

![Frames from the Apollo 13 example](docs/frames-v2.jpg)

<p>
<img src="docs/demo-headline.gif" width="240" alt="An astronaut cut-out rises into frame and headline strips land on each spoken phrase">
<img src="docs/demo-words.gif" width="240" alt="A sentence printed word by word in two typefaces, with a highlighter swipe">
<img src="docs/demo-board.gif" width="240" alt="Photos fly onto an evidence board, get pinned and joined with red string">
</p>

## How it works

AI video tools invent the picture, and every clip costs credits. papercut builds the picture instead, from real archive photos and code:

1. **Claude** checks the facts, writes a 10-14 beat script and picks the photos.
2. **Wikimedia Commons** supplies the photos. Only public domain and CC0 by default; every photo is credited automatically.
3. **rembg** removes the background, then the engine prints it as halftone dots on paper, cuts a scissor border, adds a misregistered colour offset and a real shadow.
4. The engine prints the **paper world** behind it from a seed: a newspaper page set from your own title and script, a sky with drifting paper clouds, a night sky with a cut-out moon, white paper, grids and blueprint marks. Torn strips cross the frame behind the subject.
5. **ElevenLabs** verifies that Luciano’s exact voice is accessible, then reads the script in that voice. **faster-whisper** times every word, so headline strips, giant letters, hand-written notes and caption chips each land on the word being spoken.
6. **HyperFrames** animates it as HTML: subjects rise from the bottom of the frame, every piece slides, drops or stamps in at 12 poses a second, boils a pixel like a real animation table, and keeps pushing in after it lands.
7. **Real sound.** Paper slides, card landings, book thuds and clicks are real recordings (Kenney, CC0); whooshes and low hits come from Earshot (MIT). Every flying piece gets a whoosh, every word that pops on gets a click,; any local soundtrack you supply ducks under narration. Mixed to -14 LUFS.
8. **Motion like a camera.** Pieces are motion-blurred while they fly, scenes change with blurred whip-pans, and soft window light drifts across the paper.

Everything that ships in the video is either generated from a seed or free to use. Nothing is rented.

## Install

You need Python 3.10+, Node 18+, FFmpeg and git.

```bash
git clone https://github.com/basharmokdad/papercut
cd papercut
./setup.sh          # macOS / Linux
# or on Windows:
powershell -ExecutionPolicy Bypass -File setup.ps1
```

Setup makes a Python venv in `.venv`, installs the libraries, downloads the Kokoro voice model (~330 MB) to `~/.papercut/kokoro`, and fetches the map data and animation library into `engine/data`.

To use it as a Claude Code skill, link or copy the folder into your skills folder:

```bash
ln -s "$(pwd)" ~/.claude/skills/papercut
```

Then ask Claude: *"Make a papercut video about the first computer bug."*

## Narration

Papercut always uses Luciano’s ElevenLabs voice (`XRmUc1vEvnClNWrb8yWC`). Set `ELEVENLABS_API_KEY` in your local environment before running `make`. The key must have permission to read the voice and generate speech. Never include it in a story file or commit it.

Every build verifies the exact voice with ElevenLabs before narration, image processing, or cache reuse. A missing key, denied access, mismatched voice, or service error stops the build. Papercut never switches to another voice. The verification call does not generate speech; generating narration sends the script to ElevenLabs and can use credits. Visual edits reuse the verified take.

Remove old `voice` or `voice_file` fields from existing stories. If supplied, `voice_provider` must be `elevenlabs` and `elevenlabs_voice_id` must be the exact ID above. Prior narration caches are not reused.

## Use it by hand

```bash
mkdir my-film && cd my-film
../.venv/bin/python ../engine/papercut.py search "Grace Hopper" sheet.png   # find photos, look at sheet.png
# write story.json (see examples/ and SKILL.md)
../.venv/bin/python ../engine/papercut.py make story.json                   # build
../.venv/bin/python ../engine/papercut.py sheet story.json                  # one still per beat, in snaps/
../.venv/bin/python ../engine/papercut.py snap story.json 3.2,7.5           # or stills at exact seconds
../.venv/bin/python ../engine/papercut.py make story.json --render          # render the MP4
```

Each film is one `story.json`: the images and a list of beats. A beat is one line of narration plus one scene: `hero`, `kinetic`, `scene`, `photo`, `duo`, `number`, `document`, `timeline`, `quote` or `map`. Any scene can add a world (`bg`), a torn strip (`band`), a `headline`, giant `letters`, `tags` and hand-written `notes`. The full reference and the five rules that make it look right are in [SKILL.md](SKILL.md).

## Editorial backgrounds and soundtracks

Omit `bg` for neutral grunge white, or use a story-level `"bg"` with per-beat overrides. Base options: `plain-white`, `grunge-white`, `grid-fine`, `grid-coarse`, `grid-dot`, `blueprint`, and `mechanical`. Aliases `white`, `white-grunge`, and `grid` are also accepted. Legacy `rings-*` names render as paper, grid, or blueprint backgrounds, not spirals.

### Animove-inspired backgrounds

These are native, seeded drawings; no external dependency or private assets are required. Use `animove-` followed by any of these preset names:

- Paper and print: `paper-texture`, `noise-field`, `halftone-field`, `newspaper-grain`, `warm-newsprint`, `linen-fiber`, `ink-wash`, `risograph-speckles`, `cut-paper-fibers`, `microfilm-scratches`.
- Grids: `subtle-grid`, `technical-blueprint-grid`, `engineering-grid`, `carbon-copy-grid`, `coordinate-grid`, `isometric-grid`, `drafting-paper`.
- Technical drawings: `architecture-lines`, `dimension-lines`, `measurement-marks`, `technical-numbers`, `blueprint-annotations`, `construction-guides`, `section-cut-lines`, `schematic-lines`.
- Abstract fields: `abstract-map-texture`, `topographic-lines`, `radial-gradients`, `contour-lines`, `soft-blob-background`, `data-dot-field`, `vintage-infographic-collage`, `security-guilloche`.

### Local soundtrack

There is no default music. Supply only audio you own or have permission to use, stored locally beside the story or given by absolute path. No URLs, bundled presets, or account credentials are required for this soundtrack input. It does not change the separate ElevenLabs voice requirement.

```json
{
  "bg": "grunge-white",
  "soundtrack": [
    {"file": "audio/part-a.mp3", "start": 5, "duration": 18},
    "audio/part-b.wav"
  ],
  "music_gain": 0.16,
  "duck_db": -8,
  "soundtrack_crossfade": 0.28
}
```

For one track, set `"soundtrack": "audio/song.mp3"`. For multiple tracks, use a list; repeat entries to set your preferred order. Start and duration are optional seconds. The list cycles to cover the full film, joins overlap, and music ducks under speech. Short edge fades avoid clicks. Existing `music` file paths still work; replace old bundled names with local audio or remove the field.

## Examples

| Film | Scenes it shows off |
|---|---|
| [The first computer bug](examples/01-first-bug/story.json) | the real 1947 logbook, ransom-letter numbers, timeline |
| [Apollo 13](examples/02-apollo-13/story.json) | the full new look: full-frame cut-outs, newspaper and night-sky worlds, building headlines, word-by-word sentences, notes with arrows |
| [The Mona Lisa theft](examples/03-mona-lisa/story.json) | paper maps with pins, police report with a redaction bar |
| [ENIAC's six programmers](examples/04-eniac/story.json) | typed name list, stamps, hall-of-fame number |

A 40-second film renders in a few minutes on a normal PC.

## Limits

- Narration requires access to the pinned ElevenLabs voice and an internet connection, even when a take is cached.
- It is only as good as the photos: dark or busy photos cut badly. `pieces.jpg` shows every cut-out before you render.
- It makes 9:16 shorts first; 16:9 works but its layouts are less tuned.

## Credits

Built by [Web Lab](https://instagram.com/weblabai). Open-source parts and their licences are listed in [CREDITS.md](CREDITS.md). Code: MIT.
