See https://github.com/jadonk/beagleconnect/projects/1 for task breakdown

# Deliverables
## MSP430 firmware
- [x] USB-to-UART function for CC1352R debug console
- [ ] USB pass-through for host gateway
- [ ] CC1352R firmware update
## CC1352R firmware
- [ ] Greybus over BLE and SubG 802.15.4 (and optionally 2.4 802.15.4)
- [ ] Greybus support for mikroBUS (GPIO, I2C, SPI, UART, PWM, ADC, 
- [ ] gateway router radio function for 802.15.4
- [ ] secure communications
## Linux updates for host
- [x] mikroBUS driver
- [x] Greybus patches (gb-netlink)
- [ ] gateway router driver modifications (if required)
## Extended Gbridge application for Linux host
- [ ] communications, discovery and enumeration
- [ ] secure communications
- [ ] possible integration of more components into Linux kernel
## Host demo support
- [ ] Raspberry Pi OS setup
- [ ] x86 laptop Ubuntu setup
- [ ] BeagleBone Black Wireless setup
- [ ] BeagleBone AI setup
## Hardware
- [ ] Leash PCB
- [ ] case
- [ ] certification
## Documentation
- [ ] SRM
- [ ] NPI

# Supporting deliverables
## mikroBUS updates
- [ ] 3.0 specification
- [ ] >100 updated Click board designs