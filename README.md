# Inverter Gateway

An ESP32 edge gateway that reads a Felicity Solar inverter over RS-485 (Modbus RTU) and streams its live data to the 7th Breed backend, so customers can watch their solar system from the 7th Breed app.

I built it at 7th Breed to prove the backend's local-gateway path end to end: inverter → ESP32 → HTTPS → `POST /api/auth/monitor/gateway/felicity/telemetry` → the customer's live monitoring screen. Felicity inverters don't have a cloud API the backend can poll the way Victron or Deye do, so the data has to come from a device sitting next to the inverter.

Written in MicroPython, with a custom KiCad board ([schematic](docs/schematic.pdf), [design calculations](docs/design-calculations.pdf)).

![Architecture](docs/architecture.svg)

## What it does

- **Modbus RTU master** on UART2 through a MAX485 transceiver, with CRC checks, exception handling, retries, and nearby registers merged into as few requests as possible.
- **Telemetry**: battery voltage, current, power, state of charge and state; PV power; grid and load power; fault and warning codes. Scaling and signed values are handled by a single register table in `src/registers.py`.
- **Backend contract**: each reading is posted with the gateway token in the `x-7th-breed-gateway-token` header and the inverter serial as `deviceId`. The backend only accepts it if the token's hash matches a registered system and the serial matches that system.
- **Offline buffering**: if Wi-Fi or the backend is down, readings are kept on flash (up to 500, oldest dropped first). The backlog is sent in order before the current reading, so the newest value is always the one the app shows.
- **Watchdog and reconnect**: a 30 s hardware watchdog, Wi-Fi reconnects on every cycle, and a full restart if the network stays down for 10 minutes.
- **Setup portal**: on first boot, or when the BOOT button is held at power-up, the gateway opens a Wi-Fi network (`7B-Gateway-XXXX`) with a form for the Wi-Fi details, gateway token, inverter serial and send interval.
- **Status**: the on-board LED blinks a different pattern for each state, and an optional SSD1306 OLED shows SOC, battery voltage, PV power, load and the size of the offline queue.
- **Bad config is not retried forever**: a 401, 409 or 422 from the backend means the token or serial is wrong, so the gateway flags it on the LED instead of filling the buffer.

## Hardware

| Part | Notes |
|---|---|
| ESP32 dev board | Any ESP32-WROOM DevKit |
| MAX485 module | 5 V modules work with the ESP32's 3.3 V UART at 9600 baud; a 3.3 V part (MAX3485) is the cleaner choice |
| SSD1306 128×64 OLED | Optional, I2C |
| 12/24/48 V → 5 V buck converter | To power the gateway from the battery bank, or use USB |

### Wiring

![Wiring](docs/wiring.svg)

| ESP32 | MAX485 | Inverter RS-485 port |
|---|---|---|
| GPIO17 (TX2) | DI | |
| GPIO16 (RX2) | RO | |
| GPIO4 | DE and RE (tied together) | |
| 3V3 / 5V | VCC | |
| GND | GND | GND (if the port has one) |
| | A | A / D+ |
| | B | B / D− |

OLED: SDA → GPIO21, SCL → GPIO22. Status LED: GPIO2 (on-board). Setup button: GPIO0 (BOOT).

Keep the A/B pair twisted, and fit a 120 Ω termination across A and B at the far end on long runs.

## Custom PCB

The gateway also has its own board, designed in KiCad 10, so it can be bolted inside an inverter enclosure instead of living on a DevKit and modules.

![Board](docs/board-3d.png)

| Block | Parts |
|---|---|
| MCU | ESP32-S3-WROOM-1, reset and boot buttons, status LED on GPIO2 |
| Power in | 12–60 V DC through a 60 V PTC fuse, so it runs from 12, 24 and 48 V battery banks |
| 5 V supply | LM5164 synchronous buck, 300 kHz, 1 A, undervoltage lockout at 9.9 V |
| 3.3 V supply | AP2112K-3.3 LDO |
| USB-C | Programming and bench power, USBLC6-2SC6 ESD protection, Schottky OR-ing with the buck so neither supply back-feeds the other |
| RS-485 | MAX3485, SM712 surge protection, 390 Ω fail-safe bias, 120 Ω termination on a jumper |
| CAN | ISOW1044 isolated CAN FD transceiver with its own isolated supply and ±58 V bus fault protection, split termination on a jumper |

The board is 100 × 80 mm, two layers, with 4 M3 mounting holes. The CAN side sits on its own isolated ground with a 4.5 mm copper-free gap, and there is no copper under the antenna. ERC and DRC both pass with no errors, and the PCB matches the schematic.

| Top | Bottom |
|---|---|
| ![Top side](docs/board-top.png) | ![Bottom side](docs/board-bottom.png) |

![Schematic](docs/schematic.png)

