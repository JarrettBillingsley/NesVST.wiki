
FamiTracker is a great program, and composing within the limits of real hardware is a creative challenge. But if you want to break past some of the limitations of the hardware while still having authentic NES sound, it seems like you're on your own. Every NES VST synth I've found is some combination of inaccurate, inflexible, incomplete, and expensive.

I made THIS_PLUGIN to fill that niche. It's the sound-generation and instrument bits of FamiTracker yanked out and put into a VST instrument that can be used in any DAW. The interface is almost the same as what you're used to in FamiTracker, and the output really does sound like an NES. And it's totally free for any use!

### What THIS_PLUGIN tries to do:
- Emulate the Famicom/NES (NTSC and PAL) PSG and *all* its sound expansion chips accurately enough that it's difficult to tell it apart from the real thing.
- Make it quick and easy to create complex sequenced sounds inside the plugin, without having to rely on cumbersome automation from the host.
- Allow you to use DAW automation to replicate many useful pattern effects from FamiTracker, such as arpeggio, pitch slides, and timbre control.
- Be (mostly) compatible with FamiTracker itself by loading and saving FamiTracker instrument files.

### What it DOESN'T try to do:
- Achieve 100% identical-to-the-hardware sound accuracy. If you NEED hardware sound, use real hardware!
- Emulate aspects of FamiTracker that can be easily replicated in your VST host.
- Polyphony or multi-timbrality. It's just a tiny plugin!
- Emulate multi-channel mixing artifacts. Since this plugin is monophonic and monotimbral, it doesn't attempt to emulate things like non-linear channel mixing or the characteristic DAC whine of the N163.

### Features:
- Use any kind of channel available in the Famicom/NES and *all* of its sound expansion chips
- Sequence-based instrument editor with all the same behaviors as in FamiTracker
- Replicate most FamiTracker pattern effects using VST automation
- Load/save FamiTracker instrument (*.fti) files
- Auto-arpeggiate chord inputs (up to six notes) at engine speed or integer fractions thereof
- 0cc-tracker-like arpeggio schemes which work with chord inputs
- 0cc-tracker-like shorthand for repeated values in MML
- Freely-settable engine update speed (used for sequences) from 25Hz to 1000Hz
- N163 wave sizes up to 240 samples

### Things that aren't implemented:
- Sunsoft 5B support (will definitely be, waiting for the FT 0.5 source code).
- VRC7 dynamic register changes (Hxx and Ixx effects). I'll probably add this but it's a bunch of tedious work.
- Hardware sweep on the 2A03 pulse channel (Hxy and Ixy effects). I'm on the fence about it.
- There is no MMC5 because an MMC5 pulse channel is just a 2A03 pulse channel without the hardware sweep function. Just use one of those instead.
- DPCM *.wav file importing and DPCM editing. rushjet1's excellent RJDMC tool does a great job of this already!

