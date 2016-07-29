##Overview of Hardware assembly
To wire up the BridgeConnect, EnPower CH4100, PacMon
![img_4614](https://cloud.githubusercontent.com/assets/6993565/17075026/becd29f6-50ca-11e6-90ca-eecfd0e6ca71.JPG)

To adopt the EnPower CH4100 - lithium battery charger
![ch4100-series-battery-charger](https://cloud.githubusercontent.com/assets/6993565/17075125/37f86dfc-50cd-11e6-991e-877ceca12b69.jpg)

##Task #1.1 - connect to EnPower charger
On the EnPower connector connect join the blue to blue and green to yellow cables, ensure that you add the 120 ohm terminating resistor. Recommended that you use twisted pair cable of at least 8 turns per 10cm (Ethernet cable is ok provided not solid core).

![img_4625](https://cloud.githubusercontent.com/assets/6993565/17075034/015ff7e4-50cb-11e6-9831-65cb486de107.JPG)

##Task #1.2 - connect to BridgeConnect CAN2 port
wiring using pin 16 = blue and pin 17  = green/yellow (include a 120ohm terminator resistor)
![img_4617](https://cloud.githubusercontent.com/assets/6993565/17075037/3c38c9ea-50cb-11e6-8564-9c134ec47410.JPG)

##Task #1.3 - power and signal input to BridgeConnect 
12vdc power = Red (required for both ExpansionBoard pin1 and BridgeConnect pin1)
12vdc gnd = Black (required for both ExpansionBoard pin1 and BridgeConnect pin1)
Signal    = White
![img_4616](https://cloud.githubusercontent.com/assets/6993565/17075073/14993ef0-50cc-11e6-9db9-cf9f6c63a663.JPG)

##Task #1.4 - power and signal output from PacMon
Charging supply power to pacmon  (RED pin28, BLACK pin31)
BridgeConnect power from +12VDC (RED pin23)  and 12vdc gnd (BLACK pin 31)
BridgeConnect signal from WHITE pin22
![img_4615](https://cloud.githubusercontent.com/assets/6993565/17075077/2f318f7e-50cc-11e6-8d83-557e34ca6397.JPG)
