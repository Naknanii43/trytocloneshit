**Reedstorm** is a saxophone effects rack (VST3, AU and Standalone) that listens to what you play.

### Downloads
| System | File | Formats |
|---|---|---|
| macOS (Apple Silicon + Intel) | `Reedstorm-macOS-universal.zip` | VST3, AU, Standalone app |
| Windows 10/11 (64-bit) | `Reedstorm-Windows-x64.zip` | VST3, Standalone |
| Linux (64-bit) | `Reedstorm-Linux-x64.zip` | VST3, Standalone |

### Install
- **macOS:** copy `Reedstorm.vst3` to `~/Library/Audio/Plug-Ins/VST3/` and `Reedstorm.component` to `~/Library/Audio/Plug-Ins/Components/`. The build is not signed by Apple, so run this once in Terminal:
  `xattr -dr com.apple.quarantine ~/Library/Audio/Plug-Ins/VST3/Reedstorm.vst3 ~/Library/Audio/Plug-Ins/Components/Reedstorm.component`
- **Windows:** copy `Reedstorm.vst3` to `C:\Program Files\Common Files\VST3\`.
- **Linux:** copy `Reedstorm.vst3` to `~/.vst3/`.

Then rescan plug-ins in your DAW. Each zip also contains `INSTALL.txt`.

### What's inside
- **PLAY screen:** 16 Worlds, a Transform pad (sax → synth, clean → chaos), Space, Tone, Harmony, Freeze and a one-button looper.
- **EDIT:** 24 modules, including a pitch tracker and tuner, in-key harmonizer, tracking synth, octaver, Morph Gen, Gremlins, Whammy, Ring Mod, Freeze, Slicer, Formant, Talk Box, Doubler, Tremolo, Beat Repeat, Spring and shimmer reverb. Plus a 4-track phase-locked Loop Station and 43 presets.
- The AU passes Apple's `auval` validation.

Tested so far with a synthesized saxophone. Feedback from real players is very welcome.
