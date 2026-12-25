# Contracts — AUDIO.Sampler

## Bus topics (root `APK.audio/Gui`)
Topic builders are in `libControl/App/oaTopics.js:42`. Payload checks are in `libControl/App/oaTopics.js:100`.

| Topic | Payload | Direction |
|---|---|---|
| `DrumKit/<pad>/sample` | `{ name, folder }` | publish (retained) and read |
| `DrumKit/<pad>/eq/<hiGain\|midGain\|loGain>` | `{ value }` in dB, or a bare number | subscribe |
| `DrumSets` | `{ items: { <name>: [null or { name, folder?, pitch?, loop?, fade?, offset?, url? }] } }` | shared state |
| `SoundFavorites` | `{ items: [{ name, folder }] }` | shared state |
| `Sequencer/<label>/pattern` | `{ grid, bpm, steps, swing?, toneTrack?, toneRoot? }` | shared state |
| `Sequencer/<label>/clickVol`, `masterVol` | `{ value }` | shared state |
| `Sequencer/<label>/mutes`, `solos` | `{ items: [boolean] }` | shared state |
| `Sequencer/<label>/trackVol`, `trackPan` | `{ items: [number] }` | shared state |
| `Sequencer/<label>/library`, `song` | `{ items: [] }` | shared state |

`<label>` has each run of non letters and non digits replaced by `_` (`libControl/App/oaTopics.js:40`).
State publishes are retained with QoS 0 (`libControl/App/mqttBus.js:104`). A value from the broker is not published back (`libControl/App/mqttBus.js:47`).
A shape change that removes or retypes a field is an API change.

## Which broker
`localStorage['oa_bus_url']`, then the shared helper `/FrontEnd/shared/apk-bus.js` (`libControl/App/mqttBus.js:96`, `libControl/App/mqttBus.js:301`). With no helper there is no bus.

## Local storage and IndexedDB
| Store | Holds |
|---|---|
| `mqtt_cache_<topic>` | every shared state value (`libControl/App/mqttBus.js:334`) |
| `oaDrumSynth`, `oaDelay`, `oaReverb`, `oaDrive`, `oaGate`, `oaEq`, `oaComp`, `oaBuss` | effect settings |
| `oaDrumSets`, `oaSoundFavs`, `oaPadLayout` | kits, favorites, pad layout |
| IndexedDB `oaSound` | folder handle (`libControl/SoundSynth/oaDrumkitStorage.js:17`) |
| IndexedDB `oaKitAudio`, store `pads` | decoded pad audio, at most 48 MB each pad (`libControl/SoundSynth/oaDrumkitStorage.js:53`) |
| BroadcastChannel `oaKitAudio` | which pad another window changed (`libControl/SoundSynth/oaDrumkitStorage.js:140`) |

## Page addresses (deep links)
`index.html#/<view>`: `pads`, `sequencer`, `song`, `browser`, `lenses`, `mixer`, `plugins`, `reverb`, `tapedelay`, `chorus`, `buss`, `drumsynth`, `compressor`, `eq`, `gate`, `drive` (`libControl/App/oaDeepLink.js:27`). An unknown hash does nothing.

## Bundle API (`exports.json`)
| Bundle | Global | Holds |
|---|---|---|
| `dist/fx.js` | `OA_FX_API` | engines and plugin ids `comp drive gate eq reverb delay chorus drumsynth buss` |
| `dist/gui.js` | `OA_GUI_API` | the faceplates |
| `dist/app.js` | `OA_APP_API` | the whole app |

The API version is `1.2.0` (`exports.json:3`). It is not the release version of `package.json`. A removed or renamed name is a major change. `test/exports.test.mjs` checks each bundle.
The page takes one file from APK:OS, the sound agent (`exports.json:39`).

## Events inside the page
`oa-open-tab`, `oa-open-fx` and `oa-drum-play`, `oa-tone-hit`. A panel never reads the URL.

## Keyboard
* Space plays and stops. Ctrl+Space records (`libControl/Sequencer/useSeqTransportKeys.js:17`).
* The number pad and the number keys play pads (`libControl/Pads/useKeyboardPads.js:13`).

## MIDI
A note on with velocity above 0 plays a pad. The base note is 36 (`libControl/Pads/useSamplerState.js:41`, `libControl/Pads/useMidiPads.js:80`).

## Plugin frame
An effect back end fills one `Float32Array` frame: sequence, active, peak left, peak right, then its own slots (`libControl/Effects/PluginHost/oaPlugin.js:55`). A panel reads the frame and does not read the audio graph.

## Audio
The app runs every audio context at 48000 Hz (`libControl/SoundSynth/oaAudioRate.js:58`). AudioWorklet names: `oa-tape-echo`, `oa-gate`, `oa-limiter`, `oa-buss-comp`, `oa-seq-clock`.

## File formats
* Song file: `{ format: "sampler.like.audio/song", version: 3, exported, patterns, song, kit, mixer, padLayout, effects, synth, reverb, delay }` (`libControl/Sequencer/oaSongFile.js:64`). A bare array of patterns also imports.
* `.PEAK` sidecar: the analyzer format. The command line tool writes two of its ten groups. It merges into an existing analyzer file and keeps the other data (`extract_note_root_beat_map.py:276`).
* Performance cues: `.PERF.json`.
* This app has no `.ifc` twin, by design.

## Command lines
| Command | Meaning |
|---|---|
| `./build.sh` | test, then build the three bundles |
| `npm test` | tests with a case floor |
| `npm run check` | fail if a bundle is stale |
| `python3 extract_note_root_beat_map.py <file>` | root key and beat map |

Test floor: 354 cases, 64 suites, 29 files (`test/cases.baseline.json:3`).

## Manifest and PWA
`display.json` has group `Utilities`, sub-group `Sound`, `class` `execution` and `app` (`display.json:11`). `manifest.json` and `sw.js` make it installable. The cache name is `sampler-v5` (`sw.js:23`).
