# Flowing Chords · lpwex

A browser synth that glides from chord to chord without stopping, playable from your keyboard.

**Live demo:** https://lpwex.github.io/flowing-chords/

## Features
- 8-voice continuous chord glide, 11 sounds
- Chord sequencer; record chords note by note (saved in your browser)
- Oscilloscope view
- English, Turkish, Spanish, German, French
- Reset button to restore the default chord progression and settings (clears saved browser data)

## Controls
| Key | Action |
|---|---|
| A S D F G H J K L ; \' | White keys (Ş İ on Turkish Q) |
| W E T Y U O P | Black keys |
| Z / X | Octave down / up |
| 1–9, 0 | Chord type (chord glide mode) |
| Enter | Add recorded chord |
| Space | Mute (chord glide mode) |

## Tech
A single HTML file: vanilla JavaScript, Web Audio API, Canvas. No build step. Fonts load from Google Fonts.

## License
MIT
