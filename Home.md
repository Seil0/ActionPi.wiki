# Welcome to the ActionPi wiki!

Wiki and documentation will bee done soon!

## Installation   
### with the build script     
1. set up a new raspbian lite image
2. download the following programs     
`sudo apt-get install usbmount geany cmake imagemagick fbi i2c-tools gpac`     
3. now download the ActionPi Software and unzip it    
`cd /home/pi/Downloads/`      
`wget -O ActionPi-master.zip https://github.com/Seil0/ActionPi/archive/master.zip`     
`unzip ActionPi-master.zip`

4. execute the build script and the ActionPi and all needed libraries software will be installed   
`cd ActionPi-master/`    
`./build.sh`  

### manual installation