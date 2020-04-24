# BeagleConnect
The purpose of BeagleConnect is to eliminate the need to write software to connect to a massive library of [sensors](https://en.wikipedia.org/wiki/Sensor), [actuators](https://en.wikipedia.org/wiki/Actuator) and [indicators](https://en.wikipedia.org/wiki/Indicator_(distance_amplifying_instrument)). These are the tools used to automate things in [mechatronics](https://en.wikipedia.org/wiki/Mechatronics).

BeagleConnect uses the collaboratively developed Linux kernel to contain the intelligence required to speak to these devices (sensors, actuators, and indicators), rather than relying on writing code on a microcontroller specific to these devices. Some existing solutions rely on large libraries of microcontroller code, but the integration of communications, maintenance of the library with a limited set of developer resources and other constraints to be explained later make those other solutions less suitable for rapid prototyping than BeagleConnect.

## Concept
* For Linux nerds: think of it as an 802.15.4-based Greybus (instead of Unipro as used by Project Ara), where every BeagleDust board shows up as new SPI, I2C, UART, PWM, ADC, and GPIO controllers that can now be probed to load drivers for the sensors or whatever is connected to them. (Proof of concept of Greybus over TCP/IP: https://www.youtube.com/watch?v=7H50pv-4YXw)
* For MCU folks: think of it as a Firmata-style firmware load that exposes the interfaces for remote access over a secured wireless network. 

## Architecture
* A Cape, PocketCape or Launchpad connects a CC1310 to a Beagle or other Linux host
   * Provides long-range, low-power wireless communications
* A BeagleDust board with a CC1310 is powered by a battery (coin cell or JST connector) or USB connector
   * Provides 2 mikroBus connectors for connecting [Click Boards](https://bbb.io/click)
* Standard firmware on the host-side and target-side CC1310s transport the standard busses
   * Paired with a Linux kernel driver
   * Provides new Linux host controllers for SPI, I2C, UART, PWM, ADC, and GPIO with interrupts
* Two-phase provisioning
   * Add a new BeagleDust to the network -- the host controller drivers and userspace interfaces get exposed
   * Add a supported Click Board to a BeagleDust on the network -- userspace drivers are replaced by kernel drivers for the particular Click Board

### What's different
* No microcontroller code development is required by users
* Userspace drivers makes rapid prototyping really easy
* Kernel drivers makes the support code collaborative parts of the Linux kernel, rather than cut-and-paste

## Development platform
* Linux machine
* 2x [CC1352 Launchpad](http://www.ti.com/tool/launchxl-cc1352r1)
* [Click BoosterPack 2](https://www.mikroe.com/click-booster-pack-2)

## To do items:
* Linux kernel driver
* Provisioning
   * Kconfig and what-not for adding a new BeagleDust to the network
   * Kconfig and what-not for configuring Clicks connected to BeagleDust
* Firmware for host CC13x
* Firmware for device CC13x
* Click Board drivers and device tree formatted metadata for 100 or so Click Boards
* Click Board plug-ins for node-red for the same 100 or so Click Boards
* BeagleDust System Reference Manual and FAQs

## Associated pre-work
* Click Board support for node-red can be executed with native connections on PocketBeagle and BeagleBone Black with mikroBus Cape
   * Device tree fragments and driver updates can be provided via https://bbb.io/click
* The Kconfig style provisioning can be implemented for those solutions, which will require a reboot. We need to centralize edits to /boot/uEnv.txt to be programmatic. As I think through this, I don't think BeagleDust is impacted, because the greybus-style discovery along with Cape/PocketCape EEPROMS will eliminate any need to edit /boot/uEnv.txt.

## User experience concerns
* Make sure no reboots are required
   * Cape/PocketCape EEPROMs should trigger loading whatever drivers are needed and provisioning should load any new drivers
   * Userspace (spidev, etc.) drivers should unload cleanly when 2nd phase provisioning is completed

