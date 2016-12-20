# Wilkommen im ActionPi wiki!

Wiki und Dokumentation folgen bald!

## Installation   
Hier findes du die Anleitung um eine fertige ActionPi Software zu bekommen. Es müssen mehrere zusätzliche Programme und Hardware-Teile installiert werden, bitte vergiss nichts.        
### mit dem build script aund einer Internetverbindung    
1. setze ein neues Raspian Image auf
2. installiere die folgenden Programme     
`sudo apt-get install usbmount geany cmake imagemagick fbi i2c-tools gpac`     
3. lade die ActionPi Software herrunter und entpcke sie.    
`cd /home/pi/Downloads/`      
`wget -O ActionPi-master.zip https://github.com/Seil0/ActionPi/archive/master.zip`     
`unzip ActionPi-master.zip`

4. mach das build script ausführbar und führe es aus, die ActionPi Software und alle benötigten Bibliotheken werden nun installiert      
`cd ActionPi-master/`    
`./build.sh`  

### mit dem build script aund **keiner** Internetverbindung    
1. setze ein neues Raspian Image auf
2. installiere die folgenden Programme     
`sudo apt-get install usbmount geany cmake imagemagick fbi i2c-tools gpac`     
3. lade die ActionPi Software herrunter und entpcke sie.        
`cd /home/pi/Downloads/`      
`wget -O ActionPi_install_offline.zip https://github.com/Seil0/ActionPi/releases/download/1.02/ActionPi_install_offline.zip`     
**oder** kopiere die Datei auf deinen Raspberry Pi     
`unzip ActionPi_install_offline.zip`

4. mach das build script ausführbar und führe es aus, die ActionPi Software und alle benötigten Bibliotheken werden nun installiert    
`cd ActionPi_install_offline/`    
`./build_offline.sh`  


### manual installation
will be done soon      

## hardware installation   
Als Basis der ActionPi dient ein Raspberry Pi model A und als Kamera die picamera v1. Vielleicht wird es in Zukunft eine Version mit dem pi zero und der picamera v2 geben. Desweiteren haben wir ein Echtzeitmodul verwendet um immer das exakte Datum zu erhalten und ein paar Button um die Software zu steuern.   
####Exact build up will be done soon.