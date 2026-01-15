# ESP32-S3-POE-ETH ESPHome Configuration

This ESPHome configuration is for the ESP32-S3-POE-ETH device with the following features:

## Features

- **Ethernet connectivity** using LAN8720 PHY
- **Bluetooth Proxy** for Home Assistant
- **6 Dallas temperature sensors** on OneWire bus (GPIO4)
- **Calibration offsets** imported from Home Assistant (stored in global variables)
- **Temperature filtering** with 6-sample moving average and rounding to 1 decimal place
- **UDP packet transport** with encryption to send temperature data to another ESP32 (192.168.1.100:8888)
- **Restart button** accessible from Home Assistant
- **OTA updates** with password protection
- **10-second update interval** for both temperature sensors and UDP transmission

## Setup Instructions

### 1. Update secrets.yaml

Edit `secrets.yaml` and add your credentials:
- Generate an API encryption key when you first compile
- Generate a UDP encryption key for secure packet transport
- Set a secure OTA password

### 2. Find Dallas Sensor Addresses

Before deploying, you need to get the actual addresses of your Dallas sensors:

1. Temporarily comment out all the `sensor:` section (keep the `one_wire:` section)
2. Flash the device
3. Watch the logs - ESPHome will display detected Dallas sensor addresses
4. Update the `address:` fields in the configuration with the actual addresses

Example log output:
```
[13:45:23][I][one_wire.sensor:075]: Found sensors:
[13:45:23][I][one_wire.sensor:082]:   0x1234567890ABCDEF
[13:45:23][I][one_wire.sensor:082]:   0xFEDCBA0987654321
```

### 3. Compile and Flash

```bash
esphome run esp32-s3-poe-eth.yaml
```

### 4. Configure Calibration in Home Assistant

After the device is connected to Home Assistant:

1. Go to Settings → Devices & Services
2. Find your ESP32-S3-POE-ETH device
3. You'll see 6 "Temp Sensor X Calibration" number entities
4. Set the offset values (in °C) for each sensor
5. These values are stored in the ESP32 and persist across reboots

### 4a. Restart Button

The device includes a "Restart" button entity in Home Assistant:
- Press the button to remotely restart the ESP32
- Useful for applying changes or troubleshooting without physical access
- Calibration offsets are preserved across restarts

### 5. UDP Packet Transport

Temperature data is sent to 192.168.1.100:8888 using ESPHome's `packet_transport` component:

- Automatically packages all 6 sensor values
- Encrypted using the UDP encryption key from secrets.yaml
- Rolling code enabled for additional security
- Sent every 10 seconds (configurable via `update_interval`)
- No manual JSON formatting needed - ESPHome handles everything

The receiving ESP32 needs a matching `packet_transport` configuration with the same encryption key to receive the data.

## Configuration Details

### Ethernet Pins (ESP32-S3-POE-ETH)
- MDC: GPIO23
- MDIO: GPIO18
- CLK: GPIO0
- PHY Address: 0
- Power: GPIO12

### OneWire Bus
- Uses `one_wire:` component with GPIO platform
- GPIO4 with 4.7kΩ pull-up resistor
- Hub ID: `dallas_hub` (referenced by all dallas_temp sensors)

### Calibration System

Each sensor has:
- A calibration offset value (±10°C range, 0.1°C steps)
- Stored in a global variable that persists across reboots
- Applied via lambda filter: `return x + id(cal_offset_X);`

**Fallback behavior:**
- Calibration values are stored in globals with `restore_value: yes`
- On boot, globals restore their last saved values (or 0.0 if never set)
- Sensors always use the global values, even if Home Assistant is unavailable
- When Home Assistant connects, number entities read and display current global values
- Changes from Home Assistant update the globals and persist across reboots

### Temperature Filtering

All sensors use a filter chain to ensure stable readings:
1. **Calibration offset** - applies the user-configured offset
2. **Sliding window moving average** - smooths readings over last 6 samples (60 seconds at 10s intervals)
3. **Rounding** - rounds to 1 decimal place for cleaner values

This eliminates sensor noise while maintaining responsive readings.

### UDP Packet Transport

- Uses ESPHome's `packet_transport` component with UDP platform
- Automatically sends all 6 sensor values every 10 seconds
- Target: 192.168.1.100:8888
- Encrypted with AES and rolling code protection
- Sensors listed: temp_sensor_1 through temp_sensor_6
- All sensor values automatically included in each transmission

## Troubleshooting

### Ethernet not connecting
- Verify GPIO pin assignments match your board
- Check PHY address (usually 0 or 1)
- Ensure power_pin is correct for your board

### Dallas/OneWire sensors not found
- Check 4.7kΩ pull-up resistor on GPIO4
- Verify sensor wiring (VCC, GND, Data)
- Ensure `one_wire:` component is properly configured with correct pin
- Check logs for detected addresses from the one_wire component

### UDP packet transport not working
- Verify target IP and port are correct in `udp:` section
- Ensure both devices have the same encryption key
- Check firewall settings on receiving ESP32
- Verify receiving device has matching `packet_transport` configuration
- Monitor logs for UDP/packet transport errors

### Calibration not persisting
- Ensure `restore_value: yes` is set in globals
- Check that Home Assistant can write to the number entities

## Customization

### Change UDP target
Edit the `udp:` section:
```yaml
udp:
  host: 192.168.1.100  # Change IP here
  port: 8888           # Change port here
```

### Change update interval
You can independently configure:

**Temperature sensor polling** - modify each sensor's `update_interval`:
```yaml
sensor:
  - platform: dallas_temp
    one_wire_id: dallas_hub
    address: 0x...
    update_interval: 30s  # Change from 10s
```

**UDP transmission rate** - modify the `packet_transport:` section:
```yaml
packet_transport:
  id: pt_1
  platform: udp
  update_interval: 5s  # Change from 10s
```

### Adjust calibration range
Modify the `number:` platform entries:
```yaml
min_value: -10.0  # Adjust as needed
max_value: 10.0   # Adjust as needed
step: 0.1         # Adjust precision
```

### Adjust temperature filtering
Modify the filter chain for each sensor:
```yaml
sensor:
  - platform: dallas_temp
    one_wire_id: dallas_hub
    address: 0x...
    filters:
      - lambda: return x + id(cal_offset_1);
      - sliding_window_moving_average:
          window_size: 6    # Number of samples to average (6 = 60s at 10s intervals)
          send_every: 1     # Send every update (1) or only every N updates
      - round: 1            # Decimal places (1 = X.X format)
```

Increase `window_size` for more smoothing, decrease for faster response to changes.
