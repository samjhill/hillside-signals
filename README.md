# Hillside Signals

Recognize what your coding agent needs while you’re looking at a different window. Each event has its own short musical phrase in two pitches. The rhythm and direction stay the same.

[Listen to the cues](https://hillside.llc/signals/) · [Download version 1.0.0](https://github.com/samjhill/hillside-signals/archive/refs/tags/v1.0.0.zip)

| What happened | What you’ll hear | CESP event |
| --- | --- | --- |
| Done | Three notes climbing | `task.complete` |
| Your input is needed | Two evenly spaced notes at the same pitch | `input.required` |
| Something failed | Three notes falling into a low register | `task.error` |
| Session opened | A quick rising fifth | `session.start` |
| Session closed | A falling fourth with a longer tail | `session.end` |
| Request accepted | One soft knock | `task.acknowledge` |
| Limit reached | Three low knocks | `resource.limit` |
| Still working | A short up-and-back pattern | `task.progress` |
| Too many prompts | Four quick steps down | `user.spam` |

## Try it with PeonPing

With [PeonPing](https://github.com/PeonPing/peon-ping) installed, unzip the download and open a terminal in the folder that contains `openpeon.json`. On macOS or Linux run

```sh
peon packs install-local .
peon packs use hillside-signals
```

To use this sound only for a particular project, run `peon packs bind hillside-signals` in that project’s directory instead of switching the default. Your adapter and settings determine which events play. To undo a project binding, run `peon packs unbind` in that directory.

## Files and license

18 original, procedurally synthesized mono PCM WAVs, 48 kHz, 16-bit. Each lasts less than a second. The [CESP 1.0 manifest](openpeon.json) includes a SHA-256 digest for each file. No scripts, recordings, voices or third-party samples are included.

The [MIT license](LICENSE) covers this repository, including its audio. Keep the notice with copies.

## More sounds from Hillside

If you work across several projects, [Pocket Tones](https://hillside.llc/signals/#projects) offers four additional sound palettes for a one-time $5. The free Hillside Signals pack works on its own. Pocket Tones has a separate commercial license.
