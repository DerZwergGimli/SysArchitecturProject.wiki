# Vehicle 
The vehicle application will emulate the vehicle on a RaspberryPI. The whole application is written in Java with JamicaVM to achieve real-time behavior.    
The realtime-vehicle will read in the LIDAR sensor and will perform some collision avoidance. This data should be sent to a motor and steering controller to perform some actions (but this feature is not implemented right now). The collision avoidance now just checks the sections for obstacles that should be avoided.   

# Management
# Communication
# Sensors
## AltIMU-10 v5
Used library:
*https://gitlab.com/acrandal/python-AltIMU-10v5