![](https://github.com/salvatoreraccardi/OBJEX_LINK/blob/main/dir/modules/HDC1080_1.5.png)

The [HDC1080](https://www.ti.com/lit/ds/symlink/hdc1080.pdf?ts=1626933990758&ref_url=https%253A%252F%252Fwww.google.com%252F) is a digital humidity sensor with an integrated temperature sensor that provides excellent measurement accuracy at very low power. With this module, you can make a weather station for your home.

> NOTE: When using HDC1080 and OBJEX Flex, it is recommended not to flex the cables when the board running.

Example

```C
#include "ClosedCube_HDC1080.h"

ClosedCube_HDC1080 hdc1080;

void setup() {
  Serial.begin(115200);
  hdc1080.begin(0x40);
}

void loop() { 
  Serial.print("T=");
  Serial.print(hdc1080.readTemperature());
  Serial.print("C, RH=");
  Serial.print(hdc1080.readHumidity());
  Serial.println("%");
} 
```