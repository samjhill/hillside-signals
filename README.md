# Hillside Signals

Recognize what your coding agent needs while you’re looking at a different window. Each event has its own short musical phrase in two pitches. The rhythm and direction stay the same.

[Listen to the cues](https://hillside.llc/signals/) · [Download the free pack](https://github.com/samjhill/hillside-signals/releases/download/v1.0.0/hillside-signals.zip) · [Use with Codex](#codex-project-install-with-json-output)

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

## Claude Code on Mac

Want to know when to come back to the terminal? The optional [Mac plugin](plugins/hillside-signals/) uses three cues from this pack. It plays a rising phrase when a turn ends, a double knock for a waiting permission or input form, and a falling phrase for an API error. A finished turn can still have more work to do.

[Review the hooks](plugins/hillside-signals/hooks/hooks.json) before installing. They only run the Mac audio player with local WAVs. From a project directory, use a current Claude Code CLI (tested with 2.1.337).

```sh
claude plugin install hillside-signals --marketplace samjhill/hillside-signals --scope local
```

This adds a catalog to your Claude preferences and enables the plugin locally for this project. Restart Claude Code, then use the Installed tab in `/plugin` to turn it off or remove it. Waiting alerts can take a few seconds and may be skipped if you respond promptly. Avoid running two sound plugins for the same events.

[Try one session without installing](https://hillside.llc/signals/#claude-code) · [Compare four project styles for $5 total](https://hillside.llc/signals/#projects)

## Add sounds to an app with a coding assistant

This repository also works as an [Agent Skill](SKILL.md). It includes the audio, a checksum for every file and the license. No API key or payment is needed.

Check `node --version` first. The tested [skills CLI](https://skills.sh/docs) version 1.10.1 requires Node.js 22.20.0 or newer. With an older version, use the manual ZIP below. Otherwise, run this in your project and choose your coding assistant.

```sh
npx skills add hillside.llc --skill hillside-signals
```

For a manual install, [download the skill ZIP](https://hillside.llc/signals/hillside-signals-skill.zip) and extract the contents into a folder called `hillside-signals`. Put that folder in your project’s skills directory. The PeonPing download above is the original audio pack.

Try this request after installing.

> Use $hillside-signals to play a quiet rising sound after a successful save and a falling sound if it fails. Keep the visual confirmation and honor mute. Include the license and test that a second render does not replay the sound.

### Codex project install with JSON output

For an automated setup, use the GitHub source. The skills CLI version tested here supports JSON output for GitHub and rejects it for the domain command above.

After the project owner approves the install, run this in the project directory. The `-y` flag skips confirmation.

```sh
npx skills@1.10.1 add samjhill/hillside-signals --skill hillside-signals -a codex --copy -y --json
```

Read the JSON array on standard output. Check for `"name": "hillside-signals"`, `"status": "installed"` and `"scope": "project"`. The command copies the skill into `.agents/skills/hillside-signals/` and updates `skills-lock.json`. The copy includes the Mac plugin files. Enabling that plugin is a separate step.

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

The one-time purchase includes 48 WAVs plus four PeonPing packs and four Claude Code plugins for Mac made from those sounds. The paid files can be embedded in finished work. Keep them out of public source repositories and standalone sound libraries.