| ESP32-S3 | Function |
|---|---|
| GPIO17 | RS-485 DI (UART TX) |
| GPIO18 | RS-485 RO (UART RX) |
| GPIO8 | RS-485 DE and RE |
| GPIO4 / GPIO5 | CAN TX / RX |
| GPIO6 | CAN isolated supply enable |
| GPIO2 | Status LED |
| GPIO0 | BOOT / setup button |
| GPIO19 / GPIO20 | USB D− / D+ (native USB) |

To run the firmware on this board, set `BOARD = "pcb"` in `src/pins.py`. The default, `"devkit"`, keeps the DevKit wiring above.

### Design calculations

Every component value comes from the datasheets and is worked through step by step in **[docs/design-calculations.pdf](docs/design-calculations.pdf)**. The main results:

| Item | Calculation | Value |
|---|---|---|
| Power budget | ESP32-S3 Wi-Fi peaks, RS-485, CAN, LED | 427 mA on 3.3 V, 638 mA from the buck (1 A rated) |
| Buck feedback | V<sub>OUT</sub> = 1.2 × (1 + 316k / 100k) | 4.99 V |
| Switching frequency | R<sub>ON</sub> = 5 × 2500 / 300 kHz → 41.2 kΩ | 303 kHz |
| Inductor | L = V<sub>OUT</sub> / (f × ΔI) × (1 − V<sub>OUT</sub>/V<sub>IN</sub>) at 40% ripple | 33 µH, 1.23 A peak |
| Output capacitors | C ≥ ΔI / (8 × f × 25 mV) = 7.6 µF | 2 × 22 µF |
| Input capacitors | 2 × 2.2 µF 100 V X7R, 0.18 V ripple at 12 V | plus 47 µF bulk |
| Ripple injection | C<sub>A</sub> ≥ 434 pF, R<sub>A</sub> ≤ 198 kΩ, C<sub>B</sub> ≥ 79 pF | 3.3 nF, 196 kΩ, 82 pF |
| Undervoltage lockout | V<sub>ON</sub> = 1.5 × (1 + 1M / 178k) | on at 9.9 V, off at 9.3 V |
| Buck heat | 0.64² × 0.42 Ω at board peak | 0.17 W, about 7 °C rise |
| LDO headroom | 4.38 V worst case − 3.3 V | 0.68 V spare (0.4 V needed) |
| USB OR-ing diodes | 0.43 A × 0.37 V | 0.16 W each |
| ESP32 reset delay | t = 10 kΩ × 1 µF × ln 4 | 13.9 ms |
| RS-485 fail-safe bias | V<sub>AB</sub> = 3.3 × 60 / (60 + 2 R<sub>B</sub>) ≥ 0.2 V | 390 Ω, 0.236 V idle |
| CAN split termination | 2 × 60.4 Ω, f<sub>c</sub> = 1 / (2π × 30 Ω × 4.7 nF) | 1.13 MHz common-mode filter |

The schematic is in [docs/schematic.pdf](docs/schematic.pdf).

Fabrication files are in `hardware/fabrication/`: `gerbers.zip` (Gerbers and Excellon drill files), `bom.csv` and `positions.csv` for assembly.

## Install

1. Flash MicroPython onto the ESP32.
2. Copy the firmware over (add `ssd1306.py` from micropython-lib if you are using the OLED):

   ```
   mpremote cp src/*.py :
   mpremote reset
   ```

3. Join the `7B-Gateway-XXXX` Wi-Fi (password `7thbreed-setup`), open `http://192.168.4.1` and fill in the form. The gateway token comes from the 7th Breed backend (`POST /api/auth/monitor/systems/:id/gateway-token`) and is shown only once.

### Register map

The addresses in `src/registers.py` must match the Modbus protocol document for your inverter model and firmware. Felicity's register layout is not the same across its range, so check them before you deploy.

## Status LED

| Pattern | Meaning |
|---|---|
| Fast, even blink | Setup portal is open |
| Long on, long off | No Wi-Fi or backend unreachable; readings are being buffered |
| Two short blinks | No reply from the inverter (check A/B wiring, baud rate, slave ID) |
| Three short blinks | Backend rejected the reading (wrong token or serial) |
| Short flash every 3 s | Running normally |

## Tests

The protocol, decoding, buffering, form parsing and uplink logic are kept free of hardware imports, so they run on a PC:

```
python -m unittest discover -s tests -v
```

## Layout

```
src/
  main.py       main loop: read, send, buffer, watchdog
  modbus.py     RTU framing, CRC-16, response parsing
  rtu.py        RS-485 half-duplex master on a UART
  registers.py  register map and request planning
  telemetry.py  raw registers → named values → backend payload
  uplink.py     HTTPS post with the gateway token
  buffer.py     flash-backed offline queue
  portal.py     Wi-Fi setup portal
  forms.py      form decoding for the portal
  config.py     settings stored on flash
  status.py     LED patterns and OLED
  pins.py       pin map for the DevKit and the custom PCB
hardware/
  inverter-gateway.kicad_pro / .kicad_sch / .kicad_pcb
  fabrication/  Gerbers, drill, BOM, pick-and-place
docs/
  schematic.pdf/.png, design-calculations.pdf, board renders
tests/
  test_gateway.py
```

## License

MIT
