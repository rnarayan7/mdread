# mdread

Read your markdown notes aloud with ElevenLabs. Pair an `fzf` picker with `glow` previews, and pipe selected files through a small synth-and-cache script that hits ElevenLabs and plays the result with `afplay`.

## Install

```sh
brew install fzf glow pandoc
pip3 install elevenlabs
git clone https://github.com/<you>/mdread.git
ln -s "$PWD/mdread/bin/mdread" ~/bin/mdread
ln -s "$PWD/mdread/bin/tts-play" ~/bin/tts-play
export ELEVENLABS_API_KEY=...   # add to your shell rc
```

macOS only — playback uses `afplay`.

## Use

```sh
mdread             # fzf picker over .md files in cwd
mdread file.md     # speak a file directly
```

Inside the picker:

| key      | action                                  |
| -------- | --------------------------------------- |
| `enter`  | open the file in `glow`                 |
| `ctrl-t` | speak in the background                 |
| `ctrl-o` | open in `glow` and speak in parallel    |
| `ctrl-s` | stop current playback                   |
| `ctrl-r` | force re-synthesis (ignore cache)       |

## Cache

Synthesized audio is cached at `~/.cache/mdread/<hash>.mp3`, keyed by the stripped plaintext plus voice and model. Re-listens are free.

## Env

| var                 | default                       |
| ------------------- | ----------------------------- |
| `ELEVENLABS_API_KEY`| required                      |
| `MDREAD_VOICE_ID`   | `21m00Tcm4TlvDq8ikWAM` (Rachel) |
| `MDREAD_MODEL`      | `eleven_multilingual_v2`      |
| `MDREAD_CACHE`      | `~/.cache/mdread`             |

To browse voices and grab an ID: https://elevenlabs.io/app/voice-library
