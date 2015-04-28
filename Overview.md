The current participants of the Angry Bird project are Daniel Knapp and Giovanni Wong,  
both Computer Engineers in their senior year. 

The project is currently funded and supervised by the Engineers for Exploration at UC San Diego. The project lead is Ali K, who is a graduate student in the CSE department.

The AngryBirds project is currently planning to ship 8 BeagleBone Black boards to Pennsylvania and 12 to Minnesota. 

The current versions of the BeagleBone Blacks only have 1 sensor, which Pennsylvania will receive. 
Minnesota will receive a improved version with multiple sensors and wireless capability, proposed by Daniel

The purpose of the project is study the effects of how birds would react to certain UV films applied to windows  to reduce deaths from collisions against windows. In order to test the films, an external embedded system is required to gather data and devise a feasible solutions. 

The current single sensor BeagleBone Blacks use an ADXL accelerometer to detect collisions when a bird hits a window. The BeagleBone Black has a external camera that continuously takes pictures which is placed into a queue. The oldest pictures are popped off when the queue reaches maximum capacity. When the sensor detects a  possible collision, which is determined by a certain threshold value in the system, the camera will store the images to a SD card relative to the time frame of before the bird collided to after the collision. The current sensor has the range of up to 16 feet by wire.

The suggested improvements to the current setup will enable a single BeagleBone Black to monitor multiple windows  without requiring additional boards. The goal is 2 have sensors working on one board. If everything goes smoothly, the stretch goal would be to add additional 2, to a total of 4.  

Another improvement we would like to implement is wireless communication for sensors placed on the outside of the window. Double pane windows will benefit from this since the vibration may be highly attenuated on the inside. We plan to use 2 transreceiver; one for the outside sensor powered by a external battery and one for the board.

If everything goes according to schedule with leftover additional time, Gio & Daniel will attempt to make the signal processing more efficient, by filtering out the false positives in the event of detecting a collision. Also, adjusting the PRU on the board will enable communication between the sensors and boards in a more time consistent way without bogging down the CPU.