# Water Temp Gauge (original)

Photos: [photos/water_temp_gauge](photos/water_temp_gauge)

Status: the gauge works.

## Measured / seen

| What | Value |
|---|---|
| Width, with side plastic | ~37 mm |
| Width, without side plastic | ~27 mm |
| Depth, without threaded stud | ~20 mm |
| Shaft diameter | 1 mm |
| Shaft knurled end (needle fits here) | 2 mm |
| Travel | ~90 degrees, with start and stop (~95 between the marks, read from a photo) |

- The needle attaches to the middle shaft, on the front.
- The shaft moves easily by hand.
- The needle goes back by itself.
- Back: the threaded 7 mm stud is probably the ground.
- Back: the 2 yellow holes are for the pins that steer the needle.

## How it works

From photos, not confirmed by measurement.

- Type: cross-coil (air-core) gauge. No motor, no gears.
- Two fixed coils at 90 degrees turn a small magnet on the shaft (magnet is hidden, assumed).
- The ratio of the coil currents sets the angle: `angle ~ atan2(field_B, field_A)`.
- Needle return: probably a weak spring or a small magnet (not visible).
- The metal can is a magnetic shield, probably also ground.
- The wire spool on the side is a resistor. It looks like it connects one coil to the can (ground).
- Upper clip on the [main board](MAIN_BOARD.md) = temp sensor (blue pin 26). Traced on photos.
- Lower clip = + (from +12V through 68R), stud = ground. The [SI board](SERVICE_INDICATOR_BOARD.md) switches both, so the gauge needs the SI board to work in the cluster. From a schematic of a late SI board, not measured.
- The temp sensor is NTC: hotter = lower resistance to ground.

## Sensor resistance

From a video, not measured here: Garage-a-holic channel, "Part 38, Here's One Thing You Probably Didn't Know About The E30 Temp Cluster!".
A potentiometer was connected in place of the sensor (sensor wire to ground).

| Needle at | Sensor | Water temp |
|---|---|---|
| Cold mark (blue) | ~325 ohm | ~37 °C |
| End of the blue field | ~122 ohm | ~63 °C |
| First thin mark | ~70 ohm | ~81 °C |
| Middle | ~42 ohm | ~98 °C |
| Hot mark (red) | ~14 ohm | ~142 °C |

- Water temp is calculated with the formula from the video: `R = 0.00134 * e^(3842 / T)`, T in kelvin. It is an approximation, and the numbers come from auto subtitles.
- It gives 285 ohm at 40 °C and 40 ohm at 100 °C. The normal VDO 120 °C sensor has 287 and 38.5 ohm, so it is the same type or very close.
- A small change of resistance makes a big needle move when hot.
- 10 ohm in series with the sensor: the needle shows less, about 10 degrees F at 190 °F.
- Compare with the M3 oil temp gauge: [TACHOMETER_M3.md](TACHOMETER_M3.md).

## Quick test in the car

From the Bentley manual, cooling system, page 7. Engine off, ignition on, plug off the sensor (brown/violet wire).

| Do | Needle | Means |
|---|---|---|
| Plug off | Goes down | Gauge and wire are OK |
| Plug off | Stays high | Wire or gauge is shorted to ground |
| Touch the wire to ground, very short | Goes up | Gauge is OK. If it did not move before, the sensor is bad. |
| Touch the wire to ground, very short | Does not move | Wire is broken or gauge is bad |

## TODO

Resistance (gauge out of the car, no power):

| Between | Ohm |
|---|---|
| Pin 1 - stud | ? |
| Pin 2 - stud | ? |
| Pin 1 - pin 2 | ? |

- [ ] Mark which yellow hole is pin 1 and which is pin 2
- [ ] Check which yellow hole sits on the upper clip (sensor) when the gauge is mounted
- [ ] +12V and ground on the main board: see [MAIN_BOARD.md](MAIN_BOARD.md#todo)
- [ ] Height from the plastic mounting face to the shaft tip
- [ ] Distance between mounting holes, and from each hole to the shaft
- [ ] Free space around the gauge in the cluster

Do not put straight 12V on a pin before the resistance is known. It could overheat a coil.
