# UART

Demos for the `lib/uart` driver (`uart_init`, `uart_read`, `uart_print`,
`uart_println`, `uart_print_uint`, `uart_print_int`, `uart_print_bin`).

Circuit: [`uart_demo.sim1`](uart_demo.sim1) — open in [SimulIDE](https://simulide.com/).

![ATmega328 UART interface scheme](uart-scheme.png)

The `mega328` pins `D0` (RX) and `D1` (TX) are cross-wired to a serial terminal
component's `Tx`/`Rx` pins (`uart_demo.sim1` also has an LED + resistor on
`PB5`). Load the built firmware (`.hex`, from `pio run`) onto the `mega328`
part, open the serial terminal, and start the simulation.

## uart print

Prints a startup message and a value in binary. The terminal should show
`Program started` followed by the binary output.

```c
#include <avr/io.h>
#include <uart.h>

int main(void)
{
    uart_init(9600);
    uart_println("Program started");

    uart_print_bin(1 << 0);
}
```

## uart read + blink

Type a digit `1`–`9` into the serial terminal and the LED on `PB5` blinks that
many times.

```c
#include <avr/io.h>
#include <util/delay.h>
#include <uart.h>

#define LED PB5

void blinkNTimes(uint8_t n);

int main() {
    DDRB |= (1 << LED);

    uart_init(9600);

    uart_println("Enter from 1 to 9:");

    while (1) {
        char receivedChar = uart_read();

        if (receivedChar >= '1' && receivedChar <= '9') {
            uint8_t count = receivedChar - '0';

            uart_print("Blinking ");
            uart_print_uint(count);
            uart_println(" times");

            blinkNTimes(count);
        } else {
            uart_println("Not valid command");
        }
    }
}

void blinkNTimes(uint8_t n) {
    for (uint8_t i = 0; i < n; i++) {
        PORTB |= (1 << LED);
        _delay_ms(250);

        PORTB &= ~(1 << LED);
        _delay_ms(250);
    }
}
```
