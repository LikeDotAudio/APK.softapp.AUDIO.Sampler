# Character — AUDIO.Sampler

The code behaves like a studio engineer who writes long notes on the tape box. Comments explain the failure that made each rule.

## What it cares about
* The gap between the hit and the sound. `A sampler is judged on the gap between the hit and the sound` (`libControl/SoundSynth/oaResident.js:17`).
* One sample rate (`libControl/SoundSynth/oaAudioRate.js:15`).
* The audio thread. The clock ticks there, so a busy page cannot delay it (`libControl/Sequencer/useSeqScheduler.js:13`).
* No garbage on the audio thread. A meter reads one frame that is made once (`libControl/Effects/PluginHost/oaPlugin.js:28`).

## Its voice
Headers say what a file owns and what it must not do. The topic file says `WHAT IT MUST NOT DO: talk to the bus.` (`libControl/App/oaTopics.js:17`).
Dates and costs are in the notes, such as `330 KB` of MQTT client (`libControl/App/mqttBus.js:230`).
Source headers say the visuals are an `HOMAGE` to classic hardware (`sw.js:7`).

## Scars
* Two effects were lost from every song export until each plugin declared its own `save()` (`libControl/Sequencer/oaSongFile.js:77`).
* Three modules had three sample rate fallbacks (`libControl/SoundSynth/oaAudioRate.js:27`).
* A guessed broker port reached whatever held that port on the browser machine (`libControl/App/mqttBus.js:94`).
* Another window of the same origin did not see a pattern until the page listened for storage events (ROAD-3699) (`libControl/App/mqttBus.js:194`).

## Odd choices
* No module imports another. Each registers on `window`, so the list order is the dependency order.
* The bundles are committed. A check says when they are stale.
* The sequencer stamps names with local time, to match the clock in the room (`libControl/Sequencer/oaSongFile.js:29`).
