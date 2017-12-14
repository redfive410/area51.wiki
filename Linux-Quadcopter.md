### References

* Quadcopter 101: http://ardupilot.org/copter/docs/what-is-a-multicopter-and-how-does-it-work.html
* Common Power Module: http://ardupilot.org/copter/docs/common-3dr-power-module.html
* Flysky FS-I6S Intro: https://www.youtube.com/watch?v=K2pPVRTQgi0
* Setting up WIFI on Erle Robotics Debian Jessie, codename: "frambuesa"
  * https://www.raspberrypi.org/documentation/configuration/wireless/wireless-cli.md
  

### Parts List

| Part | Price | Qty |
|---|---|---|
|HobbyKing FPV250 V4 Green Ghost Edition LED Night Flyer FPV Drone (Green) (Kit)|$12.00|1
|Afro 12A UltraLite Multi-Rotor ESC V3 W/BEC (SimonK Firmware)|$9.99|4
|Turnigy 1000mAh 3S 20C Lipo Pack|$5.93| 1
|Quanum BE1806-2300kv Race Edition Brushless Motor 3~4S (CCW)|$6.99| 2
|Quanum BE1806-2300kv Race Edition Brushless Motor 3~4S (CW)|$6.99| 2
|Pi0|$10|1
|PXFMini|€69|1
|PXFMini Power Module|€30|1
|RC Radio and Receiver PPM-SUM https://www.amazon.com/gp/product/B01EZJBTAG|$60|   

### Burning disk image
http://docs.erlerobotics.com/brains/os_images/flashing_os_images/macos
```
diskutil list
diskutil unmountDisk /dev/disk2

sudo dd if=PXFmini-RasperryPiZeroW-29-04-2017.img of=/dev/disk2 bs=1m
Use Control-T to check progress

diskutil eject /dev/disk2
```
### Installing Arudpilot
http://docs.erlerobotics.com/brains/erle-brain-3/sofware/apm

### GPIO Test
```
sudo apt-get install pigpio
sudo pigpiod

wget abyz.co.uk/rpi/pigpio/code/gpiotest.zip
unzip gpiotest.zip
```
Run the gpiotest diagnostic
```
pi@erle-brain-2 ~ $ ./gpiotest 
This program checks the Pi's (user) gpios.

The program reads and writes all the gpios.  Make sure NOTHING
is connected to the gpios during this test.

The program uses the pigpio daemon which must be running.

To start the daemon use the command sudo pigpiod.

Press the ENTER key to continue or ctrl-C to abort...

Testing...
Skipped non-user gpios: 0 1 28 29 30 31 
Tested user gpios: 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 
Failed user gpios: None
```