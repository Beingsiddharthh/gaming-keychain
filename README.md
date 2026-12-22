# Gaming Keychain

A compact, handheld gaming keychain built around the **Seeed Studio XIAO ESP32-S3 Plus**.

> Project status: Early development. Hardware selection and firmware are being validated.

## Project goals

- Build a small portable gaming device.
- Display a simple user interface on a 1.4-inch TFT display.
- Read motion input from an MPU-series motion sensor.
- Run from a rechargeable 1000mAh battery.
- Keep the firmware modular and easy to test and extend.

## Planned hardware

| Component | Current plan | Status |
|---|---|---|
| Microcontroller | Seeed Studio XIAO ESP32-S3 Plus | Selected |
| Display | 1.4-inch TFT display | Selected; exact controller/interface to document |
| Motion sensor | MPU-series IMU | To confirm exact model |
| Battery | 1000mAh rechargeable battery | Planned |

## Repository layout

```text
gaming-keychain/
├── README.md
├── firmware/       # Device firmware and build configuration
├── hardware/       # BOM, wiring and pin mapping
├── docs/           # Architecture and development notes
└── test/           # Sensor, display and input tests
```

## Development roadmap

- [ ] Confirm the exact 1.4-inch TFT display controller, interface and wiring.
- [ ] Confirm the exact MPU sensor model and I2C address.
- [ ] Document the XIAO ESP32-S3 Plus pin mapping.
- [ ] Initialize the firmware project and build configuration.
- [ ] Test display output and button input independently.
- [ ] Validate accelerometer and gyroscope readings.
- [ ] Integrate the UI, motion controls and game logic.
- [ ] Measure battery life and optimize power consumption.

## Getting started

The firmware setup instructions will be added after the display, sensor model and development framework are finalized. Do not assume pin numbers or sensor drivers until they are verified against the actual hardware.

## Hardware and safety notes

- Verify battery polarity and charging/protection requirements before connecting a cell.
- Do not connect a battery directly to GPIO pins.
- Check the board's operating-voltage limits for every peripheral.
- Keep Wi-Fi credentials, API keys and other secrets out of this public repository.

## Contributing

Issues and pull requests are welcome. Please include the board revision, component model and test steps when reporting hardware or firmware problems.

## License

No license has been selected yet. Until one is added, standard copyright restrictions apply.
