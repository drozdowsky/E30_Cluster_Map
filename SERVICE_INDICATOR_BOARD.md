# Service indicator (SI) board

Small board at the bottom of the cluster. It does more than the service lights:

- Drives the [tachometer and eco gauge](TACHOMETER_WITH_ECO.md).
- Switches the power of the [water temp gauge](WATER_TEMP_GAUGE.md).
- Counts and shows the service interval.

## Sources

- **Schematic**: Reagan Ansel, [BMW-E30-Gauge-Cluster-Late-Model](https://github.com/Ansel84/BMW-E30-Gauge-Cluster-Late-Model) (MIT license, read in December 2026). KiCad files, [SI schematic PDF](https://github.com/Ansel84/BMW-E30-Gauge-Cluster-Late-Model/blob/main/Schematics/E30_Late_Cluster_SI.pdf) and [lights PDF](https://github.com/Ansel84/BMW-E30-Gauge-Cluster-Late-Model/blob/main/Schematics/BMW_E30_Late_Cluster_SI_LEDs.pdf).
- **Manual**: Bentley E30, US cars, 1984 to 1990, electrical pages 23 to 25.

The schematic is for a late board (1988 and newer): Motometer, BMW 1 394 248, on the label also 9 4401 353 42.
It is a copy made for a new board, so some parts can differ from the original.
Our own SI board is not opened. Nothing here is measured on it.

## Header to the main board

Our pads have no number for the gap. BMW and the schematic count the gap as pin 6, so from there their number is one higher.

| Our pad | BMW / schematic pin | Signal | Direction | On the SI board |
|---|---|---|---|---|
| 1 | 1 | Temp gauge + | out | From +12V (term. 15), transistor and 68R |
| 2 | 2 | Temp gauge ground | out | Transistor to ground |
| 3 | 3 | Water temp sensor | in | 1k5 to ground, 4.7V zener, then U1 |
| 4 | 4 | SI reset | in | 470R, 5.1V zener, then U4 |
| 5 | 5 | +12V, ignition (term. 15) | in | |
| - | 6 | Gap, not used | | |
| 6 | 7 | Ground (term. 31) | in | |
| 7 | 8 | +12V, battery (term. 30) | in | |
| 8 | 9 | Engine speed (term. 1) | in | 2k21, 10k, 5.1V zener, then U1 |
| 9 | 10 | Injection signal (term. 11) | in | Diode, 47k, 4.7V zener, then U1 |
| 10 | 11 | Vehicle speed (speedometer A) | in | Diode, then U1 |
| 11 | 12 | Eco 2+ | out | U3, 82R |
| 12 | 13 | Eco 2- | out | U3 |
| 13 | 14 | Eco 1- | out | U3 |
| 14 | 15 | Eco 1+ | out | U3, 82R |
| 15 | 16 | Tach 1+ | out | U2 |
| 16 | 17 | Tach 1- | out | U2 |
| 17 | 18 | Tach 2+ | out | U2 |
| 18 | 19 | Tach 2- | out | U2 |

## Main parts

| Part | Type | Job |
|---|---|---|
| U1 (D1 on the board) | ITT SAF1190-196 | Main controller: reads the signals, controls both gauge drivers |
| U2 (D2) | ITT V3003-393 | Tachometer coil driver |
| U3 (D3) | ITT V3004-520 | Eco gauge coil driver |
| U4 (D4) | ITT SAF1194-280 | Service interval: lights, reset, battery backup |
| U5 | LP2950, 5V | Regulator, from battery +12V |

- U1 to U4 are special ITT chips. They are hard to replace.

## How it works

**Power**

- +12V battery (term. 30) feeds the 5V regulator all the time.
- +12V ignition (term. 15) feeds the lights and switches the gauges on.
- The gauge drivers have their own supply: a 9.1V zener and a transistor, so about 8.5V (calculated).

**Tachometer and eco gauge**

- U1 calculates, U2 and U3 drive the coils.
- The coils get 8.5V or less, never the full 12V. Good to know when you drive such a gauge from another circuit.
- Eco coils have 82R in series, on Eco 1+ and Eco 2+. Tachometer coils have none.

**Water temp gauge**

- One pin of U1 switches both the + and the ground of the gauge, with two transistors.
- U1 also reads the sensor. Probably it switches the gauge off for a moment to read it.
- So: no SI board, no water temp gauge.

**Coding plug** (round cap on the rear, "Codierstecker")

| Pin | Signal |
|---|---|
| 1 | Clock |
| 3 | +5V |
| 5 | Data |
| 7 | Chip select |
| 2, 4, 6, 8 | Ground |

- U1 talks to it with 3 wires, so it probably holds a small memory chip, not only wire links. It probably stores data of the engine version.
- The one on our M3 cluster is BMW 1 380 873.

**Backup batteries**

- Late board: two 3V cells in parallel, each with a diode. The diodes block charging, so these are lithium cells, not rechargeable. The new board uses size CR14250.
- The manual describes another version: NiCd batteries, charged by the board.
- Look which one you have before you buy batteries.

## Lights

5 green, 1 yellow and 1 red LED, plus 3 bulbs, on a small board with a 12 pin connector.

| Pin | Goes to |
|---|---|
| 1 | +12V ignition, for the 3 bulbs |
| 2 | + of all LEDs (a bit over 4V, calculated) |
| 3 | Red LED |
| 4 | Yellow LED |
| 5 | Green 5 |
| 6 | Green 4 |
| 7 | Green 3 |
| 8 | Green 2 |
| 9 | Inspection bulb |
| 10 | 12 month (clock) bulb |
| 11 | Oil service bulb |
| 12 | Green 1 |

- LEDs: 160R in series each, U4 pulls them to ground.
- Bulbs: a BC337 transistor each, to ground.

## Rebuild or repair

- Values are in the [parts list](https://github.com/Ansel84/BMW-E30-Gauge-Cluster-Late-Model/tree/main/BOMs) of the project.
- R28 is 200k in the schematic but 200R in the parts list. 200k is right: with 200R the 9.1V supply could not work.

## Faults

From the manual.

| What you see | Probable cause |
|---|---|
| All lamps on, reset does not work | Backup batteries empty. First check +12V and ground. |
| Green lamps go out about 175 to 200 miles after a reset | Eco gauge. The manual says the SI gets its distance from it. |

- The second row may not fit this cluster: here the SI board drives the eco gauge, and gets the speed from speedometer pin A.

## Work on it

From the manual.

- Sensitive to static electricity.
- To remove: take the gauges out, remove the light duct, pull the board out.
- Fuse 21 (7.5 A), blue 2 = battery +12V. Ground = blue 20 on cars built after January 1988.
- For older cars the manual says ground is blue 16. The same manual has blue 16 as the alternator lamp (D+). Probably a printing error for white 16, which is ground.
- Reset: with a tool on the diagnostic socket in the engine bay. The signal comes in on blue 22.
- NiCd version only: the memory lasts up to 4 months without the car battery. Charging starts about 1 minute after +12V is connected. Then reset. Keep +12V for 3 hours or more. Full after about 85 hours.

## TODO

- [ ] Photos of our SI board, both sides. Part number and maker.
- [ ] Which battery type is on it?
- [ ] Measure the tachometer coils while running: is it 8.5V or less?
