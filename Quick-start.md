### What you need
1. OBJEX Link v1.5
2. USB-C Cable
3. CP210X Driver - [Download](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)
4. Arduino IDE Or any other IDE like VisualStudio(PlatformIO) 
5. ESP32 Core - [espressif repo](https://github.com/espressif/arduino-esp32) `https://dl.espressif.com/dl/package_esp32_index.json`

### Step 0
**_Make sure all SlimStack connectors are clean!_** It is important that all SlimStack connectors in the bottom layer are clean to prevent board malfunctions/short circuits.

> **It is recommended that you use an ESD brush to clean the connectors.**

![](https://github.com/salvatoreraccardi/OBJEX_LINK/blob/main/dir/QuickStart/2.png)

### Step 1
**Before** connecting OBJEX Link to **your PC**, it is recommended to power the board with a smartphone power supply.

![](https://github.com/salvatoreraccardi/OBJEX_LINK/blob/main/dir/QuickStart/1.png)

Once the board is powered up, the status LED will light up if there are no errors or short circuits.

![](https://github.com/salvatoreraccardi/OBJEX_LINK/blob/main/dir/QuickStart/3.png)


### Step 2
After installing the drivers for the serial bridge and the ESP32 Core, **connect OBJEX Link** to your PC, **open the Arduino IDE** and **click on tools** to enter the parameters shown in the screenshot below.

![](https://github.com/salvatoreraccardi/OBJEX_LINK/blob/main/dir/QuickStart/4.png)

So, select the board "ESP32 Dev Module" (OBJEX Link is compatible with all boards in the ESP32 Core). And select the port(in this example **COM22**) to connect to OBJEX Link.

![](https://github.com/salvatoreraccardi/OBJEX_LINK/blob/main/dir/QuickStart/11.png)

### Step 3
**Now try to upload sketch/firmware, like this below!**

```C
void setup(){
  Serial.begin(115200);
}
 
void loop(){
  Serial.println("Hi, OBJEX Link!");
  delay(1000);
}
```
After uploading the test firmware, open the console and if everything is working properly you should see the following message "Hi, OBJEX Link!

If you have any **problems** check out the [**troubleshooting**](https://github.com/salvatoreraccardi/OBJEX_LINK/wiki/Troubleshooting) guide.

***

### Module Mounting/Dismounting
Mounting/Dismounting a module is very simple. As written in the introduction there are two types of modules **M0** and **M1** that are differentiated by their size and the number of SlimStack connectors.

| Type | Size    | Connector |
|------|-----------------|---------|
| M0   | 10x20mm | 2         |
| M1   | 20x20mm | 4         |

Both types of modules mount/dismount the same way, here is an **example with an M1 module**.
![](https://i.giphy.com/media/YCuU0DoGvXD5MEiida/giphy.webp)

<div style="width:100%;height:0;padding-bottom:55%;position:relative;"><iframe src="https://giphy.com/embed/YCuU0DoGvXD5MEiida" width="100%" height="100%" style="position:absolute" frameBorder="0" class="giphy-embed" allowFullScreen></iframe></div><p><a href="https://giphy.com/gifs/YCuU0DoGvXD5MEiida">via GIPHY</a></p>

![](https://github.com/salvatoreraccardi/OBJEX_LINK/blob/main/dir/QuickStart/5.png)
![](https://github.com/salvatoreraccardi/OBJEX_LINK/blob/main/dir/QuickStart/6.png)
![](https://github.com/salvatoreraccardi/OBJEX_LINK/blob/main/dir/QuickStart/7.png)
![](https://github.com/salvatoreraccardi/OBJEX_LINK/blob/main/dir/QuickStart/8.png)
![](https://github.com/salvatoreraccardi/OBJEX_LINK/blob/main/dir/QuickStart/9.png)
![](https://github.com/salvatoreraccardi/OBJEX_LINK/blob/main/dir/QuickStart/10.png)



