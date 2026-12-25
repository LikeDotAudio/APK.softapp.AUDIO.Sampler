# Development ideas — AUDIO.Sampler

These ideas are visible in the files and the history. This page is not a plan. Roadmap items are only in the root `roadmap.htm`.

## Effects as packages
The OS sound pages load `fx.js` and `gui.js` from this folder. The API is declared in `exports.json` and tested per bundle. Other hosts could load the same engines.

## Generated panels
Effects and drum engines declare their parameters, and the panels are built from those declarations (`libControl/Effects/TapeDelay/oaTapeDelay.js:40`).

## Windows that agree
The pads and the sequencer can live in different OS windows. Storage events and a broadcast channel keep them in step (ROAD-3699).

## Bus as a second writer
The local store is the store. A broker is a second writer. The same design can serve a public site and a bench (`libControl/App/mqttBus.js:26`).

## Analysis in the browser and on the command line
Both write the same `.PEAK` shape, and neither destroys the other (`extract_note_root_beat_map.py:276`).

## Lineage
The placeholder repositories `AUDIO.Sequencer`, `AUDIO.SoundBrowser`, `AUDIO.SoundSynth`, `AUDIO.TapeDelay`, `AUDIO.SYNTH.Drum` and `MIDI.DRUM.pads` point here. A panel can move out when it needs its own versioned module.
