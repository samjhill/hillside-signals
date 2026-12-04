# hillside-signals

Hear distinct cues for turn completion, waiting prompts and API errors in Claude Code on macOS.

For the Claude Code terminal on macOS. Tested with CLI 2.1.337. For a single session, start Claude Code in a project with `claude --plugin-dir "/absolute/path/to/hillside-signals"`, replacing the quoted path with this plugin folder. Leave the flag off next time to turn it off. If you installed via the catalog, use the Installed tab in `/plugin` to disable or remove it.

| Trigger | Meaning | File |
| --- | --- | --- |
| Stop | Claude finished a turn, even a short one | done.wav |
| Notification | A permission or supported input form is still waiting | waiting.wav |
| StopFailure | A turn ended with an API error | error.wav |

In the terminal, Claude can wait about six seconds before sending a notification and skip it if you respond. A normal question in chat may only make the turn-end sound. Finishing a turn does not guarantee a successful task. Failed shell commands alone do not trigger StopFailure.

Review [the three hooks](hooks/hooks.json) before use. Each calls Apple's local `/usr/bin/afplay` directly with one packaged WAV. There is no shell script, network call or permission decision in these hooks. Use only one sound plugin per session. Avoid enabling another player for the same events. Mute via macOS or disable the plugin. Managed settings can prevent hooks from running.

Install for the current project from its directory with the following command. It adds a catalog to your Claude preferences. Restart Claude Code after installation.

```sh
claude plugin install hillside-signals --marketplace samjhill/hillside-signals --scope local
```

These three sounds are free under the [MIT license](LICENSE). To distinguish projects by ear, [compare four optional Pocket Tones styles for $5 total](https://hillside.llc/signals/#projects).
