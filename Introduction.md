OBJEX Link is a **modular** IoT board, is designed for hobbyists, makers, designers, students, and can also be used in industrial applications. It is designed to develop **IoT devices**, which are **easy** to **repair** and **reusable** at the end of the device life cycle. The form factor of OBJEX Link is meant to fit several applications like(IoT button, Temperature sensor, security camera, motor driver, etc). With modules, the user can customize easily the hardware for your projects.

OBJEX Link consists of a **mainboard**(microcontroller + WiFi/Bluetooth) and **modules**(sensor, driver, camera, display, etc).

![](https://github.com/salvatoreraccardi/OBJEX_LINK/blob/main/dir/blockdiagram/1.png)

### OBJEX Link Rev1.5

**Features:**
- **Size:** 24.1x24.1mm
- **Compatible modules** 
  * 2xM0(10x20mm)
  * 1xM1(20x20mm)
- **Hardware**
  * Microcontroller(ESP32-PICO-D4)
  * Antenna 2.4GHz(WiFi and Bluetooth)
  * Serial bridge(CP210x)
  * Battery manager(MCP73833T)
  * LDO(5V To 3V3 - MAX 1.5A)
  * Slimstack connectors x4
  * ESD Protection(VBUS, D+, and D-)
  * USB-C Type 2.0
  * RGB Led(WS2812-2020)
  * Battery LVL sens(Resistors)
  * USB-C status(Resistors)


## Modules

**Modules are an essential element of OBJEX Link.** They are the modules that allow OBJEX Link to detect temperature, control a motor, etc - (like Arduino shields but smaller and more compact).

**Types of modules**

There are currently two module formats to ensure maximum customization.

| Type | Description     | Size    | PCB thickness | Connector | Connector Type | 3V3 | 5V | A |
|------|-----------------|---------|---------------|-----------|----------------|-----|----|---|
| M0   | Standard Module | 10x20mm | 0.8mm         | 2         |  BM28B0              |  ✓   |  ✓  | 5 |
| M1   | Standard Module | 20x20mm | 0.8mm         | 4         |  BM28B0              |  ✓   |  ✓  | 5 |

![SlimStack connectors](https://github.com/salvatoreraccardi/OBJEX_LINK/blob/main/dir/2-1.png)

**[All modules](https://github.com/salvatoreraccardi/OBJEX_LINK/tree/main/modules) are open source, so any user can develop their own module.** If you want to develop your first module [click here](https://github.com/salvatoreraccardi/OBJEX_LINK/tree/main/kicad_library) to download the connector library.

 _The applications of OBJEX Link are so many, but obviously, they are limited by the number of modules available._ If you need very compact and reliable hardware for your IoT devices, OBJEX Link is the best choice.

## SlimStack connectors

The modules are connected with OBJEX Link through four low-profile **SlimStack connectors**. These low-profile connectors allow for maximum board compactness, in this way, you can use OBJEX Link for tiny devices.

![SlimStack connectors](https://github.com/salvatoreraccardi/OBJEX_LINK/blob/main/dir/3.jpg)

## Socket 
Slimstack connectors are not easy to be soldered, and you need specific equipment to do so. If you want to use OBJEX Link in your project without soldering the SlimStack connectors, you can use a custom socket (you can buy it).

![SlimStack connectors](https://github.com/salvatoreraccardi/OBJEX_LINK/blob/main/dir/socket_1.png)

You can implement OBJEX Link easily in your projects, you just need to [Download](https://github.com/salvatoreraccardi/OBJEX_LINK/blob/main/kicad_library/OBJEX_LINK-SOCKET.kicad_mod) the socket footprint. 


## Flexible cables
If you've ever opened a smartphone or any smart device you've surely noticed the presence of **flexible PCBs** to connect PCBs or circuit elements. With these flexible PCBs, it is possible to make the design of the device as **compact** as possible.

![](https://github.com/salvatoreraccardi/OBJEX_LINK/blob/main/dir/Flex_1.png)

**Flexible cables **give you the opportunity to make the **modules versatile** and most importantly to fit the type of design or the **final application** of the designed device.

![](https://github.com/salvatoreraccardi/OBJEX_LINK/blob/main/dir/Flex_3.png)