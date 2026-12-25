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
`localStorage['oa_bus_url']` (`libControl/App/mqttBus.js:98`), then the shared helper `/FrontEnd/shared/apk-bus.js` (`libControl/App/mqttBus.js:96`, `libControl/App/mqttBus.js:301`). With no helper there is no bus. An inbound payload that is not JSON is dropped (`libControl/App/mqttBus.js:161`). The reconnect period is 5000 ms (`libControl/App/mqttBus.js:311`). `clickVol` and `masterVol` are 0 to 1 and `trackPan` is -1 to 1 (`libControl/App/oaTopics.js:100`). The EQ bridge subscribes `APK.audio/Gui/DrumKit/+/eq/+` (`libControl/App/oaTopics.js:52`, `libControl/App/oaEqBridge.js:59`). The connected client is `window.oaBusClient` (`libControl/App/mqttBus.js:298`).

## Browser storage
| Store | Holds |
|---|---|
| `oa_bus_url` | broker address |
| `mqtt_cache_<topic>` | every shared state value (`libControl/App/mqttBus.js:334`); the `storage` event carries it between windows (`libControl/App/mqttBus.js:220`) |
| `oaDrumSynth` | drum synth patches by pad number (`libControl/Effects/DrumSynth/oaDrumSynthPatches.js:51`) |
| `oaDelay`, `oaReverb` | `libControl/Effects/TapeDelay/oaTapeDelay.js:106`, `libControl/Effects/Reverb/oaReverb.js:186` |
| `oaDrive`, `oaGate`, `oaComp` | `{ units }` (`libControl/Effects/Drive/oaDrive.js:160`, `libControl/Effects/Gate/oaGate.js:238`, `libControl/Effects/Compressor/oaCompressor.js:202`) |
| `oaEq` | `{ units: [{ params, free }] }` (`libControl/Effects/Equalizer/oaEq.js:186`) |
| `oaBuss` | `libControl/Effects/BussCompressor/oaBussComp.js:281` |
| `oaDrumSets`, `oaSoundFavs` | kits and favorites |
| `oaPadLayout` | `4x4` or `5x5` (`libControl/SoundSynth/oaPadGrid.js:55`) |
| `oaSequencerLibrary`, `oaSequencerNotation` | pattern library; notation view `0` or `1` (`libControl/Sequencer/Sequencer.jsx:19`) |
| sessionStorage `oaPanelPos:<id>` | panel position (`libControl/Effects/PluginHost/OaPanelFrame.jsx:52`) |
| IndexedDB `oaSound`, store `kv`, key `oaRootDir` | folder handle (`libControl/SoundSynth/oaDrumkitStorage.js:17`) |
| IndexedDB `oaKitAudio`, store `pads`, key `idx` | `{ idx, name, folder, rate, channels, pitch, offset, end, fadeIn, fadeOut, fade, loop, at }`, at most 48 MB each pad (`libControl/SoundSynth/oaDrumkitStorage.js:53`) |
| IndexedDB `oaRecordings`, store `recs`, key `name` | `{ name, blob, at, ms, rate, channels, size }` (`libControl/SoundBrowser/oaRecordings.js:29`) |
| BroadcastChannel `oaKitAudio` | `{ from, op: "kept", idx }` (`libControl/SoundSynth/oaDrumkitStorage.js:140`) |

"Clear" also empties CacheStorage and removes the service worker (`libControl/Sequencer/SeqControls.jsx:141`).

## Page addresses (deep links)
`index.html#/<view>`: `pads`, `sequencer`, `song`, `browser`, `lenses`, `mixer`, `plugins`, `reverb`, `tapedelay`, `chorus`, `buss`, `drumsynth`, `compressor`, `eq`, `gate`, `drive` (`libControl/App/oaDeepLink.js:27`). An unknown hash does nothing. A `hashchange` applies a new one (`libControl/App/App.jsx:180`). The app tabs are `PADS`, `SEQ`, `SONG`, `EDITOR`, `MIXER`, `LENSES` and `SCANALYZER`. A `.peak`, `.json` or audio file dropped anywhere on the page is accepted (`libControl/App/App.jsx:53`).
A popped-out panel is a window named `oa_<id>` (`libControl/Effects/PluginHost/OaPanelFrame.jsx:142`); `window.oaPopIn(id)` brings it back.

