![](https://github.com/salvatoreraccardi/OBJEX_LINK/blob/main/dir/modules/HDC1080_1.5.png)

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