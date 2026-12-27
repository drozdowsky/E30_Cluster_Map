# Fuel gauge

Interactive map: [interactive/index.html](interactive/index.html), zoom "White + fuel gauge"

## Contacts

Board upright, front side. Traced on the photos, not checked with a multimeter.

| Contact | What | Goes to |
|---|---|---|
| Upper clip | Fuel sensor | White 4 and yellow 5 |
| Stud | Ground | White 3 |
| Lower clip | +12V, term. 15 | White 6, through the big grey resistor on the rear (68R 1W) |

- Probably the same type of gauge as the water temp gauge: 2 clips and a stud. Not opened.
- Low fuel lamp: separate switch in the tank, on white 5. Closes to ground below 1.5 gallons (about 5.7 l), from the Bentley manual.
- White 5 also goes to yellow 4. Yellow 4 and 5 are for the on-board computer. The manual says the same.

## TODO

Multimeter, board out of the car, no power. All should be close to 0 ohm:

- [ ] White 4 - upper clip
- [ ] White 4 - yellow 5
- [ ] White 3 - stud
- [ ] White 5 - yellow 4

Not 0 ohm:

- [ ] White 6 - lower clip: 68 ohm

Other:

- [ ] Fuel sensor: resistance, empty and full
- [ ] Photos of the gauge