## Bundle API (`exports.json`)
| Bundle | Global | Holds |
|---|---|---|
| `dist/fx.js` | `OA_FX_API` | engines and plugin ids `comp drive gate eq reverb delay chorus drumsynth buss` |
| `dist/gui.js` | `OA_GUI_API` | the faceplates |
| `dist/app.js` | `OA_APP_API` | the whole app |

The API version is `1.2.0` (`exports.json:3`). It is not the release version of `package.json`. A removed or renamed name is a major change. `test/exports.test.mjs` checks each bundle.
The page takes one file from APK:OS, the sound agent (`exports.json:39`, `index.html:28`). That `script` path still says `APK:OS/...`.
`index.html` calls `APKSoftapp.describe` with inputs, outputs, controls and problem codes (`index.html:186`). Problem codes in use: `bad_json`, `file_unreadable`, `bad_input`, `permission_denied`, `device_busy`, `unsupported_browser`, `fetch_failed`, `script_error`.

## Events inside the page
All are `CustomEvent` on `window`.
| Event | Detail |
|---|---|
| `oa-open-tab` | tab to show (`libControl/App/App.jsx:175`) |
| `oa-open-fx`, `oa-open-synth` | `{ plugin, unit }`, `{ idx }` |
| `oa-assign-sample`, `oa-sample-changed` | `{ file, meta }`, `{ idx }` |
| `oa-drum-play`, `oa-drum-hit` | `{ idx, velocity }` for play |
| `oa-tone-hit`, `oa-tone-mode` | `{ rootIdx, semitones, velocity }`, `{ rootIdx }` |
| `oa-click`, `oa-pitch-bend` | `{ velocity }`, `{ cents, idx }` |
| `oa-synth-changed`, `oa-synth-rendered` | `{ idx }` |
| `oa-kit-rehydrated`, `oa-memory-warm`, `oa-pad-grid-changed` | `{ restored }`, none, `{ layout }` |
| `oa-accent-changed`, `oa-close-config`, `oa-performance-mode` | `{ accent }`, none, `{ active }` |
| `oa-fx-bypass` | `{ on }` |
| `oa-reverb-changed`, `oa-reverb-rebuilt` | `{ unit, ... }`, `{ unit }` |
| `oa-delay-changed`, `oa-comp-changed`, `oa-drive-changed`, `oa-gate-changed`, `oa-eq-changed`, `oa-buss-changed` | effect setting changed |

## Keyboard
* Space plays and stops. Ctrl+Space records (`libControl/Sequencer/useSeqTransportKeys.js:17`).
* The number pad and the number keys play pads (`libControl/Pads/useKeyboardPads.js:13`).
* Sound browser: Esc, I, O, Shift, arrows, Enter (`libControl/SoundBrowser/useSoundBrowseKeys.js:26`).
* Pads: Ctrl+click tone mode, Alt+click browse, hold 400 ms for the sample editor (`libControl/Pads/Pads.jsx:172`).
* Steps: Alt-drag sets velocity (`libControl/Sequencer/useSeqPointer.js:18`).

## MIDI
Web MIDI input. A note on (`0x90`) with velocity above 0 plays a pad, pads 0 to 15. The base note is 36, editable and not saved (`libControl/Pads/useSamplerState.js:41`, `libControl/Pads/useMidiPads.js:80`). Pitch bend (`0xE0`) centre 8192, dead band 200 (`libControl/Pads/useMidiPads.js:32`). Note names use octave `floor(n/12)-2` (`libControl/Pads/midiNoteName.js:13`). A file name with `ROOT-<n>` sets the sample root (`libControl/SoundSynth/SoundSynth.js:215`).

## Browser APIs and fetches
* `showDirectoryPicker` (`libControl/SoundBrowser/useSoundBrowseState.js:183`), `getUserMedia` without echo cancel, noise suppression or auto gain (`libControl/SoundBrowser/SoundRecorder.jsx:161`), `SpeechRecognition` `en-US` and `speechSynthesis` (`libControl/MusicChart/LensesView.jsx:258`).
* Demo samples load from `./SampleLibrary/` (`libControl/SoundBrowser/useSoundBrowseState.js:59`). The sound cloud reads `sample_cloud_data.PEAK` from the chosen folder (`libControl/SoundBrowser/useSoundBrowseState.js:134`); the view reads `name sub transients length pitch complexity brightness harmonicity bpm timbre group cluster centroid attack sample_rate bit_depth`. Its error text still names the old `APK:Softapps/...` analyzer path (`libControl/SoundBrowser/useSoundBrowseState.js:139`).
* `/FrontEnd/shared/pitch-detect.js` loads only when the page path contains `APK:Softapps` (`libControl/MusicChart/oaScanMeasure.js:416`), so it does not load under the present `Softapps` folder name.

