### References

* Quadcopter 101: http://ardupilot.org/copter/docs/what-is-a-multicopter-and-how-does-it-work.html
* Common Power Module: http://ardupilot.org/copter/docs/common-3dr-power-module.html
* Flysky FS-I6S Intro: https://www.youtube.com/watch?v=K2pPVRTQgi0
* Setting up WIFI on Erle Robotics Debian Jessie, codename: "frambuesa"
  * https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md
  

### Parts List

| Part | SKU | Price | Qty |
|------|-----|------|---------|
|HobbyKing FPV250 V4 Green Ghost Edition LED Night Flyer FPV Drone (Green) (Kit)|366000034-0|$12.00|1
|Afro 12A UltraLite Multi-Rotor ESC V3 W/BEC (SimonK Firmware)|9192000139-0|$9.99|4
|Turnigy 1000mAh 3S 20C Lipo Pack|T1000.3S.20|$5.93| 1
|Quanum BE1806-2300kv Race Edition Brushless Motor 3~4S (CCW)|9206000118-0|$6.99| 2
|Quanum BE1806-2300kv Race Edition Brushless Motor 3~4S (CW)|9206000117-0|$6.99| 2
|Pi0||$10|1
|PXFMini||€69|1
|PXFMini Power Module||€30|1
|RC Radio and Receiver PPM-SUM https://www.amazon.com/gp/product/B01EZJBTAG||$60|   

### Burning disk image 
```
diskutil list
diskutil unmountDisk /dev/disk2

sudo dd if=PXFmini-RasperryPiZeroW-29-04-2017.img of=/dev/disk2 bs=1m
Use Control-T to check progress

diskutil eject /dev/disk2

```
