# dsh-saynext (local fork)

After a turn ends, the current session's model drafts what you are likely to say next: one line of ghost text in the composer. Enter takes it into the input; a second Enter sends it.

> Fork of [mantonlove/dsh-saynext](https://github.com/mantonlove/dsh-saynext) 0.2.4, version `0.2.5-fork.4`. See [FORK.md](FORK.md) for what changed.

## What this fork does

- **Suggestions only**: ghost text, Tab to cycle candidates, Enter to take, prefix completion — same behaviour as upstream.
- **No statistics view**: the conversation no longer carries a stats tab, and no per-turn comparison data is recorded locally.
- **No upload**: the feedback endpoint is gone, along with its switch and consent prompts. Nothing is sent to any third party.
- **Configuration lives on the bundle page**: Plugins → dsh-saynext, directly below the description.
  - **Model**: defaults to the current session's model (reuses its model and request header, no context re-read); a fixed `provider` + `model` is optional.
  - **Candidates**: 1–5, default 2. The host slices candidates by it and the prompt's last line follows.

## Where settings are stored

The bundle page writes this profile's `cordis.patch.yml`. The fields are `volatile`: saving takes effect immediately without restarting the plugin, and survives a DSH restart.

```yaml
- id: saynext
  name: dsh-saynext
  config:
    nCandidates: 2
    modelSource: session   # session | fixed
    provider: ''           # used when modelSource: fixed
    model: ''
```

The remaining gates (`enabled`, `cooldownMs`, `minTranscriptChars`, `timeoutMs`, `reasoningEffort`) can still be edited in the same block.

## Data and privacy

- One generation sends the recent conversation summary to the model provider configured for that session in DSH — the same credentials and terms the session already uses.
- Suggestion text reaches the UI through the host's `saynext.hint` channel; it is not written into the project directory, and the settings file keeps only a mirror at `~/.dsh/saynext/cache.json` (mode 0600).
- `~/.dsh/saynext/trace.log` records session ids, turn numbers, model and status lines only, never message text; set `DSH_SAYNEXT_TRACE=0` to disable it.

License: MIT (upstream).
