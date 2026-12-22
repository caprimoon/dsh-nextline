# dsh-nextline

After a turn ends, the current session's model drafts what you are likely to say next: one line of ghost text in the composer. Enter takes it into the input; a second Enter sends it.

> `dsh-nextline` is a fork of [mantonlove/dsh-saynext](https://github.com/mantonlove/dsh-saynext) 0.2.4 (version `0.2.5-fork.5`) that keeps only the next-line suggestion and drops the statistics panel and the feedback upload. See [FORK.md](FORK.md) for the details.

## What it does

- **Suggestions only**: ghost text, Tab to cycle candidates, Enter to take, prefix completion — same behaviour as upstream.
- **No statistics panel**: the conversation has no stats tab, and no per-turn comparison data is recorded locally.
- **No upload**: upstream's feedback endpoint is removed, together with its switch, privacy section and consent prompts. Nothing is sent to any third party.
- **Configuration lives on the bundle page**: Plugins → dsh-nextline, directly below the description.
  - **Model**: defaults to the current session's model (reuses its model and request header, no context re-read); a fixed `provider` + `model` is optional.
  - **Candidates**: 1–5, default 2. The host slices candidates by it and the prompt's last line follows.

## Install

Add this index in DSH (**Plugins → Discover → Add index source**) and search `dsh-nextline`:

```
https://caprimoon.github.io/dsh-plugin-index/index.json
```

Or install straight from the repository (needs a working pnpm / DSH runtime on the machine):

```
dsh plugin add github:caprimoon/dsh-nextline#v0.2.5-fork.5
```

## Where settings are stored

The bundle page writes this profile's `cordis.patch.yml`. The fields are `volatile`: saving takes effect immediately without restarting the plugin, and survives a DSH restart.

```yaml
- id: saynext
  name: dsh-nextline
  config:
    nCandidates: 2
    modelSource: session   # session | fixed
    provider: ''           # used when modelSource: fixed
    model: ''
```

The remaining gates (`enabled`, `cooldownMs`, `minTranscriptChars`, `timeoutMs`, `reasoningEffort`) can still be edited in the same block.

## Data and privacy

- One generation sends the recent conversation summary to the model provider configured for that session in DSH — the same credentials and terms the session already uses.
- Suggestion text reaches the UI through one internal host configuration channel; it is never written into the project directory or into the settings document, and the host keeps a single startup cache so a restart still shows the last suggestion.
- The diagnostic log records session ids, turn numbers, model and status lines only, never message text; set `DSH_SAYNEXT_TRACE=0` to disable it.

## Development

- Host changes (`lib/index.js`) need a DSH restart; UI-only changes (`lib/client.js`) only need a window refresh.
- No build step: `lib/client.js` is the runtime file.

License: MIT (upstream).
