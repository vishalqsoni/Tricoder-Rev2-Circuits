# Tricorder Rev2: block diagram and connections

![Block diagram](block-diagram.png)

## The three boards

| Board | KiCad project | What is on it |
|---|---|---|
| Main board | [`Tricoder main`](../Tricoder%20main) | MCP23008, power switch, and the connectors for the display, sound module, speaker, touch pads, battery and USB-C |
| Sensor panel | [`tricoder_sensor`](../tricoder_sensor) | XIAO ESP32S3, BME280, INA219 and 20 WS2812B LEDs |
| LED board | [`Tricoder`](../Tricoder) | WS2812B LEDs |

The Gerber files for ordering are in the zip file in each folder.

## FFC cable between the main board and the sensor panel

20 pins, 1 mm pitch. The names are taken from the two board files.

| Pin | Signal | Use |
|---|---|---|
| 1 | +5V | Supply |
| 2 | not connected on the main board | LED data input (`DIN`) on the sensor panel |
| 3 | SCL | I2C |
| 4 | SDA | I2C |
| 5 | JQ6500_TX | Sound |
| 6 | JQ6500_RX | Sound |
| 7 | RESET_TFT | Display |
| 8 | DC_TFT | Display |
| 9 | CS_TFT | Display |
| 10 | SCK_TFT | Display |
| 11 | MOSI_TFT | Display |
| 12 | GPIO1 | XIAO pin D0, ends at the main board's cable connector |
| 13 | 3V3 | From the XIAO |
| 14, 15, 16 | not connected | |
| 17 | WS2812B | Data output of the sensor panel LEDs, goes to J1 on the main board |
| 18 | INA219+ | From the power switch to the INA219 |
| 19 | +5V | From the INA219, supply after the current measurement |
| 20 | GND | Ground |

## Connectors on the main board

| Connector | For |
|---|---|
| J1 | LED board: GND, data, +5V |
| J2 | ST7735 display |
| J4, J15 | TTP223 touch pads |
| J5 | JQ6500 sound module |
| J6 | Speaker |
| J7 | USB-C |
| J8, J9, J10 | Battery charging and charging indicator |
| J11 | FFC cable |
| J12 | Battery supply |
| J13 | Lid switch: Hall sensor in Rev 2, reed switch in Rev 3 |

## I2C addresses

| Part | Address |
|---|---|
| MCP23008 | `0x20` |
| INA219 | `0x40` |
| BME280 | `0x76` or `0x77` |

## Note on the LED data

J1 carries the data output of the sensor panel LEDs, so an LED board connected there continues the first strip. The firmware controls the LED board as a second strip on its own pin, D0 (GPIO1). The block diagram shows the connection that the firmware uses.
