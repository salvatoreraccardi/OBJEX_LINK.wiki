### Top Layer
![](https://github.com/salvatoreraccardi/OBJEX_LINK/blob/main/dir/pinout_1.png)

**Board pinout(Slimstack connectors)**

| GPIO   | Input | Output | Notes                   |
|--------|-------|--------|-------------------------|
| GPIO4| YES   | YES    |                          |
| GPIO5| YES   | YES    |outputs PWM signal at boot|
| GPIO12 | YES   | YES    |boot fail if pulled high|
| GPIO13 | YES   | YES    |                        |
| GPIO14 | YES   | YES    |outputs PWM signal at boot|
| GPIO15 | YES   | YES    |outputs PWM signal at boot|
| GPIO16 | X   | X   | RESERVED: Always high   |
| GPIO18| YES   | YES    |                         |
| GPIO19| YES   | YES    |                         |
| GPIO21| YES   | YES    | SDA                     |
| GPIO22| YES   | YES    | SCL                     |
| GPIO23 | X   | X   | RESERVED: RGB IN        |
| GPIO25 | YES   | YES    |                         |
| GPIO26 | YES   | YES    |                         |
| GPIO27 | YES   | YES    |                         |
| GPIO32 | YES   | YES    |                         |
| GPIO33 | YES   | YES    |                         |
| GPIO34 | X   | X    | RESERVED: Battery level |
| GPIO35 | X   | X     | RESERVED: USB Status    |
| RTS | X   | X     | ESP32 RESET    |
| PSRAM_CS | X   | X     | SD_DATA_3    |
| SCLK | X   | X     | SPI   |
| SIO3 | X   | X     | SPI   |
| SIO2 | X   | X     | SPI   |
| SIO1 | X   | X     | SPI   |
| SIO0 | X   | X     | SPI   |
| GPIO9| YES   | YES    |SPI|





















***

### Battery connector
![](https://github.com/salvatoreraccardi/OBJEX_LINK/blob/main/dir/pinout_2.png)

### Bottom Layer
![](https://github.com/salvatoreraccardi/OBJEX_LINK/blob/main/dir/pinout_3.png)

[Circuit diagram - pinout OBJEX Link rev1.5](https://github.com/salvatoreraccardi/OBJEX_LINK/blob/main/docs/OBJEX_LINK-v1.5/IO_SlimStack_rev1.5.pdf)