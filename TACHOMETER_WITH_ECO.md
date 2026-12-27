# Tachometer with eco gauge (original)

Interactive map: [interactive/index.html](interactive/index.html), zoom "Tacho + speedo"

One unit with two gauges: tachometer (engine speed) and eco gauge (fuel use).

## Dial

From the photo of a [normal US cluster](photos/e30_non_M_cluster.jpg):

- Tachometer: 0 to 7000 rpm, red from a bit above 6000. The limit can be different on other engines.
- Eco gauge, US version: MPG, high on the left, 0 on the right. The European version shows l/100km, 0 on the left. The needle rests on the left, "low fuel use" side.
- White needles.
- The eco needle comes out from under the tachometer dial. Its shaft is hidden behind it.

## Pins

10 pins, counted from the bottom, front side, board upright. Names are read on the gauge.
"Goes to" is traced on the photos, not checked with a multimeter.

| Pin | Name | Goes to |
|---|---|---|
| 1 | +12V permanent | Not connected on the tachometer. Only for the [clock](CLOCK.md). |
| 2 | Ground | Not connected on the tachometer. Only for the [clock](CLOCK.md). |
| 3 | Eco 2+ | SI header pad 11 |
| 4 | Eco 2- | SI header pad 12 |
| 5 | Eco 1- | SI header pad 13 |
| 6 | Eco 1+ | SI header pad 14 |
| 7 | Tach 1+ | SI header pad 15 |
| 8 | Tach 1- | SI header pad 16 |
| 9 | Tach 2+ | SI header pad 17 |
| 10 | Tach 2- | SI header pad 18 |

- The tachometer has no power supply of its own. The SI board drives the coils.
- The 8 coil pins go only to the SI (service indicator) board.
- The BMW wiring manual (ETM, page 6210-3, read in the oil temp project) also has eco on SI pins 11 to 14, and speed on SI pin 10.

## How it works

From the [oil temp project](../E30_OilTempClusterGauge/README.md).

- Both gauges are cross-coil, like the [water temp gauge](WATER_TEMP_GAUGE.md): two coils, a magnet on the shaft.
- The SI board drives both needles, 4 wires each.
- The SI board needs: engine speed (term. 1), injection signal (term. 11), vehicle speed (speedometer A).
- The injection signal comes from blue 11, through yellow 25 and yellow 12, to SI header pad 9.
- On the SI board the coil supply is about 8.5V, and the eco coils have 82R in series. See [SERVICE_INDICATOR_BOARD.md](SERVICE_INDICATOR_BOARD.md).
- The Bentley manual shows another version: a tachometer with its own electronics, fed with term. 11 (blue 11) and the speed signal. Here the SI board does that job.
- Coil: ~270 ohm, both gauges (measured). Coils 1 and 2 are separate.
- Current: ~19 mA at 5V, 33 mA at 9V, 44 mA at 12V. 5V moves the needle well.

Eco needle position, measured at 5V, European scale. The needle moves left to right (counterclockwise).

| Coil 1 | Coil 2 | Field angle | l/100km |
|---|---|---|---|
| off | + | 0 | 0 |
| + | + | 45 | 12 to 14 |
| + | off | 90 | 24 |
| + | weak - | ~112 | 30 |
| + | - | 135 | past 30, at the stop |

With no power the needle goes back to 0 slowly.

## M3: oil temp instead of eco

The M3 has an oil temp gauge in this place. The 4 eco pins (3 to 6) are not connected.
See [TACHOMETER_M3.md](TACHOMETER_M3.md).

## TODO

Multimeter, board out of the car, no power. All should be close to 0 ohm:

- [ ] Pins 3 to 10 - SI header pads 11 to 18
- [ ] Blue 11 - SI header pad 9 (injection signal)

Not 0 ohm:

- [ ] Blue 7 - yellow 11 (engine speed to the SI board): 10k

Other:

- [ ] Photos of the tachometer
