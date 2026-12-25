# Manual — Sampler.Like.Audio

This manual uses ASD-STE100 Simplified Technical English.

## Purpose
You sample sounds, play them on pads, make patterns and mix them. Everything runs in the browser.

## Before you start
* Use a current Chrome or Edge browser. Web MIDI and the folder picker need them.
* Serve the folder over HTTP. A `file://` page does not work.
* Connect your MIDI controller before you open the page, if you use one.

## Start
1. Open the Launch Pad and select **Sampler**.
2. As an alternative, open `index.html` from an HTTP server, or go to `Sampler.Like.audio`.
3. Allow MIDI access if the browser asks.
4. To install it as an application, select **INSTALL APP**.

## Screen
The top bar has the tabs PADS, SEQ, SONG, EDITOR, MIXER and LENSES. The bottom bar has Performance Mode, **Rec**, **Play**, **TAP**, **Save Pattern** and **Config**.

![Pads](../%F0%9F%93%B8Shots/pads.png)

*PADS. Sixteen velocity pads and the pitch wheel.*

![Sequencer](../%F0%9F%93%B8Shots/sequencer.png)

*PADS and SEQ. The step grid and the notation panel.*

![Sound browser](../%F0%9F%93%B8Shots/browser.png)

*EDITOR. The sound browser before a folder is chosen.*

![Tape echo faceplate](../%F0%9F%93%B8Shots/tape-delay.png)

*MIXER with the tape echo faceplate of delay unit 1.*

![Drum synth editor](../%F0%9F%93%B8Shots/drum-synth.png)

*MIXER with the drum synth editor of pad 1.*

## Play the pads
1. Select the centre of a pad for a loud hit, or the edge for a soft hit.
2. Use the number pad or the number keys 1 to 0.
3. Drag a sound file on a pad to load it.
4. Choose a drum set from the drop up list.

## Make a pattern and a song
1. Open SEQ.
2. Select steps in the grid to set hits.
3. Press Space to play. Press Space again to stop.
4. Press Ctrl+Space to record what you play.
5. Set the tempo and swing in **Config**.
6. Select **Save Pattern**.
7. Open SONG, put the patterns in order and play the song.
8. Export the song. The result is one `.json` file.

**CAUTION:** The song file holds no audio. Keep your sound folder.

## Mix
1. Open MIXER.
2. Move a strip fader to set a level.
3. Press **S** to solo a strip.
4. Select **SYNTH**, **SAMPLER**, **DRIVE**, **GATE**, **EQ** or **COMPRESS** to edit the strip.
5. Turn the send knobs to feed the reverbs (RA, RB) and delays (D1 to D4).

## Browse, trim and record
1. Open EDITOR.
2. Select **Choose folder…**.
3. Select a sound, then press `I` and `O` to chop it.
4. Press Enter to load it to a pad.
5. Open the RECORDER tab to record a new sound.

## Command line: analyse a sound
1. Open a terminal in the repository folder.
2. Run `python3 extract_note_root_beat_map.py <audio file>`. It needs `numpy` and `ffmpeg`.

## Build and test (developers)
1. Change the sources in `libControl/`.
2. Run `./build.sh`. It runs the tests first.
3. Commit the sources and the files in `dist/` together.

## Troubleshooting
| Problem | Cause | Action |
|---|---|---|
| No sound | The browser blocks audio before a click | Select any pad. |
| MIDI is not available | The browser has no Web MIDI | Use Chrome or Edge. |
| The folder picker is missing | The browser has no File System Access API | Use the file picker it offers. |
| THE CLOUD shows an error | No `sample_cloud_data.PEAK` in the folder | Run the sample analyzer. |
| Samples are missing after a restart | The folder permission ended | Allow the folder again when asked. |
| A build stops with red tests | A test failed | Fix the failure. The old bundles stay. |

## Limits
* A page must not load both `dist/app.js` and `dist/fx.js`.
* The public site has no broker, so it keeps everything in the browser.
* The effect faceplates are homages to classic hardware. There is no affiliation.
