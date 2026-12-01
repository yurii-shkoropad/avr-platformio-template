# BH1750 light sensor

Reads illuminance from a BH1750 over I2C (`lib/i2c`) once a second and prints
it over UART (`lib/uart`).

Circuit: [`bh1750_demo.sim1`](bh1750_demo.sim1) — `mega328` `PC4` (SDA) /
`PC5` (SCL) with pull-ups, plus a serial terminal on `D0`/`D1`.

The BH1750 is not a built-in SimulIDE part; it is a custom component in
[`simulide_custom_components`](../../simulide_custom_components). Set that
folder as the *User Data Folder* in SimulIDE and restart it.

```c
#include <avr/io.h>
#include <util/delay.h>
#include <stdint.h>

#include "i2c.h"
#include "uart.h"

#define BH1750_ADDRESS 0x23

void bh1750Init(void);
uint16_t bh1750Read(void);

int main(void) {
    uart_init(9600);
    i2cInit();
    bh1750Init();

    uart_println("BH1750 Light Sensor");

    while (1) {
        uint16_t lux = bh1750Read();

        uart_print("Light: ");
        uart_print_uint(lux);
        uart_println(" lux");

        _delay_ms(1000);
    }

    return 0;
}


void bh1750Init(void) {
    i2cStart();
    i2cWrite(BH1750_ADDRESS << 1);
    i2cWrite(0x10);

    i2cStop();
    _delay_ms(180);
}

uint16_t bh1750Read(void) {
    i2cStart();

    i2cWrite((BH1750_ADDRESS << 1) | 1);

    uint8_t high = i2cRead(1);
    uint8_t low = i2cRead(0);

    i2cStop();

    uint16_t raw = ((uint16_t)high << 8) | low;
    uint16_t lux = (uint32_t)raw * 10 / 12;

    return lux;
}
```


