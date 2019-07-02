# Overview
![OverviewDiagram]
(https://github.com/DerZwergGimli/SysArchitecturProject/blob/master/images/%E2%81%AASys-Arch.png)
# Vehicle 
The vehicle application will emulate the vehicle on a RaspberryPI. The whole application is written in Java with JamicaVM to achieve real-time behavior.    
The realtime-vehicle will read in the LIDAR sensor and will perform some collision avoidance. This data should be sent to a motor and steering controller to perform some actions (but this feature is not implemented right now). The collision avoidance now just checks the sections for obstacles that should be avoided.  

To get a brief overview of the Realtime-Part of the application there are two sequence diagrams.
![mainSquence](https://github.com/DerZwergGimli/SysArchitecturProject/blob/master/images/mainSequence_Vehicle.png)

![managerSequence](https://github.com/DerZwergGimli/SysArchitecturProject/blob/master/images/sequenceManager_Vehicle.png)



# Management
## Communication Management 
The communication management is made by a separate Java Application running on the JVM with the normal JRE.
The following is a brief overview of the architecture of the application.
![Management_Statemachine](https://github.com/DerZwergGimli/SysArchitecturProject/blob/master/images/Statechart_ComManager.png)
![ComManagerClassDiagram](https://github.com/DerZwergGimli/SysArchitecturProject/blob/master/images/AutonomV_ClassDiagram2.png)
## UI
We realized our management UI via Node-Red. The flows you can find [here](https://github.com/DerZwergGimli/SysArchitecturProject/blob/master/UI-NodeRed/flows.json).   
Just to get an overview here are some images.
![NodeRed_Sensors](https://github.com/DerZwergGimli/SysArchitecturProject/blob/master/images/nodeRed_Sensors.png)
![NodeRed_SystemControl](https://github.com/DerZwergGimli/SysArchitecturProject/blob/master/images/nodeRed_systemControl.png)
![NodeRed_systemMonitoring](https://github.com/DerZwergGimli/SysArchitecturProject/blob/master/images/nodeRed_systemMonitoring.png)
# Communication
# Sensors
## schematic
![schematic ](https://github.com/DerZwergGimli/SysArchitecturProject/blob/master/images/System_architecture.jpg)
## AltIMU-10 v5
Used library:
* https://gitlab.com/acrandal/python-AltIMU-10v5

This script use the sensors:
* LSM6DS33 accelerometer and gyro and temperature
* LIS3MDL magnetometer
* LPS25H barometric
### Activate I2C
We use I2C to communicate with the sensors. 
To enable I2C go to the raspberry configuration tool with `sudo raspi-config`, then to `Interfacing Options` and then enable I2C.
### Python Sequence Diagram 
![AltIMU-10](https://github.com/DerZwergGimli/SysArchitecturProject/blob/master/images/AltIMU-10.png)
## RFID-RF522
Used Library:
* https://github.com/lthiery/SPI-Py.git
* https://github.com/pimylifeup/MFRC522-python.git
### Activate SPI
We use SPI to communicate with the sensor. 
To enable SPI go to the raspberry configuration tool with `sudo raspi-config`, then to `Interfacing Options` and then enable SPI.
### Python Sequence Diagram 
![RFID](https://github.com/DerZwergGimli/SysArchitecturProject/blob/master/images/RFID.png)
