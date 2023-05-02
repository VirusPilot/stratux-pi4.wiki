## features
- passive cooling with custom aluminium block (max. CPU temperature < 60 degrees celsius when not directly exposed to sunlight)
- very low OGN noise figure (< 5dB)
- external GNSS mouse
- total power draw measurements
  - **Pi3B**, 1GB RAM: ~5.4W
  - **Pi3B+**, 1GB RAM: ~6.6W
  - **Pi4B**, 2GB RAM: ~6.8W

***
![IMG_0928](https://user-images.githubusercontent.com/43483458/173189684-e39a40c8-791f-4a4a-9d39-171eb68667ff.jpeg)
***

### tools required
- PH1 screw driver
- small hacksaw (for mechanical case adjustments and custom aluminium block)
- 5mm drill bit for optional mounting

### Raspberry Pi board (1GB RAM is sufficient)
- Pi3B: [https://www.raspberrypi.com/products/raspberry-pi-3-model-b/](https://www.raspberrypi.com/products/raspberry-pi-3-model-b/)
- Pi3B+: [https://www.raspberrypi.com/products/raspberry-pi-3-model-b-plus/](https://www.raspberrypi.com/products/raspberry-pi-3-model-b-plus/) 
- Pi4B: [https://www.raspberrypi.com/products/raspberry-pi-4-model-b/](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/)

### SDRs, Antennas and Cable Adapters Bundle:
- Nooelec nano 2+: [https://www.nooelec.com/store/stratux-bundle-nano-2-plus.html](https://www.nooelec.com/store/stratux-bundle-nano-2-plus.html) (SDR plastic cases need to be removed so that two SDRs fit in the USB ports)
- Nooelec nano 3: [https://www.nooelec.com/store/stratux-bundle-nano-3.html](https://www.nooelec.com/store/stratux-bundle-nano-3.html)

### Eleduino Stratux Case (designed for Pi3B, some mechanical adjustments required for Pi4B)
- Eleduino Store: [http://www.eleduino.com/Aluminum-Case-for-ADS-B-Raspberry-Pi-Stratux-DIY-Kit-Black-p10625.html](http://www.eleduino.com/Aluminum-Case-for-ADS-B-Raspberry-Pi-Stratux-DIY-Kit-Black-p10625.html)
- latest version of this case includes a fan - certainly a good alternative but instead of the fan, passive cooling with custom aluminium blocks as described below is still possible

![Aluminum Case for ADS-B Raspberry Pi Stratux DIY Kit Black-1](https://user-images.githubusercontent.com/43483458/173190437-577f0504-8cd9-4fc9-a853-02e41adf37d5.jpg)

### Hammond Case (standard aluminium case, needs more mechanical adjustments, Pi board needs to be mounted upside down)
- Hammond: [https://www.hammfg.com/part/1455J1601BK](https://www.hammfg.com/part/1455J1601BK)

![1455j1601bkrb](https://user-images.githubusercontent.com/43483458/174755613-37c8ea60-8dc0-4fdb-ab64-f890133fe283.jpg)

### 868MHz Antennas (necessary to replace the 978MHz Nooelec bundle antenna)
- Taoglas: [https://www.taoglas.com/product/ti-85-2113-2dbi-868mhz-terminal-mount-dipole-antenna/](https://www.taoglas.com/product/ti-85-2113-2dbi-868mhz-terminal-mount-dipole-antenna/)
- Delock: [https://www.delock.com/produkt/88688/merkmale.html?f=s](https://www.delock.com/produkt/88688/merkmale.html?f=s)
- Prodrone: [https://shop.prodrone.pl/en_US/p/ProFlex-Vee-868Mhz-915MHz/179](https://shop.prodrone.pl/en_US/p/ProFlex-Vee-868Mhz-915MHz/179) (make sure to select the appropriate frequency and connector)
- GliderDesignParts: [http://www.gliderdesignparts.de/ant_flarm.en.html](http://www.gliderdesignparts.de/ant_flarm.en.html)

### 1090MHz Antennas (as an alternative to the 1090MHz Nooelec bundle antenna)
- Prodrone: [https://shop.prodrone.pl/en_US/p/ProFlex-Vee-868Mhz-915MHz/179](https://shop.prodrone.pl/en_US/p/ProFlex-Vee-868Mhz-915MHz/179) (custom order, you specifically need to order 1090MHz)
- GliderDesignParts: [http://www.gliderdesignparts.de/ant_adsb.en.html](http://www.gliderdesignparts.de/ant_adsb.en.html)

### Antenna leg orientation remarks:
- all antennas need to be oriented vertically, in case of ProDrone and GliderDesignParts one antenna leg vertically, the other one horizontally
- only the Taoglas and the Nooelec bundle antennas are hinged so make sure to order an SMA adapter (angled) for all other antennas according to your needs
- both ProDrone and GliderDesignParts antennas can be custom ordered with either a straight or an angled SMA connector

### GNSS (some mechanical adjustments required to the Eleduino case side cover so that the USB plug fits, a M5 rubber grommet is recommended)
- TopGNSS GN-803G (AliExpress): [https://www.aliexpress.com/item/32951942245.html](https://www.aliexpress.com/item/32951942245.html)
- TopGNSS GNSS100L (AliExpress): [https://www.aliexpress.com/item/32947733363.html](https://www.aliexpress.com/item/32947733363.html)
- TopGNSS GN-803G (directly): [https://www.topgnss.com/product1/showproduct.php?id=38](https://www.topgnss.com/product1/showproduct.php?id=38)
- TopGNSS GNSS100L (directly): [https://www.topgnss.com/product1/showproduct.php?id=37](https://www.topgnss.com/product1/showproduct.php?id=37)

### Baro only version
  - dross:aviation: [https://dross.net/aviation/shop/assembled-plug-play-ready-bmp280-pressure-altitude-sensor-boards-for-stratux-flarm/](https://dross.net/aviation/shop/assembled-plug-play-ready-bmp280-pressure-altitude-sensor-boards-for-stratux-flarm/) (make sure to select board type v3.1)
  - Pimoroni: [https://shop.pimoroni.com/products/bmp280-breakout-temperature-pressure-altitude-sensor?variant=15383480336467](https://shop.pimoroni.com/products/bmp280-breakout-temperature-pressure-altitude-sensor?variant=15383480336467) (electric soldering iron required)

### AHRS and Baro version
 - dross:aviation: [https://dross.net/aviation/shop/assembled-plug-play-ready-sensor-boards-for-stratux-flarm-gy91-mpu9250-mpu9255-bmp280/](https://dross.net/aviation/shop/assembled-plug-play-ready-sensor-boards-for-stratux-flarm-gy91-mpu9250-mpu9255-bmp280/) (make sure to select board type v3.1)

### Cooling
- Arctic Cooling Pads: [https://www.arctic.de/en/TP-2-APT2560/ACTPD00003A](https://www.arctic.de/en/TP-2-APT2560/ACTPD00003A)
- custom aluminium block (to make the entire case lid a large heat sink)
  - for **Pi3B+** and **Pi4**: 10x10x15mm
  - for **Pi3B**: 15x15x15mm
- assembly:
  - put two cooling pads on top of each of the Pi's USB port metal cases
  - put one cooling pad on both sides of the aluminium block
  - put the aluminium block between the CPU and the case carefully when closing the case lid

![IMG_0926](https://user-images.githubusercontent.com/43483458/173020390-2d508e01-8e5c-4de0-90e3-c11a79c09354.jpeg)


### Mounting (optional, you need to drill two 5mm holes in the case bottom)
- Ram Mount: [https://www.rammount.com/part/RAP-224-1U](https://www.rammount.com/part/RAP-224-1U)