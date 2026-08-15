# Birdhouse project notes

This repository is being used for a custom Meshtastic-based smart bird box built around a Seeed XIAO ESP32-S3 and Wio-SX1262.

These notes are project-specific context for AI coding agents. They supplement, but do not replace, the repository-wide instructions in `AGENTS.md` and `.github/copilot-instructions.md`.

## Project goals

The birdhouse project aims to:

1. Run Meshtastic on a Seeed XIAO ESP32-S3 + Wio-SX1262.
2. Read a DFRobot SEN0206 / MLX90614 IR temperature sensor over I2C.
3. Send MLX90614 readings as Meshtastic telemetry.
4. Add PIR-based occupancy / motion detection.
5. Keep the final build suitable for battery + solar operation.
6. Make telemetry consumable by desktop/mobile tooling even where existing clients do not yet render health telemetry directly.

## Hardware

Current hardware:

- Seeed Studio XIAO ESP32-S3
- Seeed Wio-SX1262 LoRa module
- DFRobot Gravity SEN0206 / MLX90614 infrared temperature sensor
- Mini PIR motion sensor
- Battery + solar power planned for deployment

The project intentionally uses the XIAO ESP32-S3 as the single MCU.

### MLX90614 wiring

The working I2C wiring is:

- SDA: GPIO 5 / XIAO D4
- SCL: GPIO 6 / XIAO D5
- VCC: 3V3
- GND: GND

The MLX90614 default address is `0x5A`.

A standalone I2C scanner successfully detects the sensor at `0x5A`, so physical wiring, power and I2C pin mapping have been validated.

### PIR

The PIR will share 3V3/GND with the MLX90614 and connect its 3.3 V logic output to a free XIAO GPIO.

The exact GPIO assignment is not yet final.

## Development environment

Primary environment:

- Windows
- VS Code
- PlatformIO
- PowerShell
- Meshtastic firmware repository
- PlatformIO environment: `seeed-xiao-s3`
- Meshtastic Python CLI

Useful commands:

```powershell
pio run -e seeed-xiao-s3
pio run -e seeed-xiao-s3 -t upload
pio run -e seeed-xiao-s3 -t clean
pio device monitor -b 115200 -f time -f log2file
```

For a fully clean rebuild:

```powershell
pio run -e seeed-xiao-s3 -t clean
Remove-Item .pio -Recurse -Force -ErrorAction SilentlyContinue
pio run -e seeed-xiao-s3
```

Only one process can normally own the serial port at a time, so close PlatformIO's monitor before using the Meshtastic CLI.

## Custom Meshtastic changes

Keep these changes small and isolated. Do not generalise them across unrelated boards unless the implementation is genuinely upstream-worthy.

### 1. Health telemetry enabled

The effective build must contain:

```text
-DMESHTASTIC_EXCLUDE_HEALTH_TELEMETRY=0
```

and must not contain an effective `=1`.

Check with:

```powershell
pio run -e seeed-xiao-s3 -v 2>&1 |
  Select-String -Pattern "MESHTASTIC_EXCLUDE_HEALTH_TELEMETRY"
```

The Adafruit MLX90614 library is present and has been confirmed in the verbose build.

Relevant files:

```text
src/modules/Telemetry/Sensor/MLX90614Sensor.cpp
src/modules/Telemetry/Sensor/MLX90614Sensor.h
src/modules/Telemetry/HealthTelemetry.cpp
```

### 2. I2C address-collision workaround

The MLX90614, MPR121 and CST226SE can all use address `0x5A`.

Meshtastic originally misidentified the MLX90614 as an MPR121 keyboard. The log showed:

```text
Register value from 0x5a: 0xff
MPR121KB found at address 0x5a
```

This caused the `cardKB` driver to start and generate repeated:

```text
ESP_ERR_INVALID_STATE
```

The relevant detection code is in:

```text
src/detect/ScanI2CTwoWire.cpp
```

For this birdhouse build, the `MLX90614_ADDR_DEF` case is intentionally forced to the MLX90614:

```cpp
case MLX90614_ADDR_DEF:
    // Birdhouse build: the only device at 0x5A is the MLX90614.
    type = MLX90614;
    logFoundDevice("MLX90614", static_cast<uint8_t>(addr.address));
    break;
```

Do not revert this to generic auto-detection unless a robust MLX90614/MPR121/CST226SE discriminator is implemented.

After this change, the I2C errors disappeared and the MLX90614 initialised correctly.

### 3. Health telemetry minimum interval

Meshtastic normally applies a role-aware minimum telemetry interval in `src/mesh/NodeDB.cpp`, based on:

```cpp
#define min_default_telemetry_interval_secs IF_ROUTER(ONE_DAY / 2, 30 * 60)
```

This caused `telemetry.health_update_interval = 60` to be coerced to `1800`.

The birdhouse build keeps the standard minimum for other telemetry types while allowing health telemetry down to 60 seconds:

```cpp
static constexpr uint32_t min_health_telemetry_interval_secs = 60;

if (moduleConfig.telemetry.health_update_interval > 0 &&
    moduleConfig.telemetry.health_update_interval < min_health_telemetry_interval_secs) {
    moduleConfig.telemetry.health_update_interval =
        min_health_telemetry_interval_secs;
}
```

Expected behaviour:

