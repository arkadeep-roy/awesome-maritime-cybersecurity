# GNSS and GPS Tools

GNSS security matters because GPS/GNSS feeds ECDIS, AIS position data, timing, bridge systems, dynamic positioning, and fleet telemetry.

## GNSS-SDR

Labels: `rf`, `defensive`, `research`, `lab`

Open-source software-defined GNSS receiver.

- [Website](https://gnss-sdr.org)
- [Repository](https://github.com/gnss-sdr/gnss-sdr)

Install:

```bash
sudo apt-get update
sudo apt-get install gnss-sdr
```

Build:

```bash
git clone https://github.com/gnss-sdr/gnss-sdr.git
cd gnss-sdr
mkdir build
cd build
cmake ..
make
sudo make install
```

Maritime use cases:

- GNSS receiver research.
- Spoofing and jamming detection research.
- Multi-constellation signal analysis.
- Defensive navigation-resilience testing.

## GPS-SDR-SIM

Labels: `rf`, `offensive-research`, `lab`

GPS signal simulation tool used in GNSS security research.

- [Repository](https://github.com/osqzss/gps-sdr-sim)

Build:

```bash
git clone https://github.com/osqzss/gps-sdr-sim.git
cd gps-sdr-sim
make
```

Maritime use cases:

- Controlled GPS receiver testing.
- ECDIS/GNSS receiver behavior research.
- Defensive spoofing-detection validation.
- Cyber-range exercises.
- Understanding GPS signal-generation attack classes.

## bladeGPS

Labels: `rf`, `offensive-research`, `lab`

Real-time GPS signal-generation research tool for bladeRF.

- [Repository](https://github.com/osqzss/bladeGPS)

Maritime use cases:

- Real-time GNSS simulation in controlled lab environments.
- Dynamic receiver behavior testing.
- Defensive validation for navigation resilience.

## FarSec Hudhud Community

Labels: `defensive`, `research`

Open-source (MIT) offline analyzer that reads recorded u-blox `.ubx` receiver logs and drone flight logs, and reports signs of GNSS jamming and spoofing. It only reads files and never transmits.

- [Repository](https://github.com/farsecpk/hudhud)
- [Validation method and limits](https://github.com/farsecpk/hudhud/blob/main/VALIDATION.md)

Install:

```bash
pip install farsec-hudhud
hudhud analyze receiver.ubx --html report.html
```

Maritime use cases:

- Review a recorded u-blox receiver log after a suspected interference event.
- Compare receiver noise, gain, satellite signal strength, and fix loss on one timeline.
- Teach what jamming looks like in receiver data.

Limitations: maritime-relevant, not maritime-specific. It was tested on drone flights and on public Jammertest 2024 land recordings, not on a vessel. It analyzes logs after the event and does not replace onboard alarms.

## GPSJam

Labels: `data`, `defensive`, `osint`

Public GNSS interference visualization project.

- [Website](https://gpsjam.org)

Maritime use cases:

- Track broad GNSS interference areas.
- Compare vessel anomaly reports with regional GNSS interference.
- Support incident writeups and threat-landscape monitoring.
