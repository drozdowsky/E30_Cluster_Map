# BMW E30 Cluster - Documentation

Pinouts, circuits and gauges of the BMW E30 instrument cluster (Based on Late Model).

**[Open the interactive map](https://drozdowsky.github.io/E30_Cluster_Map/interactive/)** - click a pin and see where its track goes.

[![Interactive map of the main board](interactive/screenshot.jpg)](https://drozdowsky.github.io/E30_Cluster_Map/interactive/)

## How it fits together

- The main board connects the car (blue, white and yellow plugs) to the gauges and lamps.
- The service indicator (SI) board drives the tachometer and the eco gauge, and switches the water temp gauge on.
- The speedometer gets pulses from the speed sensor, and sends the speed to the SI board and the on-board computer.
- Water temp and fuel gauges show the resistance of their sensors.

Most connections are traced on photos. Check with a multimeter before you connect power.

## Original parts

- [Main board](MAIN_BOARD.md) - connectors and pinout
- [Tachometer with eco gauge](TACHOMETER_WITH_ECO.md) - pins, how it works, TODO
- [M3 tachometer](TACHOMETER_M3.md) - oil temp gauge in place of the eco gauge
- [Clock](CLOCK.md) - in place of the tachometer on base models
- [Speedometer](SPEEDOMETER.md) - pins, TODO
- [Service indicator board](SERVICE_INDICATOR_BOARD.md) - pins, chips, how it works, lights, faults
- [Water temp gauge](WATER_TEMP_GAUGE.md) - how it works, sizes, test, TODO
- [Fuel gauge](FUEL_GAUGE.md) - contacts, TODO

## Folders

- `photos/` - photos of the cluster, and the BMW pinout
  - `e30_non_M_cluster.jpg` - full normal cluster, front (US version)
  - `e30_m3_cluster_photo.jpeg` - full M3 cluster, front
  - `main_board/` - main board, front and rear
    - `front1_cutout.webp` - front, background removed (used in the map)
  - `tachometer_m3/` - M3 tachometer with oil temp gauge
    - `gauge_face_flat.png` - clean picture of both dials, real size at 600 dpi
  - `water_temp_gauge/` - water temp gauge
- [interactive/](interactive/index.html) - the interactive map, one HTML file, works offline too

## Related

- [BMW-E30-Gauge-Cluster-Late-Model](https://github.com/Ansel84/BMW-E30-Gauge-Cluster-Late-Model) - KiCad schematics of a late main board and SI board, by Reagan Ansel
