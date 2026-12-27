# Clock

Base models (E30 316) have a clock in the place of the tachometer.
It plugs into the same 10 pin header on the [main board](MAIN_BOARD.md).

Interactive map: [interactive/index.html](interactive/index.html), zoom "Tacho + speedo"

## Pins

Counted from the bottom, front side, board upright.

| Pin | Name | Goes to |
|---|---|---|
| 1 | +12V permanent | Yellow 23 and blue 2 (term. 30, battery), wire jumper on the rear |
| 2 | Ground | White 21 (term. 31), wire jumper on the rear |

- Pins 1 and 2 are used only by the clock. The [tachometer](TACHOMETER_WITH_ECO.md) does not connect to them.
- Pin names: known from the clock itself. "Goes to": traced on photos, not checked with a multimeter.
- The Bentley manual confirms blue 2 and yellow 23: joined, battery +12V all the time, fuse 21.
- Permanent +12V makes sense: the clock must run with the ignition off.
- Pins 3 to 10 are the eco and tachometer coils. Not known if the clock touches them.

## TODO

Multimeter, board out of the car, no power. Should be close to 0 ohm:

- [ ] Pin 1 - yellow 23
- [ ] Pin 1 - blue 2
- [ ] Pin 2 - white 21

Other:

- [ ] Photos of the clock
- [ ] Does the clock use any of the pins 3 to 10?
