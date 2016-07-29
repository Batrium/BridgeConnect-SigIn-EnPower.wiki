How to upload and configure firmware into BridgeConnect.

##Task #3.1 - create the project folder
create the folder on PC named "BridgeConnect-SigIn-EnPower".  
![folder](https://cloud.githubusercontent.com/assets/6993565/17075428/5c859b64-50d6-11e6-9177-8bde6bab2129.png)

##Task #3.2 - import the files from GitHub
import the files from GitHub source code into folder.  
<https://github.com/Batrium/BridgeConnect-SigIn-EnPower>
![files](https://cloud.githubusercontent.com/assets/6993565/17075443/c35d6a7e-50d6-11e6-82ac-847cb73adbb8.png)


##Task #3.3 - launch project 
To start Arduino project double clicking the "BridgeConnect-SigIn-EnPower.ino" icon in the folder.  
![launchproject](https://cloud.githubusercontent.com/assets/6993565/17075447/d1bb27d2-50d6-11e6-8e19-9b156d50659b.png)


##Task #3.4 - Modify charging targets
Modify charging target to suit battery and charging equipment  
 `const uint16_t HIPOWER_MAX_VOLT = 1230; // 0.1v/bit  typically 123.0v (30S @ 4.10v)`  
 `const uint16_t HIPOWER_MAX_AMP  =  250; // 0.1A/bit  typically  25.0A`  
 `const uint16_t LOPOWER_MAX_VOLT = 1230; // 0.1v/bit  typically 123.0v`  
 `const uint16_t LOPOWER_MAX_AMP  =   10; // 0.1A/bit  typically   1.0A`  

##Task #3.5 - Assign the project board type
Assign board for project to Teensy 3.2 / 3.1 (Tools > Board)  
![arduino_boardselection](https://cloud.githubusercontent.com/assets/6993565/17075384/2c8d2edc-50d5-11e6-9d09-ad463d982432.png)

##Task #3.6 - upload sketch to BridgeConnect
upload sketch to BridgeConnect (Tools > Sketch > Upload )  
![upload firmware](https://cloud.githubusercontent.com/assets/6993565/17075390/3af7c978-50d5-11e6-8edd-8e73fb21f218.png)

##Task #3.7 - automatic launch of TeensyLoader 
The Teensy Loader should automatically be triggerred from the Arduino IDE to upload the firmware (it may require the "BOOT" button be pressed on BridgeConnect). Repeat task #6 if there are problems.  
![teensy loader](https://cloud.githubusercontent.com/assets/6993565/17075393/4b0980a4-50d5-11e6-8552-9cc63d9c17de.png)

##Task #3.8 - launch serial monitor 
![serial monitor](https://cloud.githubusercontent.com/assets/6993565/17075394/660530b0-50d5-11e6-90c4-81355d78df15.png)

##Task #3.9 - Monitor device activity
![device activity](https://cloud.githubusercontent.com/assets/6993565/17075398/78cbc952-50d5-11e6-86f8-ba705c5d0102.png)

##Task #3.10 - Configure PacMon to suit EnPower charger
From within "Setup Wizard" select "PacMon with one(1) battery pack and on/off (non-TC/Elcon) charger"  
![pacmonsetupwizard-chargeroption](https://cloud.githubusercontent.com/assets/6993565/17075399/85ba398c-50d5-11e6-9a4d-f29679c756e2.png)