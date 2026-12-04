# Hillside Signals

Recognize what your coding agent needs while you’re looking at a different window. Each event has its own short musical phrase in two pitches. The rhythm and direction stay the same.

[Listen to the cues](https://hillside.llc/signals/) · [Download the free pack](https://github.com/samjhill/hillside-signals/releases/download/v1.0.0/hillside-signals.zip)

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

## Add sounds to an app with a coding assistant

This repository also works as an [Agent Skill](SKILL.md). It includes the audio, a checksum for every file and the license. No API key or payment is needed.

In your project, use the [skills CLI](https://skills.sh/docs) and choose a project install with your preferred coding assistant.

```sh
npx skills add samjhill/hillside-signals --skill hillside-signals
```

For a manual install, [download the skill ZIP](https://github.com/samjhill/hillside-signals/archive/refs/heads/main.zip), unzip it and rename the folder `hillside-signals`. Put that folder in your project’s skills directory. The PeonPing download above is the original audio pack.

Try this request after installing.

> Use $hillside-signals to play a quiet rising sound after a successful save and a falling sound if it fails. Keep the visual confirmation and honor mute. Include the license and test that a second render does not replay the sound.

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

## When you want a different sound for each project

Hillside Signals is free and complete. If you run several projects at once, [compare the four Pocket Tones styles](https://hillside.llc/signals/#projects). You can use soft Felt cues for one repository and bright Glass chimes for another.

[Get Pocket Tones for $5 on Stripe](https://buy.stripe.com/dRmdR92vg1g16dX74R7AI00?client_reference_id=hillside_skill_readme_v1) · [See the commercial license](https://hillside.llc/pocket-tones/license.txt)

The one-time purchase includes 48 WAVs and four PeonPing packs made from those sounds. The paid files can be embedded in finished work. Keep them out of public source repositories and standalone sound libraries.
