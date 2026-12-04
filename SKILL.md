---
name: hillside-signals
description: Add short, wordless notification sounds to an app, developer tool or game using the bundled MIT WAVs. Use when someone requests audible feedback for success, a question, an error or another UI event, or wants to set up Hillside Signals in an existing PeonPing installation.
license: MIT
---

# Hillside Signals

The audio is already here. Resolve [openpeon.json](openpeon.json), [LICENSE](LICENSE) and the `sounds/` folder relative to this file. Each event has a lower and higher take of the same phrase. Each WAV is mono, 16-bit PCM at 48 kHz, under one second long.

## Choose the smallest set

Honor the user's choice. For an unspecified take, use the first for consistency. For repeated interactions, alternate only if variation is wanted.

| Interaction | Manifest category | Sound |
| --- | --- | --- |
| Success or finished task | task.complete | Three rising notes |
| Waiting for a person | input.required | Two notes of equal pitch |
| Failed task | task.error | Three falling notes |
| Action accepted | task.acknowledge | One soft knock |
| Open or start | session.start | Quick rising fifth |
| Close or end | session.end | Falling fourth |
| Quota reached | resource.limit | Three low knocks |
| Progress milestone | task.progress | Short up and back |
| Slow down | user.spam | Four quick steps down |

## Embed in a project

1. Use the project's existing audio and asset conventions. For each requested cue, read the entry in `categories[event].sounds` from the manifest. Use its relative `file` and verify its SHA-256 against `sha256` before copying. If a file is missing or the digest differs, stop using it and report the mismatch.
2. Copy only the selected WAVs and include the bundled MIT notice in the project's distributed notices or beside the assets. Preserve existing files. A customer-supplied library can have a different license.
3. Trigger once per real state change. For example, play a save confirmation after the save succeeds. Avoid repeats from re-renders or polling. Keep visual feedback intact, honor mute and start at low volume. In a browser, handle blocked playback without interrupting the action.
4. Test the event, failure path, mute and duplicate handling. Report the cues and notice added, tests run and anything that still needs a listening check.

## Use as an existing PeonPing sound pack

Only for a requested PeonPing setup, check that the installed CLI supports `peon packs install-local`. Use the directory containing this file as the source. Avoid overwriting another pack. Use `peon packs bind hillside-signals` from the requested project for local scope, or `peon packs use hillside-signals` only when the user wants a new default. Verify with `peon packs list` and, for a project binding, `peon packs bindings`. Report the prior selection and how to revert it.

No network access, purchase, custom hook or global setting is needed to embed these WAVs in an app.
