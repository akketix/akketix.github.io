# Generated audio — prompts and provenance

Every track here was rendered on this machine through **Lemonade** (`127.0.0.1:13305`), model
`ACE-Step-Music` (ACE-Step 1.5, GGUF, backend `acestep:rocm`), via
`POST /api/v1/audio/generations`. **A generated bed is only reproducible from its prompt**, so the
prompt travels with the file.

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

## Why the ambience bed asks for no melody

A stem that resolves audibly cannot loop cleanly. The dungeon bed sits under a match for as long as
the player keeps playing, so it asks for a **steady, sparse texture with no melody and no drums** —
the same negative clause the film pipeline found necessary, because without it the model adds
percussion that fights whatever sits above it.

## Format

- `.ogg` (Vorbis q4) — what the game loads, ~400 KB each.
- `.wav` (the 24-bit originals, 8.6 MB each) — kept for re-encoding; **not** loaded by the page.
- `dungeon-ambience-16.wav` — a 16-bit fallback if a browser refuses Vorbis.

## Regenerating

```
lemonade.exe load ACE-Step-Music          # run in the background; it re-verifies ~10 GB of weights
curl -s -m 420 -X POST http://127.0.0.1:13305/api/v1/audio/generations \
  -H "Content-Type: application/json" \
  -d '{"model":"ACE-Step-Music","prompt":"<instruments, tempo, mood, what it must not contain>"}' \
  --output out.wav
ffmpeg -y -i out.wav -c:a libvorbis -q:a 4 out.ogg
```
