# M3 tachometer with oil temp gauge (original)

Photos: [photos/tachometer_m3](photos/tachometer_m3) (shop photos: gauge from Turner Motorsport, °F version; cluster rear from Motorsport24; and a clean picture of the dials, °C version, made from a 600 dpi scan)

The oil temp gauge probably works like the [water temp gauge](WATER_TEMP_GAUGE.md), but with its own connector: nothing comes from the main board. Not measured.

Compare: [normal cluster](photos/e30_non_M_cluster.jpg), [M3 cluster](photos/e30_m3_cluster_photo.jpeg).

Same idea as the [normal tachometer](TACHOMETER_WITH_ECO.md), but with an oil temp gauge in place of the eco gauge.

## Differences

| | Normal | M3 |
|---|---|---|
| Small gauge | Eco (fuel use) | Oil temp |
| Tachometer scale | Up to 7000 rpm | Up to 8000 rpm |
| Needles | White | Red |
| Small needle shaft | Closer to the tachometer shaft | ~11 to 12 mm lower |
| Tachometer pins (7 to 10) | Connected | Connected |
| Eco pins (3 to 6) | Connected | Pads are on the PCB, but empty: no pins |
| Small gauge is connected by | The main board | Its own black connector, through the back of the cluster |

## Pins to the main board

