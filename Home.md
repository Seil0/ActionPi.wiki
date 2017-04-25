# Welcome to the ActionPi wiki!

Wiki and documentation will bee done soon!

## Installation   
This are the instructions to install all needed programs on raspbian and a ready for use ActionPi software. There are several additional hardware parts needed, make sure you haven't forgot anything.     
### with the build script and an internet connection    
1. set up a new raspbian lite image
2. install the following programs     
`sudo apt-get install usbmount geany cmake imagemagick fbi i2c-tools gpac`     
3. now download the ActionPi Software and unzip it    
`cd /home/pi/Downloads/`      
`wget -O ActionPi-master.zip https://github.com/Seil0/ActionPi/archive/master.zip`     
`unzip ActionPi-master.zip`

4. execute the build script and the ActionPi and all needed libraries software will be installed   
`cd ActionPi-master/`    
`./build.sh`  

### with the build script and no internet connection    
1. set up a new raspbian lite image
2. install the following programs     
`sudo apt-get install usbmount geany cmake imagemagick fbi i2c-tools gpac`     
3. now download or copy the ActionPi Software and unzip it    
`cd /home/pi/Downloads/`      
`wget -O ActionPi_install_offline.zip https://github.com/Seil0/ActionPi/releases/download/1.02/ActionPi_install_offline.zip`     
**or** copy the file in your downloads directory     
`unzip ActionPi_install_offline.zip`

4. execute the build script and the ActionPi and all needed libraries software will be installed   
`cd ActionPi_install_offline/`    
`./build_offline.sh`  


### manual installation
will be done soon      

## hardware installation   
As base for the ActionPi a Raspberry Pi model A is used and a picamera v1 as camera modul.
Maybe in the future there will be also a ActionPi based on the pi zero and the picamera v2.
We also used a real Time clock for the exact time and date, a usb stick as storage for photos and videos and a few buttons to controll the software.     
#### Exact build up will be done soon.