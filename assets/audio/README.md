# Generated audio — prompts and provenance

Every file here was rendered on this machine through **Lemonade** (`127.0.0.1:13305`), via
`POST /api/v1/audio/generations`. The three music beds use model `ACE-Step-Music` (ACE-Step 1.5,
GGUF, backend `acestep:rocm`); the cue bank in `sfx/` uses `ThinkSound-SFX` (GGUF, backend
`thinksound:rocm`). **A generated file is only reproducible from its prompt and model**, so both
travel with the file, section by section below.

## The one thing the API did not honour

Every request asked for a different duration (45 s / 60 s / 20 s) and **every response was 30 s**
of 48 kHz stereo 24-bit PCM. The durations below are what was *received*, not what was asked. The
prompts were honoured — the three files have three different hashes.

## The tracks

| file | received | prompt (verbatim) |
| --- | --- | --- |
| `dungeon-ambience.ogg` | 30 s | `low synth drone and distant stone-room reverb, 50 bpm, dark and patient, sparse dungeon underscore with slow filtered pulses, no drums, no melody, no vocals, instrumental` |
| `title-theme.ogg` | 30 s | `low brass and slow strings with a distant choir, 70 bpm, ominous and stately, dark fantasy title theme, no drums, no vocals, instrumental` |
| `possession-sting.ogg` | 30 s | `short low strings swell with a muted heartbeat pulse, 90 bpm, tense and confined, brief underscore sting, no melody, no vocals, instrumental` |

## The sound cues (`sfx/`) — rendered one-shots, not oscillators

**Model and endpoint.** All 17 files were rendered with `ThinkSound-SFX` (GGUF, backend
`thinksound:rocm`) on the same `POST /api/v1/audio/generations`. ACE-Step was probed first: on this
server build it now honours short durations (a 1.0 s request returned 1.04 s), but every take was a
continuous musical texture rather than an isolated effect. ThinkSound-SFX produced the short
transients a cue needs, so it is the model of record here. Both models are local; no network model
and no new dependency was used.

**What the API did not honour for these.** Every request asked for a different duration (0.8 s to
1.6 s) and **every ThinkSound response was 1.021678 s** of 44.1 kHz stereo 16-bit PCM. The prompts
were honoured — the 17 files have 17 different hashes.

**The trim method (the part that makes a one-shot).** Each take was decoded to 48 kHz mono, the
first 5 ms window above −40 dBFS RMS was located, and the cut starts 5 ms before it. The kept region
is the short length below, peak-normalised to −1 dBFS (gain capped at +24 dB), with a 3 ms fade-in
and a 20 ms fade-out, then encoded to mono 48 kHz Vorbis q4 with `ffmpeg`. A Vorbis decode can
overshoot the target to 0 dBFS; the mix clause treats every file as full scale, so its headroom
bound is not a codec measurement. The `.wav` takes are sources only (gitignored, like the beds'
24-bit originals); the page loads the `.ogg` files.