- `0` remains `0`
- `1..59` becomes `60`
- `60+` is preserved
- other telemetry types keep the normal Meshtastic minimum

The 60-second interval is primarily for development. Use a longer production interval unless faster reporting is justified.

### 4. MLX90614 emissivity

Emissivity is defined in:

```text
src/modules/Telemetry/Sensor/MLX90614Sensor.h
```

The current default is:

```cpp
#define MLX90614_EMISSIVITY 0.98
```

The sensor stores emissivity in EEPROM and the firmware updates it if the configured value differs.

Do not tune emissivity while basic telemetry is still being debugged. Eventually calibrate against the actual target in the bird box: feathers, eggs, nest material or box surfaces.

## Known-good telemetry path

The current firmware successfully reads and sends MLX90614 health telemetry.

Example log:

```text
[HealthTelemetry] Send: temperature=27.249994, heart_bpm=0, spO2=0
[HealthTelemetry] Send packet to mesh
...
Portnum=67
...
[NimbleBluetooth] phone downloaded packet
```

This establishes:

1. MLX90614 read succeeds.
2. Health telemetry is constructed.
3. It is sent using `TELEMETRY_APP`.
4. The packet is transmitted over LoRa.
5. A connected BLE client receives it.

`Portnum=67` is `TELEMETRY_APP`.

## MeshSense behaviour

MeshSense on the PC receives the packet over BLE but does not currently appear to render `health_metrics` as a normal graph/metric.

Example raw packet:

```json
{
  "decoded": {
    "portnum": "TELEMETRY_APP",
    "payload": "DQkDAAA6BwgAHd162kE="
  }
}
```

This payload decodes to a Meshtastic `Telemetry` protobuf containing health metrics, approximately:

```json
{
  "time": 777,
  "health_metrics": {
    "heart_bpm": 0,
    "temperature": 27.31
  }
}
```

Therefore the firmware -> BLE -> MeshSense data path is working. The limitation is currently client-side decoding/presentation.

Potential future options:

- add `health_metrics` support to MeshSense;
- consume telemetry with the Meshtastic Python API;
- build a lightweight birdhouse telemetry collector/dashboard;
- only map readings to another telemetry type if that representation is semantically correct.

## Python payload decoding

Example decoder:

```python
import base64
from google.protobuf.json_format import MessageToDict
from meshtastic.protobuf import telemetry_pb2

payload_b64 = "DQkDAAA6BwgAHd162kE="

telemetry = telemetry_pb2.Telemetry()
telemetry.ParseFromString(base64.b64decode(payload_b64))

print(telemetry)
print(MessageToDict(telemetry, preserving_proto_field_name=True))
```

## CLI configuration

Typical development settings:

```powershell
meshtastic --port COM7 `
  --set telemetry.health_measurement_enabled true `
  --set telemetry.health_update_interval 60
```

Verify with:

```powershell
meshtastic --port COM7 --get telemetry
```

The COM port varies by machine/session.

## Power considerations

The target deployment is battery + solar powered.

During USB development, logs may show:

```text
Power: battery hardware absent (USB-only)
```

This is expected.

Later power work should focus on:

- reducing unnecessary LoRa transmissions;
- using production-friendly telemetry intervals;
- reducing sensor polling;
- reducing BLE uptime where possible;
- disabling unused subsystems;
- minimising awake time;
- measuring actual current draw before and after each optimisation.

Do not aggressively optimise power until the sensor + PIR + telemetry path is stable.

## Current project state

At the time of writing:

- MLX90614 wiring: working
- I2C scanner: detects `0x5A`
- Meshtastic I2C pins: correct (`SDA=5`, `SCL=6`)
- Adafruit MLX90614 library: present and compiled
- health telemetry compile flag: enabled
- `0x5A` misclassification: understood and locally overridden
- repeated I2C `ESP_ERR_INVALID_STATE`: resolved
- MLX90614 initialisation: working
- health temperature readings: working
- LoRa telemetry transmission: working
- BLE delivery: working
- MeshSense raw packet reception: working
- MeshSense health telemetry presentation: apparently unsupported/incomplete
- PIR integration: not yet implemented
- solar/battery optimisation: not yet completed

## Suggested next tasks

1. Confirm `health_update_interval` persists correctly after reboot.
2. Add or choose a reliable PC-side view for `health_metrics`.
3. Add the PIR sensor.
4. Decide whether PIR events should trigger faster temperature sampling or telemetry.
5. Calibrate sensor placement and emissivity.
6. Disable unused subsystems for lower power.
7. Integrate battery + solar hardware and measure current draw.
8. Raise telemetry intervals from debugging values to production values.
9. Keep birdhouse-specific Meshtastic patches easy to identify and rebase.

## Agent guidance for birdhouse work

- Read the root `AGENTS.md` and `.github/copilot-instructions.md` first.
- Treat this file as project-specific context, not a replacement for repository rules.
- Prefer targeted changes over broad Meshtastic refactors.
- Preserve upstream behaviour for unrelated variants.
- Never edit `src/mesh/generated/`.
- Use existing Meshtastic logging conventions.
- Run `trunk fmt` before proposing commits.
- Clean-build after compile-flag, board, or sensor-detection changes.
- Validate firmware changes from logs and packet output rather than inference.
- Use `rg` to locate current implementation details.
- Keep birdhouse-specific comments concise; rationale belongs here and in commit messages, not in large code comments.
