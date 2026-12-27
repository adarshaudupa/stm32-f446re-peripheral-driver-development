# STM32F446RE Peripheral Driver Development

Bare-metal, register-level CMSIS peripheral drivers for the **STM32F446RE Nucleo** board. Every driver is written directly against the [RM0390 Reference Manual](https://www.st.com/resource/en/reference_manual/rm0390-stm32f446xx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf) without calling STM32 HAL APIs.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## Branch Status

| Branch | Drivers in `Core/Src/` | Notes |
| --- | --- | --- |
| `main` | `clock.c`, `gpio.c`, `tim2.c`, `uart2.c` | Stable baseline: GPIO (`BSRR`), UART2 (IRQ RX ring buffer, polling TX), TIM2 periodic interrupts |
| `i2c1-bme280-working` | Adds `adc1.c`, `i2c1.c`, `bme280.c`, `hc-sr04.c` | Working bring-up branch for ADC1, I2C1, BME280, and HC-SR04 (not yet merged to `main`) |

## Hardware

| Item | Pin / Detail |
| --- | --- |
| Board | STM32 Nucleo-F446RE (`STM32F446RET6`, Cortex-M4, 512 KB Flash, 128 KB SRAM) |
| Onboard LED (`LD2`) | `PA5` |
| User Button (`B1`) | `PC13` (active-low) |
| UART2 (ST-LINK VCP) | `PA2` (TX), `PA3` (RX) |
| ADC1 (`i2c1-bme280-working`) | `PA0` (`ADC1_IN0`) |
| I2C1 (`i2c1-bme280-working`) | `PB8` (SCL), `PB9` (SDA) |

## Repository Structure (`main`)

```text
Core/
├── Inc/        # clock.h, gpio.h, main.h, tim2.h
├── Src/        # clock.c, gpio.c, main.c, tim2.c, uart2.c
└── Startup/    # startup_stm32f446retx.s
Drivers/        # ST CMSIS / STM32CubeIDE project boilerplate
STM32F446RETX_FLASH.ld
```

## Build and Flash

### Prerequisites

- **STM32CubeIDE** (`.project`, `.cproject`, and linker scripts included)
- **STM32 Nucleo-F446RE** with onboard ST-LINK/V2-1
- Serial terminal (`minicom`, `screen`, or PuTTY) for `USART2` output

### Steps (STM32CubeIDE)

1. Clone this repository (optionally switch to `i2c1-bme280-working` for the I2C1/ADC1/BME280/HC-SR04 drivers):
   ```bash
   git clone https://github.com/adarshaudupa/stm32-f446re-peripheral-driver-development.git
   ```
2. Open **STM32CubeIDE** → **File** → **Import...** → **General** → **Existing Projects into Workspace**.
3. Select the cloned directory and click **Finish**.
4. Build: **Project** → **Build All** (`Ctrl+B`).
5. Flash & run: **Run** → **Run** (`Ctrl+F11`) or **Debug** (`F11`).


## Hardware Verification

<p align="center">
  <img src="docs/day5-6/GPIO%20mode%20open%20drain%20output%20PA9%20bit%20toggling.jpeg" width="75%" alt="PA9 open-drain GPIO toggling capture" />
  <br/>
  <sub>PA9 open-drain output bit toggling verification (from <code>docs/day5-6/</code>)</sub>
</p>

## References

- [STM32F446xx Reference Manual (RM0390)](https://www.st.com/resource/en/reference_manual/rm0390-stm32f446xx-advanced-armbased-32bit-mcus-stmicroelectronics.pdf)
- [STM32F446RE Datasheet](https://www.st.com/resource/en/datasheet/stm32f446re.pdf)
- [STM32 Nucleo-64 User Manual (UM1724)](https://www.st.com/resource/en/user_manual/um1724-stm32-nucleo64-boards-mb1136-stmicroelectronics.pdf)

## License

MIT License — see [LICENSE](LICENSE).
