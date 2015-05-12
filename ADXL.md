# ADXL Folder

ADXL folder holds files that contain the code for the triple axis accelerometer and I2C Communication for the Beagle Bone Black.  The entire folder is from this github: https://github.com/cagdasc/BeagleBoneBlack-I2C

It is an open source library.


- ADXL345.cpp
- ADXL345.h
- BBB_I2C.cpp
- BBB_I2C.h
- Makefile
- TestADXL345.cpp

### ADXL345.cpp

The ADXL345.cpp file contains all the defined functions for the ADXL345 class. All the getter,setter and constructor methods are in this class. Depends on ADXL345.h


### ADXL345.h

The ADXL345.h file contains function headers and preprocessor directives for the ADXL345 class. This file depends on BBB_I2C.h for the BBBI2C object.


### BBB_I2C.cpp

The BBB_I2C.cpp file contains all the defined functions for the BBB_I2C class. All the getter,setter and constructor methods are in this class. Depends on BBB_I2C.h 

### BBB_I2C.h

The BBB_I2C.h file contains function headers and preprocessor directives for the BBB_I2C class.

### TestADXL345.cpp

Test file to test that the ADXL345 class works and gets data