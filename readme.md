# avr-platformio-template

Simple PlatformIO project for an ATmega328 (Arduino Uno) with small drivers
(UART, SPI, I2C, millis) and demos for each of them.

## Project structure

- `src/main.c` — entry point
- `lib/uart` — minimal UART driver (`uart_init`, `uart_write`/`uart_read`,
  `uart_print`/`uart_println`, `uart_print_uint`/`uart_print_int`/`uart_print_bin`)
- `lib/millis` — Timer0-based millisecond counter (`millis_init`, `millis`)
- `lib/spi` — hardware SPI driver
- `lib/i2c` — I2C driver
- `examples/` — demos: code example + [SimulIDE](https://simulide.com/) circuit
- `simulide_custom_components/` — custom SimulIDE components (BH1750); set it as SimulIDE's *User Data Folder* (`bh1750.xml` registers the component, files live in `data/`)
- `platformio.ini` — PlatformIO config (`atmelavr`, `uno` board)

## Building

```bash
pio run
```

## Examples

Each example folder has a `README.md` with the code and a `.sim1` circuit.

| Example | Description | Circuit |
| --- | --- | --- |
| [uart](examples/uart/README.md) | UART print, read a digit and blink an LED | `uart_demo.sim1` |
| [millis](examples/millis/README.md) | Non-blocking 1 s tick over UART | reuses the UART circuit |
| [spi](examples/spi/README.md) | Buttons + seven-segment display via shift registers | `spi_demo.sim1`, `registers_no_mcu_demo.sim1` |
| [max72](examples/max72/README.md) | 8x8 MAX7219 LED matrix | `max72_demo.sim1` |
| [i2c](examples/i2c/README.md) | HD44780 LCD1602 via PCF8574 | `i2c.sim1` |
| [bh1750](examples/bh1750/README.md) | BH1750 light sensor printed over UART | `bh1750_demo.sim1` |

## SimulIDE

Circuits can be simulated without any hardware using
[SimulIDE](https://simulide.com/). Build the firmware with `pio run`, load the
resulting `.hex` (`.pio/build/uno/firmware.hex`) onto the `mega328` part of
the circuit, and start the simulation. All circuits load
`.pio/build/uno/firmware.hex`, so copy the example's code into `src/main.c`
before running `pio run`. See
[examples/uart](examples/uart/README.md) for a walkthrough of the serial
terminal setup.
