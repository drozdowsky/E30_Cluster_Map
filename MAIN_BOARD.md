# Main board

Board number: X 16.120-8495

Photos: [photos/main_board](photos/main_board)
BMW pinout: [photos/E30clusterpinout.jpg](photos/E30clusterpinout.jpg)
Interactive map: [interactive/index.html](interactive/index.html)

The pin tables come from the BMW pinout, checked against the Bentley manual. Only the tracks in "Traced" were followed on the photos.
Nothing is checked with a multimeter yet.

Second source: Reagan Ansel, [BMW-E30-Gauge-Cluster-Late-Model](https://github.com/Ansel84/BMW-E30-Gauge-Cluster-Late-Model) (MIT license). It has a full schematic of a very similar board (BMW 1 377 374, X 16-120.8157, VDO), and an old [BMW drawing](https://github.com/Ansel84/BMW-E30-Gauge-Cluster-Late-Model/blob/main/BMW_E30_Late_Cluster_Nexus/Resources/Schematic%20BMW%20Document.pdf) of the main board from 1987.
Both agree with our tracks. They also give the part values and the links hidden under the plugs.

## Pin order

The numbers are printed on the front (copper side). The rear is mirrored.

| Connector | Rear position | Pin 1, seen from the front | Pin 1, seen from the rear |
|---|---|---|---|
| Blue (I) | left | bottom left | bottom right |
| White (II) | right | bottom left | bottom right |
| Yellow (III) | bottom center | bottom right | bottom left |

- Blue and white: 1 to 13 go up in one column, 14 to 26 go up in the other. 14 is next to 1.
- Yellow: 1 to 13 are the bottom row, 14 to 26 the top row. 14 is above 1.

## Traced on the photos

| From | To |
|---|---|
| Blue 26 (temp sensor) | Upper temp gauge clip, then SI header pad 3. Uses the wire jumper in the corner. |
| Blue 22 (SI reset) | SI header pad 4 |
| Temp gauge lower clip | SI header pad 1 only |
| Temp gauge stud | SI header pad 2 only |
| White 3 (ground) | Fuel gauge stud |
| White 4 (fuel sensor) | Upper fuel gauge clip and yellow 5 |
| Blue 19, white 6, yellow 2 (+12V term. 15) | Joined. SI header pad 5, fuel gauge lower clip (through a resistor), and the +12V side of 5 lamps |
| Blue 20, white 8 (ground) | Joined. Speedometer 31, turn and high beam lamps |
| White 21 (ground) | Yellow 6, SI header pad 6, tachometer header pin 2 (clock), fog lamps |
| Blue 3 (term. 61) | Speedometer 61. Uses a wire jumper. |
| Blue 7 (term. 1) | Yellow 24, through a resistor on the rear |
| Blue 11 (injection) | Yellow 25 |
| Blue 6 (term. 15) | Blue 10 |
| White 10 | Speedometer A. Uses a wire jumper. |
| White 12 (31b) | Speedometer 31b |
| White 13 (R), yellow 13 (R) | Speedometer +. The yellow side uses a wire jumper behind the yellow plug. |
| Yellow 26 (analog speed) | SI header pad 10, then speedometer A |
| Yellow 23, blue 2 (+12V battery) | Tachometer header pin 1, only for the clock. Uses a wire jumper. |
| Yellow 22 (term. 50) | Blue 1 |
| Yellow 10 (+12V battery) | SI header pad 7 |
| Yellow 11 (term. 1, engine speed) | SI header pad 8 |
| Yellow 12 (injection signal) | SI header pad 9 |
| Yellow 1 (ground) | Yellow 16, yellow 19, brake lining lamp |
| Yellow 14 | Yellow 15 |
| Tachometer pins 3 to 10 (coils) | SI header pads 11 to 18 |

- "SI header" is the long row at the bottom edge. Pad 1 is marked on the front, on the right.
- SI header has 18 pads: 1 to 5 on the right, 6 to 18 on the left. Numbers go right to left.
- BMW counts the gap as pin 6, so from there the BMW number is one higher. See [SERVICE_INDICATOR_BOARD.md](SERVICE_INDICATOR_BOARD.md).
- White 10, yellow 12 and yellow 16 are "free" in the BMW table, but they are used here.
- Yellow 6 and 19 are "parking brake" in the BMW table, but here they are on ground.
- White 25 (5V in the BMW table): no track seen, and not connected in the BMW drawing.
- Pins of the gauges: [tachometer](TACHOMETER_WITH_ECO.md), [M3 tachometer](TACHOMETER_M3.md), [speedometer](SPEEDOMETER.md), [clock](CLOCK.md), [fuel gauge](FUEL_GAUGE.md).
- Upper and lower clip: with the board upright. The gauge pins go into these clips.
- Temp gauge lower clip and stud: + and ground, switched by the SI board. See [SERVICE_INDICATOR_BOARD.md](SERVICE_INDICATOR_BOARD.md).
- The SI pads do not match the BMW table V. Example: the temp sensor is on pad 3 here, but pin 6 in the table. Do not trust table V for this board.

### Joined under the plugs

Pins that sit next to each other in the two rows, joined under the solder. From the BMW drawing and the schematic. Not visible on our photos.

| Plug | Joined pairs | Signal |
|---|---|---|
| Blue | 3 - 16 | Term. 61 |
| Blue | 6 - 19, 10 - 23 | Term. 15 |
| White | 3 - 16, 8 - 21 | Ground |
| Yellow | 2 - 15 | Term. 15 |
| Yellow | 3 - 16, 6 - 19 | Ground |
| Yellow | 4 - 17 | Low fuel |
| Yellow | 5 - 18 | Fuel level |
| Yellow | 7 - 20 | Backlight + |
| Yellow | 8 - 21 | Backlight ground (31g) |
| Yellow | 9 - 22 | Term. 50 |
| Yellow | 10 - 23 | Battery +12V |
| Yellow | 11 - 24 | Engine speed |
| Yellow | 12 - 25 | Injection signal |

White 16 also joins the white 21 track. On our photo this spot is not clear.

What this means:

- All ground pins are one net. White 16 and blue 20 are the inputs from the car.
- All term. 15 pins are one net, except blue 14 (battery lamp).
- The injection signal goes blue 11 - yellow 25 - yellow 12 - SI header pad 9.
- Yellow 3, 17 and 18 are "free" in the BMW table, but they carry a signal.

## Lamps

Names are the symbols on the cluster front. Tracks are followed on the photos.

| Lamp | Place, seen from the front | One side | Other side |
|---|---|---|---|
| Turn left | Top center, left | White 7 | Ground (blue 20, white 8) |
| Turn right | Top center, right | Blue 13 | Ground (blue 20, white 8) |
| High beam | Center, below the turn lamps | Blue 12 | Ground (blue 20, white 8) |
| Check engine | Center, above the yellow plug | Blue 4 | +12V term. 15 |
| Low fuel | Left edge, next to the fuel gauge | White 5, yellow 4 | +12V term. 15 |
| Temp warning | Right edge, next to the temp gauge | Blue 25 | Blue 23 (+12V) |
| Front fog | Bottom row | White 22 | Ground (white 21) |
| Rear fog | Bottom row | White 14 | Ground (white 21) |
| Park brake | Bottom row | White 1 | +12V term. 15 |
| Brake lining | Bottom row | Transistor, see below | Ground (yellow 1) |
| Brake | Bottom row | Blue 17 | +12V term. 15 |
| Battery | Bottom row | Blue 14 | Blue 16 |
| Oil | Bottom row | Blue 18 | +12V term. 15 |
| Backlight, left and right | Two big holders | White 23, yellow 20 (58k) | White 24, yellow 21 (31g) |

- Rear fog has no symbol on our cluster fronts. The name comes from white 14.
- One more bulb holder, right of the check engine lamp: no track seen, use not known. The BMW drawing shows it dashed: an option, with one side on +12V.
- The other bottom holes have no contacts. On the M3 cluster the ABS lamp is in one of them, between brake and battery.
- 31g is a regulated ground: it dims the backlight.

Parts on the rear:

| BMW name | Part | Between | Job |
|---|---|---|---|
| D64 | Diode 1N4004 | Blue 3 (alternator) - park brake lamp | Lamp test before the engine runs |
| D6 | Diode 1N4004 | Blue 16 (alternator) - brake lamp | Lamp test before the engine runs |
| D8 | Diode 1N4004 | Blue 1 (starter) - brake lining lamp | Lamp test while cranking |
| R3 | 68R 1W, big grey | +12V term. 15 - fuel gauge lower clip | Gauge supply |
| R5 | 220R 1W | +12V term. 15 - blue 21 (brake pads) | Feeds the sensor loop |
| R10 | 10k | Blue 7 - yellow 24 | Protects the engine speed line |
| R11 | 4k7 | White 26 - ground | Pull-down |
| R12 | 390R 0.5W | White 26 - transistor base | |
| Q1 | Transistor, PNP, like BC327 | D7 - brake lining lamp | Switches the lamp |
| D7 | Diode 1N4004 | +12V term. 15 - transistor | |
| R9 | 10R | Transistor - brake lining lamp | |
| C1, C2 | 4n7 | White 26, and transistor output, to +12V term. 15 | Noise filter |

- Values: BMW drawing and schematic. The color bands of R5, R9, R10 and R12 on our photos look the same.
- C1 and C2 look like yellow resistors.

Brake lining lamp: +12V goes through R5, out on blue 21, through the pad sensors, and back on white 26.

- Pads good: white 26 is high, the transistor is off, the lamp is off.
- Sensor worn through (loop open): R11 pulls white 26 down, the transistor turns on, the lamp is on.
- Without the sensors: join blue 21 and white 26, and the lamp stays off.

## Cross-check with the Bentley manual

Bentley E30 service manual, US cars, 1984 to 1990. Page = page in the electrical chapter.
The manual names: C1 = blue, C2 = white, C3 = yellow, C4 = gauges header (16 pins), C5 = SI header (19 pins).
Wire: size in mm2 and color, on the car side.

| Pins | Manual says | Wire | Page | Our photos |
|---|---|---|---|---|
| Blue 1 - yellow 22 | Joined. Term. 50 | 0.5 black/yellow | 48 | same |
| Blue 2 - yellow 23 | Joined. Term. 30, fuse 21 | 0.5 red/green | 48 | same |
| White 13 - yellow 13 - speedometer + | Joined. Term. R, fuse 12 | 0.5 violet | 49 | same |
| Yellow 26 - speedometer A | Joined. Speed output | 0.5 brown/red | 49 | same |
| White 6 - yellow 2 | Joined. Term. 15, fuse 10 | 0.5 green/white | 49 | same |
| White 4 - yellow 5 | Joined. Fuel level | 0.5 brown/grey | 49 | same |
| White 5 - yellow 4 | Joined. Low fuel switch | 0.5 brown/grey | 49 | same |
| White 16 - yellow 1 | Joined. Ground | 0.5 brown | 48 | not seen, but the same in the BMW drawing |
| Blue 11 - yellow 25 | Joined. Injection signal, from the engine control unit | 0.5 yellow/white | 49 | same |
| Blue 14 - lamp - blue 16 | Alternator lamp, from term. 15 to D+ | 2.5 green, 0.5 blue | 18 | same |
| Blue 23 - lamp - blue 4 | Check control lamp | 0.5 green/white, 0.5 white/black | 51 | same (blue 19 is joined with blue 23) |
| White 7 - lamp - white 16 | Turn signal left | 0.5 blue/red | 35 | same (all grounds are joined) |
| Blue 13 - lamp - white 16 | Turn signal right | 0.5 blue/black | 35 | same (all grounds are joined) |
| Blue 20 | Ground | | 24 | lamp ground |

- All these pins agree with the BMW tables below.
- Yellow is mostly an output plug: it feeds the on-board computer.
- Late 1986 and newer cars have a resistor across the alternator lamp (blue 14 to 16), so the alternator still starts when the lamp is dead. Not found on this board: no resistor sits on both tracks. The schematic of the other board has 150R there (R2).
- Header C4: the manual has speedometer A on 15 and + on 16, like BMW table IV. It also gives the tachometer the speed signal on pin 4, and its own electronics. This board is another version: 10 + 5 pins, and the tachometer has only coils.
- One conflict inside the manual: ground of the SI board on blue 16 for older cars. See [SERVICE_INDICATOR_BOARD.md](SERVICE_INDICATOR_BOARD.md).

### Quick test on the car

Cluster out, plugs off, ignition on. Measure on the car side plugs:

| Pin | Must be |
|---|---|
| Blue 2 | +12V, also with ignition off |
| Blue 14, blue 23, white 6, white 13 | +12V |
| Blue 20, white 16 | Ground |

- No +12V: check fuses 10, 12 and 21.
- No ground: the ground point is behind the dash, above the brake pedal.

### Taking it apart

- Disconnect the battery. The manual removes the steering wheel first. Cars with airbag: leave that to a dealer.
- 2 screws hold the cluster in the dash, 9 screws hold the rear cover.
- Gauges: screws on the rear, then pull from the front.
- Bulb holders: turn 90 degrees.

## Blue (I)

| Pin | Description | Signal | Input |
|---|---|---|---|
| 1 | Term. 50 | +12V | x |
| 2 | Term. 30 | +12V | x |
| 3 | Term. 61 | +12V | |
| 4 | Central warning lamp | frequency | x |
| 5 | Free | | |
| 6 | Term. 15 | +12V | |
| 7 | Term. 1 | +12V | x |
| 8 | Free | | |
| 9 | Free | | |
| 10 | Term. 15 | +12V | |
| 11 | Term. 11 (injection line) | +12V (frequency) | x |
| 12 | Term. 56a (high beam) | +12V | x |
| 13 | Turn signals right | +12V | x |
| 14 | Term. 15 (charge control) | +12V | x |
| 15 | Free | | |
| 16 | Term. 61 (charge control) | +12V | x |
| 17 | Brakes | ground | x |
| 18 | Oil pressure | ground | x |
| 19 | Term. 15 | +12V | |
| 20 | Term. 31 | ground | x |
| 21 | Brake pads | ground | x |
| 22 | SI reset (diagnostic socket) | +5V | x |
| 23 | Term. 15 | +12V | x |
| 24 | Free | | |
| 25 | Temp. warning lamp | ground | |
| 26 | Temp. sensor | resistance | x |

## White (II)

| Pin | Description | Signal | Direction |
|---|---|---|---|
| 1 | Parking brake | ground | in |
| 2 | Free | | |
| 3 | Term. 31 | ground | |
| 4 | Fuel level sensor | resistance | in |
| 5 | Tank warning lamp | resistance | in |
| 6 | Term. 15 | +12V | in |
| 7 | Turn signals left | +12V | in |
| 8 | Term. 31 | ground | |
| 9 | Free | | |
| 10 | Free | | |
| 11 | Free | | |
| 12 | Term. 31b | frequency | in |
| 13 | Term. R | +12V | in |
| 14 | Rear fog light | +12V | in |
| 15 | Free | | |
| 16 | Term. 31 | ground | in |
| 17 | Free | | |
| 18 | Free | | |
| 19 | Free | | |
| 20 | Free | | |
| 21 | Term. 31 | ground | |
| 22 | Front fog lamps | +12V | in |
| 23 | Term. 58k | +12V | in |
| 24 | Term. 31g | regulated | in |
| 25 | 5V outlet | 5V | out |
| 26 | Brake pads | ground | in |

## Yellow (III)

| Pin | Description | Signal | Output |
|---|---|---|---|
| 1 | Term. 31 | ground | x |
| 2 | Term. 15 | +12V | x |
| 3 | Free | | |
| 4 | Tank warning lamp | resistance | x |
| 5 | Fuel level sensor | resistance | x |
| 6 | Parking brake | ground | |
| 7 | Term. 58f | +12V | x |
| 8 | Term. 31g (hard to read) | regulated | x |
| 9 | Term. 50 | +12V | x |
| 10 | Term. 30 | +12V | x |
| 11 | Term. 1 | +12V | x |
| 12 | Free | | |
| 13 | R | +12V | x |
| 14 | Term. 15 | +12V | x |
| 15 | Term. 15 | +12V | x |
| 16 | Free | | |
| 17 | Free | | |
| 18 | Free | | |
| 19 | Parking brake | ground | |
| 20 | Term. 58k | +12V | x |
| 21 | Term. 31g | regulated | x |
| 22 | Term. 50 | +12V | x |
| 23 | Term. 30 | +12V | x |
| 24 | Term. 1 | +12V | x |
| 25 | Term. 11 | +12V (frequency) | x |
| 26 | Analog speed. outlet | frequency | x |

## Inside headers (BMW tables IV and V)

- Table IV, pins 12 to 16 match the speedometer: 61, 31, 31b, A, R (top to bottom).
- Table IV, pins 1 to 11 do not match the 10 pin tachometer header here.
- Table V does not match the SI header here.

| Pin | IV (tach / EC / clock / speed.) | V (service indicator) |
|---|---|---|
| 1 | Term. 15 | Term. 31 |
| 2 | Term. 11 | Brake pad wear indicator |
| 3 | Term. 31 | Temp. gauge |
| 4 | Analog speed. | Brake pads |
| 5 | R | SI reset |
| 6 | 4/6 cyl. | Temp. sensor |
| 7 | Speed pulse | Term. 15 |
| 8 | Distance pulse | - |
| 9 | 5V | - |
| 10 | Term. 30 | - |
| 11 | Term. 1 | - |
| 12 | Term. 61 | Term. 50 |
| 13 | Term. 31 | Term. 30 |
| 14 | Term. 31b | 5V |
| 15 | Analog speed. | Distance pulse |
| 16 | R | Speed pulse |
| 17 | | 4/6 cylinders |
| 18 | | Free |
| 19 | | Brake pads |

## Terminal numbers

German DIN codes. General knowledge, not from the pinout picture.

| Term. | Meaning |
|---|---|
| 1 | Ignition coil (rpm signal) |
| 11 | Injection signal (fuel use) |
| 15 | +12V with ignition on |
| 30 | +12V always, from battery |
| 31 | Ground |
| 31b | Switched ground |
| 50 | Starter |
| 56a | High beam |
| 58k | Backlight +12V |
| 58f | Lights. Exact use not known. |
| 31g | Backlight ground, regulated (dims the light) |
| 61 | Alternator charge |
| R | +12V accessory position |

## TODO

Multimeter, board out of the car, no power. All should be close to 0 ohm:

- [ ] Blue 26 - upper temp gauge clip
- [ ] Blue 26 - SI header pad 3
- [ ] Lower temp gauge clip - SI header pad 1
- [ ] Temp gauge stud - SI header pad 2
- [ ] Yellow 22 - blue 1
- [ ] Yellow 6, 10, 11, 12 - SI header pads 6, 7, 8, 9
- [ ] White 6 - yellow 2, blue 19 and SI header pad 5
- [ ] White 21 - yellow 6 and SI header pad 6
- [ ] Blue 3 - speedometer pin 5
- [ ] White 5 - yellow 4, white 4 - yellow 5
- [ ] White 23 - yellow 20, white 24 - yellow 21
- [ ] White 16 - yellow 1
- [ ] Pairs under the plugs: first white 16 - blue 20, blue 11 - yellow 12, blue 2 - yellow 10, blue 19 - blue 23
- [ ] Tachometer, speedometer, clock and fuel gauge: see their own files

Not 0 ohm:

- [ ] Blue 14 - blue 16, lamp removed: is there a resistor?
- [ ] Blue 7 - yellow 24: 10k
- [ ] Blue 23 - blue 21: 220 ohm
- [ ] White 6 - fuel gauge lower clip: 68 ohm
- [ ] White 26 - ground: about 4.7k

With the SI board connected:

- [ ] Temp gauge stud - blue 20 (is it ground?)
- [ ] Lower temp gauge clip: is it +12V with ignition on?