## Plugin API
A back end registers with `window.oaRegisterPlugin` (`libControl/Effects/PluginHost/oaPlugin.js:264`): `id label event units params paramsFor presets state set preset slots layout read curve save load dispose`. Ids: `comp drive gate eq reverb delay chorus drumsynth buss voices`. The front end reads through `oaPluginFrame` (`:293`), `Params` (`:332`), `ParamSpecs` (`:377`, `{ name, type: "number"|"enum", writable, unit, min, max, values }`), `State` (`:422`), `Set` (`:427`), `Preset` (`:432`), `Subscribe` (`:442`); `oaSavePlugins` (`:472`) and `oaLoadPlugins` (`:500`) carry settings in song files. The frame period is 36 ms (`:586`).
An effect back end fills one `Float32Array` frame: sequence, active, peak left, peak right, then its own slots (`libControl/Effects/PluginHost/oaPlugin.js:55`). A panel reads the frame and does not read the audio graph.

Parameter ranges are in `OA_BUSS_PARAMS` (`libControl/Effects/BussCompressor/oaBussComp.js:173`), `OA_COMP_PARAMS` (`libControl/Effects/Compressor/oaCompressor.js:110`), `OA_DRIVE_PARAMS` (`libControl/Effects/Drive/oaDrive.js:130`), `OA_EQ_PARAMS` (`libControl/Effects/Equalizer/oaEq.js:113`), `OA_GATE_PARAMS` (`libControl/Effects/Gate/oaGate.js:105`), `OA_DELAY_PARAMS` (`libControl/Effects/TapeDelay/oaTapeDelay.js:40`, units `DLY 1` to `4`) and `OA_REVERB_PARAMS` (`libControl/Effects/Reverb/oaReverb.js:60`, units `RV A`, `RV B`). Signal chain: voice, EQ, drive, pre-fader tap, fader, pan, gate, compressor, master buss, plus sends (`libControl/Effects/FxBus/oaFxBus.js:213`).

## Audio
The app runs every audio context at 48000 Hz (`libControl/SoundSynth/oaAudioRate.js:58`).
| Worklet | Where | Messages |
|---|---|---|
| `oa-seq-clock` | `libControl/Sequencer/useSeqScheduler.js:24` | in `{ run }` |
| `oa-rec-tap` | `libControl/SoundBrowser/SoundRecorder.jsx:35` | out arrays of `Float32Array`, blocks of 4096 |
| `oa-tape-echo` | `libControl/Effects/TapeDelay/oaTapeDelay.js:125` | params `timeL timeR feedback drive wowRate wowDepth damp` |
| `oa-limiter` | `libControl/Effects/Compressor/oaCompressor.js:239` | params `inGain outGain attack release ratio thresh knee mix`; out gain reduction |
| `oa-buss-comp` | `libControl/Effects/BussCompressor/oaBussCompWorklet.js:30` | params `trim thresh ratio attack release relMode makeup wet dry hpf fb lowThd fourK dist scSum`; out gain reduction |
| `oa-gate` | `libControl/Effects/Gate/oaGate.js:278` | params `thresh range ratio knee hyst attack hold release`; out `{ gr, open }` |

Web Workers: sequencer ticker, `{ cmd: "start", ms }` and `{ cmd: "stop" }` (`libControl/Sequencer/useSeqScheduler.js:100`); deep scan, in `{ pcm, sampleRate, duration, data }`, out `{ progress }`, `{ result }` or `{ error }` (`libControl/MusicChart/oaDeepScanner.js:442`); reverb impulse, in `{ id, rate, unit }`, out `{ id, channels }` (`libControl/Effects/Reverb/oaReverb.js:404`).

