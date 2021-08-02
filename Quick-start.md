### What you need
1. OBJEX Link v1.5
2. USB-C Cable
3. CP210X Driver - [Download](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers)
4. Arduino IDE or any other IDE like VisualStudio(PlatformIO) 
5. ESP32 Core - [espressif repo](https://github.com/espressif/arduino-esp32) `https://dl.espressif.com/dl/package_esp32_index.json`

### Step 0
**_Make sure all SlimStack connectors are clean!_** It is important that all SlimStack connectors in the bottom layer are clean to prevent board malfunctions/short circuits.

> **It is recommended that you use an ESD brush to clean the connectors.**

![](https://github.com/salvatoreraccardi/OBJEX_LINK/blob/main/dir/QuickStart/2.png)

### Step 1
**Before** connecting OBJEX Link to **your PC**, it is recommended to power the board with a smartphone power supply(5V).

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

### Before mounting a module follow the direction of the arrows!

![](https://github.com/salvatoreraccardi/OBJEX_LINK/blob/main/dir/QuickStart/12.png)

Both types of modules mount/dismount the same way, here is an **example with an M1 module** - The same method applies to flexible cables.

### Mount
![](https://i.giphy.com/media/YCuU0DoGvXD5MEiida/giphy.webp)

The module has been **installed correctly**, it's time to try it out!

![](https://github.com/salvatoreraccardi/OBJEX_LINK/blob/main/dir/QuickStart/8.png)

### Dismounting
![](https://media.giphy.com/media/b5RAIw3CRlflxkiorz/giphy.gif)

***

The **Mounting/Dismounting** of an **M0 module **is the same as the **M1 module**.

![](https://github.com/salvatoreraccardi/OBJEX_LINK/blob/main/dir/QuickStart/9.png)

If you have installed an **M0 module**, **you can install another** one next to it.

![](https://github.com/salvatoreraccardi/OBJEX_LINK/blob/main/dir/QuickStart/10.png)



