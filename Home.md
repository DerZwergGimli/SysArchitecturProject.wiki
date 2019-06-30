# Welcome to the SysArchitecturProject wiki!
here you will find all the information to get the Vehicle-Emulator running

### System
* Raspbian Stretch with desktop and recommended software??
* Raspberry PI R3 with ethernet connection for downloading software and communication to a management system.




### Connected Sensors
* LIDAR Sensor (xv11) by using [this repo](https://github.com/bmegli/xv11lidar-test/)
* [RFID RC522](https://www.nxp.com/docs/en/data-sheet/MFRC522.pdf)
* [LSM6DS33](https://www.pololu.com/file/0J1087/LSM6DS33.pdf) (accelerometer and gyroscope)
* [LIS3MDL](https://www.pololu.com/file/0J1089/LIS3MDL.pdf) (magnetometer)
* [LPS25H](https://www.pololu.com/file/0J761/LPS25H.pdf) (barometer)


### Software
* Redis Server to allow communication between the modules
* Node-Red with some modules
* Python scripts for the Sensors
* Java Jamaica RealTime binary for mostly for Collision Avoidance and invoking steering actions


### Configuration-file
follow [this Link](https://github.com/DerZwergGimli/SysArchitecturProject/wiki/Config-File).


