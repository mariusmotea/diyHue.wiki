# Getting started
To have the Hue Emulator running you will need just the files HueEmulator.py and config.json from BridgeEmulator folder. The file coap-client-linux is compiled for arm devices like raspberry pi and is used for communication with Ikea Tradfri Gateway so you will need it only if you want to control from Hue application(s) the lights paired with your Tradfri Gateway.
 - Download or clone the mirror with git (recommended) `git clone https://github.com/mariusmotea/diyHue.git`
 - Install nmap package for lights autodiscover `sudo apt install namp`. On windows nmap utility is missing and the lights must be added manually in configuration witch is not simple.
 - Create startup systemd file based on the following example:  
```sudo nano /lib/systemd/system/hue-emulator.service```  
paste the following code and edit the path of the emulator script

```[Unit]
Description=Hue Emulator Service
After=multi-user.target

[Service]
Type=idle

WorkingDirectory=/home/pi
ExecStart=/home/pi/HueEmulator.py

[Install]
WantedBy=multi-user.target
```
save and execute the following commands:  
```
sudo chmod 644 /lib/systemd/system/hue-emulator.service
sudo systemctl daemon-reload
sudo systemctl enable hue-emulator.service 
sudo systemctl start hue-emulator.service
```
you can check the service status with ```sudo systemctl status hue-emulator.service ```