## File formats
* Song file: `{ format: "sampler.like.audio/song", version: 3, exported, patterns, song, kit, mixer, padLayout, effects, synth, reverb, delay }` (`libControl/Sequencer/oaSongFile.js:64`). `patterns[]` is `{ name, bpm, steps, data, toneTrack, toneRoot }`; `kit[]` is null or `{ name, folder, pitch, sampleRoot, offset, end, loop, break, fade }`. A bare array of patterns also imports (`:105`).
* Rendered loop `<stamp> Loop that is <bpm> bpm.wav` and stems `<stamp> Stems <bpm> bpm.zip` of `NN_<Track>.wav`, stored without compression (`libControl/Sequencer/useSeqRenderer.js:67`, `:219`). WAV is 16-bit PCM; AIFF and AIFC (including `sowt`) also decode (`libControl/SoundSynth/oaDrumkitAudio.js:27`). Recordings are `REC HHMMSS.wav`, at most 120 s (`libControl/SoundBrowser/SoundRecorder.jsx:282`).
* `.PEAK` analyzer sidecar: groups `metadata classification envelope spectral_features musicality unsupervised ucs regions preview bioacoustic_syntax`; `metadata.analyzer_version` marks it. `extract_note_root_beat_map.py` writes `metadata` and `musicality` (with `note_root_key_beat_marker_map`), and merges into an existing analyzer file (`extract_note_root_beat_map.py:243`). A dropped one is read at `libControl/MusicChart/oaDeepScanner.js:613`.
* `.PEAK` lens sidecar (same extension): `{ format: "peak-lens-sidecar", schema_version: "1.2.0", filename, ucs, musicality, beat_markers, loudness_ebu_r128, archival_aes, spatial_aes69, lyrics }` (`libControl/MusicChart/LensesView.jsx:420`). The reader refuses other documents and other major versions (`libControl/MusicChart/oaPeakDocument.js:157`).
* `.PERF.json`: `{ format: "perf-lens-export", schema_version: "1.2.0", filename, duration_seconds, sample_rate, performance_data }` (`libControl/MusicChart/LensesView.jsx:198`). Lyrics import and export as `.lrc` (`:357`, `:526`).
* `SampleLibrary/sample_cloud_manifest.json`: `{ analyzer_version, categories, generated_unix, manifest_version, records }`.
* This app has no `.ifc` twin, by design.

## Command lines
| Command | Meaning |
|---|---|
| `./build.sh` | test, then build the three bundles |
| `npm test` | tests with a case floor |
| `npm run check` | fail if a bundle is stale (`node build.mjs --check [app\|gui\|fx]`, `build.mjs:90`; `--skip-tests` at `:129`) |
| `python3 extract_note_root_beat_map.py <file>` | root key and beat map |

Test floor: 354 cases, 64 suites, 29 files (`test/cases.baseline.json:3`).

## Manifest and PWA
`display.json` has group `Utilities`, sub-group `Sound`, `class` `execution` and `app` (`display.json`). `manifest.json` and `sw.js` make it installable. The cache name is `sampler-v5` (`sw.js:23`). `sw.js` also reads `dist/precache.json` (`sw.js:30`), which the build writes (`build.mjs:506`). Each bundle sets `window.OA_*BUILD_STAMP`, `OA_*BUILD_VERSION` and the API global (`build.mjs:310`).

## Audit coverage
Read: all of `libControl/` code (comment-only, blank and bare-bracket lines omitted; lines over 300 characters truncated), `index.html`, `build.mjs` (code lines), `exports.json`, `sources*.json`, `display.json`, `manifest.json`, `sw.js`, `package.json`, `build.sh`, `.gitignore`, `.github/workflows/test.yml`, `tokens`/`brand.json`, one sample per bulk format in `SampleLibrary/`.
Read in part only: `extract_note_root_beat_map.py`, `README.md`, `ICON and LOGO/generate_assets.py`, `Gui_Frames/4_Console/100_Sampler/Sampler.json`.
Not read: the preset data tables (`oaBussCompPresets.js`, `oaChorusModes.js`, `oaCompressorPresets.js`, `oaDrivePresets.js`, `oaDrumSynthPresets.js`, `oaGatePresets.js`, `oaReverbPrograms.js` beyond its head, `oaTapeDelayPresets.js`), all of `test/`, the remaining `SampleLibrary/` files. `dist/` and `vendor/` are build output and vendored code.