| file | requested | received | shipped | prompt (verbatim) |
| --- | --- | --- | --- | --- |
| `sfx/dig-start.ogg` | 0.8 s | 1.021678 s | 0.120 s | `single short digging sound effect, one shovel scrape into dirt and stone, quick dry close foley, no music, no melody, no drums, no vocals` |
| `sfx/dig-done.ogg` | 0.9 s | 1.021678 s | 0.180 s | `single short stone block crumbling and settling into place, one low rocky thud, dry dungeon foley, no music, no melody, no drums, no vocals` |
| `sfx/gold-in.ogg` | 0.8 s | 1.021678 s | 0.220 s | `single short bright coin ping, one metallic gold coin ding, close and clean, no music, no melody, no drums, no vocals` |
| `sfx/wage-out.ogg` | 0.8 s | 1.021678 s | 0.160 s | `single short coins paid out, a few gold coins clicking into a hand, one quick metallic clink, no music, no melody, no drums, no vocals` |
| `sfx/heart-hit.ogg` | 1.0 s | 1.021678 s | 0.280 s | `single heavy punch impact on flesh and stone, one deep low thud, close foley, no music, no melody, no drums, no vocals` |
| `sfx/body-lost.ogg` | 1.1 s | 1.021678 s | 0.350 s | `single short dark descending fall, a body collapsing with one low thud, close foley, no music, no melody, no drums, no vocals` |
| `sfx/body-levelled.ogg` | 1.1 s | 1.021678 s | 0.450 s | `single short rising magical chime, one bright ascending sparkle level-up flourish, no music, no melody, no drums, no vocals` |
| `sfx/carry-start.ogg` | 0.8 s | 1.021678 s | 0.150 s | `single short leather glove grabbing and lifting a body, one quick cloth and leather rustle, no music, no melody, no drums, no vocals` |
| `sfx/carry-end.ogg` | 0.8 s | 1.021678 s | 0.180 s | `single short body set down on stone, one soft low drop, close foley, no music, no melody, no drums, no vocals` |
| `sfx/alarm-fired.ogg` | 1.4 s | 1.021678 s | 0.700 s | `single alarm bell strike, one bright metallic warning bell with a short ring, no music, no melody, no drums, no vocals` |
| `sfx/spike-hit.ogg` | 0.9 s | 1.021678 s | 0.200 s | `single short metal spike stabbing into flesh and stone, one sharp low thud, no music, no melody, no drums, no vocals` |
| `sfx/boulder-hit.ogg` | 1.2 s | 1.021678 s | 0.372 s | `single heavy boulder impact rolling over stone, one deep rocky crash, close foley, no music, no melody, no drums, no vocals` |
| `sfx/claim-contested.ogg` | 1.1 s | 1.021678 s | 0.400 s | `single short tense warning drone hit, one low dissonant stone room pulse, ominous close foley, no music, no melody, no drums, no vocals` |
| `sfx/wave-landed.ogg` | 1.2 s | 1.021678 s | 0.550 s | `single heavy monster wave landing, one deep impact with a low rumble, no music, no melody, no drums, no vocals` |
| `sfx/room-built.ogg` | 1.0 s | 1.021678 s | 0.400 s | `single short stone construction sound, one heavy block settling into place with a solid click, no music, no melody, no drums, no vocals` |
| `sfx/room-lost.ogg` | 1.0 s | 1.021678 s | 0.400 s | `single short stone structure collapsing, a few rocks falling with one low crumble, no music, no melody, no drums, no vocals` |
| `sfx/seat-out.ogg` | 1.6 s | 1.021678 s | 0.800 s | `single long low defeat gong, one deep ominous gong hit with a fading tail, no music, no melody, no drums, no vocals` |

**Wall clock.** The 17 shipped takes rendered in **68 s** (3–4 s each, after a 15.7 s model load and a
56 s first-call warm-up probe). The ACE-Step probe that established its one-shot behaviour took
108 s for the first call and 41 s for its 17 short takes; those takes were not shipped.

## Why the ambience bed asks for no melody

A stem that resolves audibly cannot loop cleanly. The dungeon bed sits under a match for as long as
the player keeps playing, so it asks for a **steady, sparse texture with no melody and no drums** —
the same negative clause the film pipeline found necessary, because without it the model adds
percussion that fights whatever sits above it.

## Format

- `.ogg` (Vorbis q4) — what the game loads, ~400 KB each.
- `.wav` (the 24-bit originals, 8.6 MB each) — kept for re-encoding; **not** loaded by the page.
- `dungeon-ambience-16.wav` — a 16-bit fallback if a browser refuses Vorbis.
- `sfx/*.ogg` — the cue bank: 48 kHz **mono** Vorbis q4, 5 167–11 045 bytes per cue (120 199 bytes
  total). The trimmed `.wav` takes are gitignored sources, like the beds' originals.

## Regenerating

```
lemonade.exe load ACE-Step-Music          # run in the background; it re-verifies ~10 GB of weights
curl -s -m 420 -X POST http://127.0.0.1:13305/api/v1/audio/generations \
  -H "Content-Type: application/json" \
  -d '{"model":"ACE-Step-Music","prompt":"<instruments, tempo, mood, what it must not contain>"}' \
  --output out.wav
ffmpeg -y -i out.wav -c:a libvorbis -q:a 4 out.ogg
```

For the cue bank, load `ThinkSound-SFX` instead and use the prompt from the table above. It ignores
the requested duration and always returns 1.021678 s, so the transient still has to be cut:

```
ffmpeg -y -ss <onset-minus-5ms> -i take.wav -t <cue-seconds> \
  -af "volume=<gain-to--1dBFS>,afade=t=in:st=0:d=0.003,afade=t=out:st=<seconds-minus-20ms>:d=0.02" \
  -ac 1 -ar 48000 -c:a libvorbis -q:a 4 sfx/<kind>.ogg
```
