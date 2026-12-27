# midiomatic

A WCLAP port of the six plugins of [midiomatic](https://github.com/SpotlightKid/midiomatic) by Christopher Arndt (MIT, release
v0.2.1), one bundle each. It is not an official build. What each does is in the original's `plugins.md`.

Build: `scripts/build-port.sh ../midiomatic <bundle>` in `circuit-forge`, with one of `midi-cc-map-x4`, `midi-cc-recorder`,
`midi-cc-to-pressure`, `midi-pb-to-cc`, `midi-pressure-to-cc`, `midi-sys-filter`. Needs the submodule `dpf`.

The originals have no editor. These have `circuit-forge`'s own (`docs/page.md` there): all parameters, and the notes and controllers that come
in and go out.

## What works

`check-port.sh` passes. The events were compared with the original's, both built natively: 300 random settings of each plugin with
300 random events, in blocks of 1, 64, 128 and 1000 samples. They are the same but for the changes below.

System exclusive messages don't get into a WCLAP, so MIDI Sys Filter filters all other system messages, and its switch for them does
nothing.

## What was changed

- All: the submodule `dpf` is at 4238e1c, because the release's version from 2021 knows no CLAP. It renamed a field, so MIDI CC Map X4
  says `groupId` instead of `group`.
- MIDI CC Recorder: the time between two events is the send interval. It grew with each event in the same block. A counter
  that all instances shared belongs to each of them now, and a long state can't write outside its memory.
- MIDI CC to Pressure: controllers after a converted one in the same block were lost.
- MIDI CC Map X4: with start above end it sent values above 127, now 0 to 127. With start equal to end it divided by zero.
- MIDI PB to CC: a conversion that C++ leaves open.

Left as in the original: MIDI Pressure to CC drops the pressure of channels it doesn't convert unless it keeps the originals, and
MIDI PB to CC takes the smallest value of CC B for CC A when the lowest pitch bend is above the highest.
