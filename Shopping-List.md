## features
- passive cooling (max. CPU temperature < 60 degrees celsius when not directly exposed to sunlight)
- very low OGN noise figure (< 5dB)
- external GNSS mouse
- no AHRS, only Baro module
- total power draw measurements
  - Pi4B, 2GB RAM: ~6.8W
  - Pi3B, 1GB RAM: ~5.4W

***

### tools required
- PH1 screw driver
- small hacksaw (for Pi4B case adjustments and custom aluminium block)
- electric soldering iron (soldering the baro module)

### Raspberry Pi board (1GB RAM is sufficient)
- Pi3B+: [https://www.raspberrypi.com/products/raspberry-pi-3-model-b-plus/](https://www.raspberrypi.com/products/raspberry-pi-3-model-b-plus/) 
- Pi4B: [https://www.raspberrypi.com/products/raspberry-pi-4-model-b/](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/)

### SDRs, Antennas and Cable Adapters Bundle:
- Nooelec: [https://www.nooelec.com/store/stratux-bundle-nano-2-plus.html](https://www.nooelec.com/store/stratux-bundle-nano-2-plus.html)

### Case (designed for Pi3B, some mechanical adjustments required for Pi4B)
- Eleduino (AliExpress): [https://www.aliexpress.com/item/32826483072.html](https://www.aliexpress.com/item/32826483072.html)
- Eleduino (directly): [http://www.eleduino.com/Aluminum-Case-for-ADS-B-Raspberry-Pi-Stratux-DIY-Kit-Black-p10625.html](http://www.eleduino.com/Aluminum-Case-for-ADS-B-Raspberry-Pi-Stratux-DIY-Kit-Black-p10625.html)

### 868MHz Antennas (to replace the 978MHz Nooelec bundle antenna)
- Taoglas: [https://www.taoglas.com/product/ti-85-2113-2dbi-868mhz-terminal-mount-dipole-antenna/](https://www.taoglas.com/product/ti-85-2113-2dbi-868mhz-terminal-mount-dipole-antenna/)
- Delock: [https://www.delock.com/produkt/88688/merkmale.html?f=s](https://www.delock.com/produkt/88688/merkmale.html?f=s)
- Prodrone: [https://shop.prodrone.pl/en_US/p/ProFlex-Vee-868Mhz-915MHz/179](https://shop.prodrone.pl/en_US/p/ProFlex-Vee-868Mhz-915MHz/179) (make sure to select the appropriate frequency and connector)
- GliderDesignParts: [http://www.gliderdesignparts.de/ant_flarm.en.html](http://www.gliderdesignparts.de/ant_flarm.en.html)

### 1090MHz Antennas (to replace the 1090MHz Nooelec bundle antenna)
- Prodrone: [https://shop.prodrone.pl/en_US/p/ProFlex-Vee-868Mhz-915MHz/179](https://shop.prodrone.pl/en_US/p/ProFlex-Vee-868Mhz-915MHz/179) (custom order, you specifically need to order 1090MHz)
- GliderDesignParts: [http://www.gliderdesignparts.de/ant_adsb.en.html](http://www.gliderdesignparts.de/ant_adsb.en.html)

### Antenna leg orientation remarks:
- all antennas need to be oriented vertically, in case of ProDrone and GliderDesignParts one antenna leg vertically, the other one horizontally
- only the Taoglas and the Nooelec bundle antennas are hinged so make sure to order an SMA adapter (angled) for all other antennas according to your needs
- both ProDrone and GliderDesignParts antennas can be custom ordered with either a straight or an angled SMA connector

### GNSS
- TopGNSS: [https://www.aliexpress.com/item/32951942245.html](https://www.aliexpress.com/item/32951942245.html)

### Baro Module
  - Pimoroni: [https://shop.pimoroni.com/products/bmp280-breakout-temperature-pressure-altitude-sensor?variant=15383480336467](https://shop.pimoroni.com/products/bmp280-breakout-temperature-pressure-altitude-sensor?variant=15383480336467)

### Cooling
- Arctic Cooling Pads: [https://www.arctic.de/en/TP-2-APT2560/ACTPD00003A](https://www.arctic.de/en/TP-2-APT2560/ACTPD00003A)
- custom aluminium block: 10x10x15mm (to make the entire case lid a large heat sink)
- assembly:
  - put two cooling pads on top of each of the Pi's USB port metal case
  - put one cooling pad on both sides of the aluminium block
  - put the aluminium block between the CPU and the case carefully when closing the case lid

![IMG_0926](https://user-images.githubusercontent.com/43483458/173020390-2d508e01-8e5c-4de0-90e3-c11a79c09354.jpeg)


### Mounting (optional)
- Ram Mount: [https://www.rammount.com/part/RAP-224-1U](https://www.rammount.com/part/RAP-224-1U)