### Misc usage notes:
- To reset a knob to its default position, Ctrl+click on it. You can also Alt+click+drag to turn the knob by moving your cursor up and down instead of in a circle.
- When changing machine type, if the engine speed is the native speed for the old machine type, the engine speed will automatically be set to the new machine type's native speed (i.e. if engine speed is 60 and you change from NTSC to PAL, the speed will change it to 50Hz). If you set a custom speed, it will remain unchanged.
- You can only export FamiTracker instrument files for those which don't use any nonstandard features (like arpeggio schemes and N163 waves longer than 32 samples).
- The "Cleanup Instrument" button will remove any samples/sequences/etc associated with channel types other than the current channel type. You'll get a confirmation dialog if you press it.
- For N163, the "Duty/Tone" sequence is used to change the current wave (like FT's "Wave" sequence).
- N163 channels don't have a "wave position" feature, since you're only ever using one channel at a time, so the wave is always going to be at position 0. However, the wave position is preserved internally when loading and saving *.fti files.

### Note ons and Note offs:
- If a note off is immediately followed by a note on at the exact same time offset, it will behave as if the second note overlapped the first instead of the first note ending before the second. This way you can have notes in your DAW that are right up against one another without having ugly clicking artifacts when the second note begins, and you can also trigger the auto-portamento without having to ensure your notes overlap.
- The "Legato" button will sort of emulate the "&&" command in FT (0.5+). When enabled, note offs are ignored, and when a new note is played the pitch is changed but instrument sequences are not restarted.
- MIDI only has one kind of "note off" message, while FT has two: == to release notes, and -- to cut them (silence the channel). If the "Cut Notes" button is disabled, note offs will function as a note release (except as noted below); if enabled, they will cut the note. If the "Legato" button is enabled, this button will do nothing.
- In FT, if an instrument without a volume sequence release phase is released (the == command in the note column), the sound does not stop. This behavior works fine in a tracker, but most DAWs aren't trackers, and most digital synths don't work this way. In THIS_PLUGIN, it will act like a note cut instead, instantly silencing the channel.
- When an "all notes off" message is received, it behaves like a note cut, regardless of any keys or buttons pressed.

### Volume control and effects:
- The "Volume" knob will control the channel volume the same was as the FT volume column. Additionally, you can turn on the "Velocity to Volume" button, and the volume will be automatically set based on note velocity. When using Auto-Arp, only the first note's velocity will change the volume.
- The 7xx (Tremolo) effect can be emulated with the "Trem Spd" (speed) and "Trem Dep" (depth) knobs.
- The Axx (Volume Slide) effect can be emulated with the "Vol Slide" knob.
- If you want semi-authentic triangle channel volume control and you're trying to replicate the effects of setting the DPCM delta counter to change the volume, the volume range for the triangle channel is from full volume at a delta counter of 0 down to about half volume at a delta counter of 127. You'll have to do this volume control in the host, since the volume knob in THIS_PLUGIN will have no effect if you're using the triangle channel.

### Pitch control and effects:
- The 0xy (Arpeggio) effect can be emulated with the "Auto-Arp" button. When enabled, you can play two to six notes simultaneously and they will automatically arpeggiate. By default, they will arpeggiate at engine speed just like 0xy, but if you turn the "Arp Delay" knob up, you can slow the arp down. An "Arp Delay" of 2 means each note will be played for two engine frames, half the speed as usual, and so on.
- The 1xx/2xx (Pitch Slide) effects can be emulated with the "Pitch Slide" knob.
- The 3xx (Auto Portamento) effect can be emulated with the "Auto Porta" knob.
- The 4xy (Vibrato) effect can be emulated with the "Vib Spd" (speed) and "Vib Dep" (depth) knobs.
- The Pxx (Fine Pitch) effect can be emulated with the "Fine Tune" knob.
- The Qxy/Rxy (Note Slide) effects can be emulated by combining the "Auto Porta" function with the "Legato" function. If both are enabled, instrument sequences won't restart on the new note, but the pitch will slide. To calculate the auto-porta speed, double the first digit of the Qxy/Rxy command and add one (so Q04 would use a speed of 1, Q14 a speed of 3, Q64 a speed of 13 etc.)
- The auto-arpeggio and auto-portamento features are mutually exclusive. If you have them both on, neither will activate when you press multiple keys. You have to have one disabled for the other to work.
- If pitch slide and auto-arpeggio are both enabled and you press multiple keys, only the arpeggio will be heard. However the pitch slide will still occur when playing single notes.

### Other effects:
- The Vxx (Timbre) effect can be emulated with the "Duty/Tone" knob. The values are the same. Values higher than those allowed in FT for a given channel type will just wrap around.
- The DPCM Wxx/Xxx/Yxx/Zxx effects can be emulated with the "Pitch", "Retrig", "Offset", and "Delta" knobs on the DPCM page.
- The FDS Hxx/Ixx/Jxx (Modulation control) effects can be emulated with the "Mod Depth" and "Mod Speed" knobs on the FDS page.