Same 10 pin header as the [normal tachometer](TACHOMETER_WITH_ECO.md#pins).

- Pins 1 to 6: not connected.
- Pins 7 to 10 (tachometer): same as normal, driven by the SI board. Not measured on an M3.

## Oil temp connector

Black, on the rear of the cluster, between the blue and yellow plugs. It goes through a hole in the rear cover.
Seen from the rear, cluster upright. [Photo](photos/tachometer_m3/tachometer_m3_from_the_cluster_back.jpeg)

| Position | Mark | What |
|---|---|---|
| Top | G | Temp sensor. G = "Geber", German for sensor. Not ground! |
| Right (vertical) | no mark | Ground. Metal plate held by the nut on the gauge stud. |
| Bottom | + | +12V |

- G and + are marked in the plastic. An [E30 Zone post](https://www.e30zone.net/forum/viewtopic.php?p=71508) gives the same pins. Not measured here.
- +12V: the same supply as the other gauges, fuse 10 (blue 23 or white 6), from the same post.
- The water temp gauge is the same: 2 contacts and a stud for ground.
- The side part of the housing means the plug fits only one way.

### Which plug

- Type: VDO 3-pole gauge plug, T shape, 6.3 mm flat contacts. Not proven, but the layout is the same.
- [VDO 999-115-015](https://vdo-webshop.nl/en/connectors/2707-10-pieces-vdo-cockpit-series-connector-housing-3-pole-999-115-015-410359069229.html) (made by Hirschmann or Tyco/AMP, housing only): S and + at the ends, ground in the side arm. S = sensor = G.
- The housing on the cluster also has round ends. Probably for a special BMW plug that locks. The simple VDO plug may fit the contacts, but may not lock.
- BMW part number of the plug: not found.
- Without a plug: three separate 6.3 mm female spade terminals, insulated.

## Seen on the photos

- The PCB has 8 pads in a row. Only 4 are soldered (red). Their tracks go to the tachometer.
- The other 4 pads are empty. Their tracks go to 4 more empty pads next to the black connector. Probably the eco gauge is soldered there on the normal version.
- So the PCB looks made for both versions.
- No track is seen from the PCB to the oil temp gauge.
- Three contacts in the black connector, see above.

| Scale | Marks |
|---|---|
| Tachometer | 0 to 8000 rpm, red from 7000 |
| Oil temp | 50, 100, 150 °C, or 120, 210, 300 °F on the US version |

## Oil temp dial

Measured on a 600 dpi scan, see the [clean picture](photos/tachometer_m3/gauge_face_flat.png). Angle from the 50 mark. The needle turns counterclockwise.

| °C | Angle |
|---|---|
| 50 | 0 |
| 75 | 16 |
| 100 | 37 |
| 110 | 53 |
| 120 | 71 |
| 130 | 84 |
| 140 | 93 |
| 150 | 100 |

- Picture: [gauge_face_flat.png](photos/tachometer_m3/gauge_face_flat.png). Real size (600 dpi), both dials straight and centered, oil temp below, transparent background, 4 flat colors: dial `#252D2B` (darker than the scan), white `#FFFFFF`, red `#BE3E3C`, clear plastic edge `#9EA7A3`. The distance between the two dials is not the real one.
- Only 50, 100 and 150 are printed. The thin marks are assumed to be 75, 110, 120, 130 and 140.
- The scale is not linear.
- Hole for the shaft: 6 mm. Screw holes: ~26 mm apart, ~12 mm above the shaft hole. Outer end of the marks: ~33 mm from the shaft.

## Oil temp sensor

Original: BMW 12 61 1 309 193. Its thread and resistance are not known here.

Possible sensor to buy:

| | |
|---|---|
| Part | [VDO 323-801-004-002N](https://vdo-webshop.nl/en/temperature-sensors/426-vdo-oil-temperature-sender-150c-m14.html) |
| Status | Discontinued. The shop gives A2C1754920001 as the new number. |
| Range | 50 to 150 °C |
| Resistance | 322.8 ohm at 50 °C, 61.9 ohm at 100 °C, 18.6 ohm at 150 °C |
| Thread | M14 x 1.5 |
| Contact | One 6.3 x 0.8 mm blade. Ground through the thread. |

- Similar: [A2C1754930001](https://vdo-webshop.nl/en/temperature-sensors/434-vdo-oil-temperature-sender-150c-m14.html). Same resistance and thread, other connector.
- Check the thread in the engine first. Many E30 oil temp sensors are [M12 x 1.5](https://leebmann24.com/dk/en/product/meyle-sensor-oil-temperature-meyle-original-true-to-oe-10528931), so M14 may not fit.
- Not proven that it reads right on the original M3 gauge. With an Arduino this does not matter: use the values above.

## Can the water temp gauge be reused for oil temp?

Short answer: the electric side almost fits, the mechanism does not. It turns the wrong way.

| | Water gauge | M3 oil gauge |
|---|---|---|
| Contacts | +, sensor, ground | Same |
| Sensor, cold mark | ~325 ohm | 322.8 ohm (50 °C) |
| Sensor, hot mark | ~14 ohm | 18.6 ohm (150 °C) |
| Needle travel, mark to mark | ~95 degrees | 100 degrees |
| Marks | Above the shaft | Below the shaft |
| Needle, cold to hot | Clockwise | **Counterclockwise** |

- Oil values: VDO 150 °C sensor, see [Oil temp sensor](#oil-temp-sensor). Not proven for the original M3 sensor.
- Direction: turning the gauge upside down (180 degrees) does not help. The needle then points down, but still turns clockwise: hot is on the left. Swapping + and ground does not help either.
- The M3 oil gauge is probably the same type of gauge, but made for the other direction.
- It would work with a mirrored dial (hot on the left), or if one coil is reversed inside the gauge. Not tried.

Where a water gauge needle would stand with the VDO oil sensor, from the middle of the scale (calculated):

| Oil °C | Ohm | Oil dial | Water gauge |
|---|---|---|---|
| 50 | 323 | -50 | -47 |
| 75 | ~132 | -34 | -34 |
| 100 | 62 | -13 | -13 |
| 120 | ~37 | 21 | ~6 |
| 150 | 18.6 | 50 | ~35 |

- Good up to 100 °C. Above that the water gauge would show too little, so the dial needs its own marks.
- Water angles are read from a small photo (about 3 degrees error). Between 42 and 14 ohm there is no data, so the hot end is a rough guess.

### Ways to get an oil temp gauge

The eco gauge and the oil gauge do not sit in the same place. On the [dial picture](photos/tachometer_m3/gauge_face_flat.png):

- Oil temp: the needle goes through the round hole in the small dial.
- Eco: the shaft is higher, in the notch between the two screws, ~11 to 12 mm above that hole. So its needle is longer.

| Way | Good | Bad |
|---|---|---|
| Eco gauge + Arduino ([oil temp project](../E30_OilTempClusterGauge/README.md)) | Works now, turns the right way | Needle too long and too high for the M3 dial |
| Water gauge, one coil reversed inside | Right shaft place possible, same sensor type, no Arduino | Must be opened. Not tried. |
| Water gauge, both coils on 4 wires + Arduino | Direction and scale set in software | Must be opened. Not tried. |
| [X27.168](alternatives/X27.168.md) + Arduino | Turns both ways, right shaft place possible | Needle must fit the shaft. Not tried. |

M3 dial with the eco gauge: the angles are different, because the shaft is higher. Calculated, counted from the 50 mark:

| °C | 50 | 75 | 100 | 110 | 120 | 130 | 140 | 150 |
|---|---|---|---|---|---|---|---|---|
| Angle, oil shaft | 0 | 16 | 37 | 53 | 71 | 84 | 93 | 100 |
| Angle, eco shaft | 0 | ~12 | ~27 | ~38 | ~52 | ~61 | ~68 | ~73 |

## Cluster on the rear photo

- Label: VDO 110.008/403/021, BMW 1 381 871, 12V, K=4838.
- K = speed sensor value, pulses per km. See [SPEEDOMETER.md](SPEEDOMETER.md).
- Round cap "Codierstecker" = coding plug, left of the oil temp connector.

## TODO

- [ ] Black connector: check G, + and ground with a multimeter
- [ ] Measure the contact width (6.3 mm?)
- [ ] Part number on the car side plug, and wire colors
- [ ] Oil temp gauge: resistance between the contacts
- [ ] Original oil temp sensor: thread size
- [ ] Original oil temp sensor: resistance at 50, 100 and 150 °C (VDO: 323, 62, 18.6 ohm)
- [ ] Is the oil gauge the same type inside as the water gauge?
- [ ] Does the water gauge fit behind the oil temp hole?
- [ ] Turn a water gauge upside down and warm up the sensor (or use a potentiometer): which way does the needle go?
- [ ] Does the M3 main board have a special hole for the connector? (the rear cover has one)
