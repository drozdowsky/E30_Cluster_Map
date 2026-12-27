# Speedometer (original)

Interactive map: [interactive/index.html](interactive/index.html), zoom "Tacho + speedo"

## Pins

5 pins, counted from the bottom, board upright. Names are read on the gauge.
"Goes to" is traced on the photos, not checked with a multimeter.

| Pin | Name | What | Goes to |
|---|---|---|---|
| 1 | + | +12V, term. R (accessory) | White 13 and yellow 13 (wire jumper on the rear) |
| 2 | A | Analog speed, output | SI header pad 10 and yellow 26. Also white 10 (wire jumper left of the plug). |
| 3 | 31b | Speed pulse, input | White 12 |
| 4 | 31 | Ground | Lamp ground: blue 20, white 8 |
| 5 | 61 | Alternator charge. Empty on this speedometer. | Blue 3 (term. 61), wire jumper on the rear. Also a diode to the park brake lamp. |

- Pin 1 has the solder pad with one straight side.
- Pin 3 looks like "3b" on the gauge. It is 31b: the track ends on white 12, which is 31b in the BMW table.
- The BMW table IV has the same order: 12 = 61, 13 = 31, 14 = 31b, 15 = analog speed, 16 = R.
- 61 is the alternator terminal (D+): about +12V when the engine runs, about 0V when it does not.
- What the speedometer would do with 61 is not known. Maybe another version uses it to know that the engine runs.
- The Bentley manual confirms pins 1 and 2: + from fuse 12 (term. R), A to yellow 26. Its diagrams do not show 61.
- The cruise control also uses the speed signal from the speedometer.
- Blue 16 (battery lamp) is also term. 61. It is joined with blue 3 under the plug, see [MAIN_BOARD.md](MAIN_BOARD.md#joined-under-the-plugs).
- 31b is a switched ground. Probably the speed sensor pulls it to ground, one pulse at a time.
- K on the dial = speed sensor pulses per distance. M3: K=4838 (per km). US cluster: K=7784 (per mile). 4838 x 1.609 = 7786, so it is almost the same number.
- The SI board gets the vehicle speed from pin A. The eco gauge needs it.

## TODO

Multimeter, board out of the car, no power. All should be close to 0 ohm:

- [ ] Pin 1 - white 13
- [ ] Pin 1 - yellow 13
- [ ] Pin 2 - SI header pad 10
- [ ] Pin 2 - yellow 26
- [ ] Pin 3 - white 12
- [ ] Pin 4 - blue 20 and white 8
- [ ] Pin 5 - blue 3
- [ ] Pin 2 - white 10

Other:

- [ ] Photos of the speedometer
