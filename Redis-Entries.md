# Redis Server Topic Structure


## REDIS topics in ASCII   
```shell
.
+-- management
|   +-- threads
|       +-- managementRunnable 			(true/false)
|       +-- collisonAvoidanceRunnable		(true/false)
|       +-- databaseReaderRunnable		(true/false)
|       +-- databaseWriterRunnable		(true/false)
|       +-- lidarDataCollectionThreadRunnable   (true/false)
|
+-- sensors
|   +-- lidar
|       +-- angles 		(all values are seperated by a semicolon)
|       +-- distances 		(all values are seperated by a semicolon)
|       +-- timestamp           {sample:20190624T005155Z} CET Time
|       +-- timing
|           +-- startTimeNano
|           +-- endTimeNano
|           +-- diffTimeNano
|           +-- timestamp
|   +-- collsionAvoidance
|       +-- status             
|           +-- front           {sample:objectDetected(0.0)} objectDetected/ok/error(distancesOK/distancesNOK)
|           +-- frontLeft       
|           +-- frontRight
|           +-- left
|           +-- right
|           +-- backLeft
|           +-- backRight
|           +-- timestamp
|   +-- rfid
|       +-- ID
|       +-- present
|       +-- timestamp
|   +-- gyro
|       +-- gyro_x
|       +-- gyro_y
|       +-- gyro_z
|       +-- unit
|       +-- timestamp
|   +-- accelerometer
|       +-- accelerometer_x
|       +-- accelerometer_y
|       +-- accelerometer_z
|       +-- unit
|       +-- timestamp
|   +-- magnetometer
|       +-- magnetometer_x
|       +-- magnetometer_y
|       +-- magnetometer_z
|       +-- unit
|       +-- timestamp
|   +-- barometer
|       +-- pressure
|           +-- data
|           +-- unit
|           +-- timestamp
|       +-- metersinheight
|           +-- data
|           +-- unit
|           +-- timestamp
|   +-- temperature
|       +-- data
|       +-- unit
|       +-- timestamp
|   +-- os
|       +-- network
|           +-- eth0
|               +-- rx_bytes
|               +-- rx_dropped
|               +-- rx_errors
|               +-- rx_mcast
|               +-- rx_overrun
|               +-- rx_packages
|               +-- tx_bytes
|               +-- tx_carrier
|               +-- tx_collsns
|               +-- tx_droppped
|               +-- tx_errors
|               +-- tx_packages
|               +-- timestamp
|      +-- temperatur
|          +-- cpu0
|          +-- unit
|          +-- timestamp
|      +-- top
|           +-- systemTime
|           +-- uptime
|           +-- uptimeUnit
|           +-- users_active
|           +-- loadAverage_1min
|           +-- loadAverage_5min
|           +-- loadAverage_15min
|           +-- cpu_user
|           +-- cpu_system
|           +-- cpu_nice
|           +-- cpu_idle
|           +-- cpu_wait
|           +-- cpu_hardwareInterrupts
|           +-- cpu_softwareInterrupts
|           +-- cpu_stolenTimeByHypervisor
|           +-- memory_total
|           +-- memory_free
|           +-- memory_used
|           +-- memory_bufferCache
|           +-- memory_unit
|           +-- swap_total
|           +-- swap_free
|           +-- swap_used
|           +-- swap_bufferCache
|           +-- swap_unit
|           +-- timestamp

```