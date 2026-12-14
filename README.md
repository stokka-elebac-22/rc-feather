# rc-feather

Rev 1.0, Max-IT AS. Main controller board for an RC vehicle built around an Adafruit Feather (A1). Compared to the ATmega variant (`maxit-as/RC-Project-PCB`) it uses a Feather board, an LB1948 motor driver (U3), a TPS560430 step-down regulator (VR1) and a TLV1117-5.0 (U5), and adds a PA1010D GPS (U4), a BME280 module (U2) and headers for ultrasonic sensors, a distance sensor, an MPU-9250 IMU and a CAN module.

![Top](docs/pcb-top.png)

![Angled](docs/pcb-angled.png)

![Bottom](docs/pcb-bottom.png)

## Board

| Item | Details |
|------|---------|
| Tool | KiCad 10 (upgraded from KiCad 8) |
| Controller | Adafruit Feather (A1) on sockets |
| Motor driver | LB1948MC-AH (U3), motor headers J10 (M0) / J11 (M1) |
| Power | Input J4/J8 (5.08 mm screw terminals), TPS560430X3FDBV buck (VR1, L1 12 uH), TLV1117-50 (U5) |
| Sensors | PA1010D GPS (U4, GPS breakout footprint J14), BME280 module (U2), MPU-9250 header (J7), ultrasonic (J2, J5), distance sense (J6), CAN module header (J1) |
| I2C | 3.3 V headers J12 and J13 (PicoBlade) |

## Part numbers

Stored as hidden schematic fields (`LCSC`, `digikey#`, `manf#`, `manf`) and exported in the BOM.

| Reference | Part | LCSC |
|-----------|------|------|
| C3-C5 | Yageo CC1206KRX7R9BB104, 100 nF 1206 | C82601 |
| C6 | 1206B475K500NT, 4.7 uF 50 V 1206 | C29823 |
| C7 | Tai-Tech TCC0805X5R226M100FT, 22 uF 10 V 0805 | C380338 |
| Cboot1 | Yageo CC0805KRX7R9BB104, 100 nF 0805 | C49678 |
| R1, R2, R5, R6, R8 | UNI-ROYAL 0805W8F1002T5E, 10k 0805 | C17414 |
| R3, R4, R7 | UNI-ROYAL 0805W8F2002T5E, 20k 0805 | C4328 |
| U5 | TI TLV1117-50IDCYR | C15512 |
| VR1 | TI TPS560430X3FDBVR | C2071721 |
| J3 | JST S4B-XH-SM4-TB | C161861 |
| J13 | Molex 53398-0471 | C17617036 |
| A1, U2, U3, U4 | Feather board, BME280 module, LB1948MC-AH, PA1010D (part numbers only) | - |

Not filled in: L1 (12 uH SDR0403), the pin headers/sockets, screw terminals and DigiKey numbers. A1, U2, U4 and the headers are excluded from the JLCPCB assembly files.

## 3D models

KiCad standard models for passives, headers and SOT parts, the project models for the LB1948 (`LB1948MC-AH/`) and BME280 module (`usini_kicad_sensors-main`), and placeholder models in `models/` for the Feather board and the PA1010D (outline from the footprint, not manufacturer data). The GPS breakout footprint (J14) and the SDR0403 inductor have no model.

## Open points

- DRC (after the KiCad 10 upgrade): 2 unconnected items, 3 courtyard overlaps, 4 footprint type mismatches, 2 starved thermals. Check before ordering.
- The old KiCost example config and the legacy lib files are replaced by the KiBot setup below; the library folders (`pa1010d`, `usini_kicad_sensors-main`, `nrfmicro.pretty`, ...) are unchanged.
- The CI workflow was replaced (KiBot v2_k10); the previous one used KiBot v2_dk6 and only triggered on `.sch` changes.

## CI

`.github/workflows/release.yml` runs [KiBot](https://github.com/INTI-CMNB/KiBot) on every push and tags (`v*`): gerbers/drill for JLCPCB, PCBWay, Elecrow and FusionPCB, BOM and pick-and-place, PDFs, STEP, iBoM and 3D renders. Tagged releases attach the files; CI updates the renders in `docs/` (on the default branch only).
