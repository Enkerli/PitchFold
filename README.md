# PitchFold

A quantizer based on Pitch Class Sets (preliminary work). JUCE plugin with a
WebView UI; the PCS picker is planned to embed
[PickPCS](https://github.com/Enkerli/PickPCS) — see [DESIGN.md](DESIGN.md).

## Building

```bash
npm --prefix Source/WebUI install   # WebUI bundle dependencies (once)
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --target PitchFold_AU   # or PitchFold_VST3, PitchFold_Standalone
```

JUCE is resolved in this order:

1. An installed JUCE package (`find_package`)
2. A local `JUCE/` checkout or symlink (or `-DJUCE_PATH=/path/to/JUCE`) —
   fastest for development: `ln -s /Applications/JUCE JUCE`
3. Automatic download via FetchContent, pinned to JUCE 9.0.7 — a clean clone
   builds with no setup

## License

PitchFold's own code is public domain: CC0-1.0 ([LICENSE](LICENSE)).
The plugins and apps built from it also contain JUCE 9, which the suite
uses under the AGPLv3 (so each such build as a whole is AGPLv3, with its
source public), and other people's code under its own licences (the CLAP and VST3 SDKs, and what JUCE bundles). The suite's
installers carry their notices in a `LICENCES.txt`; the suite-wide overview,
public-domain material included, is at <https://mtilt.ca/doc.html?p=licences>.

## Suite handoff

This repo is part of the MTILT Suite. For the whole-suite picture —
repo map, conventions (leftmost-LSB bit order, structural spelling),
build/validation ladders, and open queues — start at the suite handoff:
<https://github.com/Enkerli/mtilt-suite/blob/main/HANDOFF.md>.
