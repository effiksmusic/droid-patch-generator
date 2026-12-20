# droid-patch-generator
Advanced Patch Generator scripts for [Der Mann mit der Maschine DROID](https://vpme.de/droid-universal-cv-processor/) Forge based on the existing scrips from [DROID Forge](https://github.com/Zarkuun/droidforge/tree/main/droidforge/pg).

### Advanced Sequencer — what it adds to the stock generator

Same sequencer, fewer limits:

- Option to use E4 encoders instead of M4 motor faders
- more than four tracks, with a second B32 for the extra buttons
- performance menu spread over pages, so every track keeps its entry
- track sections built as clones the Forge keeps in sync
- one set of presets for all tracks, which saves a lot of RAM
- fixed button layout that no longer shifts when features change
 -extra presets: Less RAM and 8 Tracks
- **NEW:** the S/E button shows "Start/End" on the display
- **NEW:** the generated patch is smaller: inputs left at their default value are left out, and mixers that only add two inputs are written as copy circuits

### effiksmusic Sequencer — what it adds on top of Advanced

- root note sequencer on the faders of the performance menu, playing root note and scale as a sequence into every track, optionally out via MIDI
- four track algorithmic drum sequencer on a B32 and an E4 of their own
- **NEW in 1.2:** the accent output of each drum track can be switched off; the freed G8 jacks then output copies of the unswung clock (set up in the presets `effiks` and `effikschords`)
- **NEW in 1.3:** in the presets `effiks` and `effikschords` only the accent of drum 4 is off (its jack outputs the clock), the arpeggio pitch range starts at 0 (new option `arpstart`), and both presets come first in the list; generated comments no longer name jacks, so controllers can be moved in the Forge without stale register names
- **NEW in 1.4:** fix for moving controllers in the Forge: the encoder of the DB8E is now written as the register `E1.1` and no longer as the number 1, so it stays assigned to the DB8E when the order of the controllers changes (both generators)
- one melodic track can play four voice chords, with its second fader layer controlling the harmonic shift **NEW:** (not together with "just extra gate" for the velocity, which uses that layer)
- velocity routed per track: CV output, MIDI, or nowhere
- fewer display texts inside the tracks, to save RAM
- **NEW:** TBR and ARP still show their state on the display with fewer display texts
- **NEW:** holding CTRL shows the mute state on the track buttons like in the drum part: LED on = track plays, off = muted
- **NEW:** the root note sequencer starts on the scale dorian minor (6), also after CLR; the presets `effiks` and `effikschords` no longer take root note and scale via MIDI
- the two lucky functions on separate buttons
- a default sequence length that leaves the longer pages reachable

### Installing the script

Copy the file into the Forge's patch generator folder and restart the Forge. The generator then shows up under its own name.

Do not overwrite the generators that ship with the Forge — it rewrites those on every start and your copy would be gone.

Two things to watch for: the generator stops with a message when it runs out of buttons, CV outputs or gates, and the fix is to switch off a feature or add a G8. And a full configuration sits close to the limits of the master, so keep an eye on the size and RAM display in the Forge and turn on compression.
