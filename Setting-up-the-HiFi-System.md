By following this manual you will be able to set up a functional multiroom system in your home. 

### 1. Hardware
One raspberry with desired audio output is required per room that will be part of the multiroom system.

In our prototype, we used following specifications for three rooms:
* Raspberry 3, audio via HifiBerry Amp2 Shield (for running passive speakers)
* Raspberry 3, audio via audio jack
* Raspberry Zero Wh, audio via USB soundcard

Numerous combinations of pis and shields are of course possible, this depends on your desired audio quality and budget.
You can find a total list of required hardware [here](https://github.com/ElAsturiano/Volumio-Presence-Registrator-Plugin/wiki/Hardware-&-Preisliste).

### 2. Preparing the raspberries
Our hifi system is based on volumio, so each raspberry has to be equipped with an open source operating system. Currently (14.01.2020) the system is running on volumio [version 2.657](https://www.dropbox.com/sh/taj49goum4pkukg/AAC3TTTpBEXREGs1MJZ8E4ata?dl=0). 
How to install volumio is explained [here](https://github.com/ElAsturiano/Volumio-Presence-Registrator-Plugin/wiki/Volumio-installieren). To be able to install plugins via the command line you need to [activate SSH](https://github.com/ElAsturiano/Volumio-Presence-Registrator-Plugin/wiki/wie-aktiviert-man-SSH-auf-dem-Raspberry) first and establish a connection [with putty](https://github.com/ElAsturiano/Volumio-Presence-Registrator-Plugin/wiki/Verbindung-mit-Putty-einrichten) (program for giving instructions to the raspberry via command line). To gain access to each raspberry you need the IP address, which can be displayed easily by various [wireless network watchers](https://downloads.zdnet.de/3574/wireless-network-watcher/).

### 3. Installing snapcast and presence registrator plugins
Follow the instructions for the [complete installation](https://github.com/ElAsturiano/Volumio-Presence-Registrator-Plugin/wiki/Komplettinstallation-der-Plugins-presence_registrator-und-SnapCast) of the snapcast and presence registrator plugin to make the pi a part of the multiroom system. 

### 4. Setting up snapcast
Now snapcast needs to be installed. A manual for that is provided [here](https://github.com/ElAsturiano/Volumio-Presence-Registrator-Plugin/wiki/Snapcast-einrichten).

### 5. Setting up the presence registrator plugins
The Presence Registrator Plugin can be [set up](https://github.com/ElAsturiano/Volumio-Presence-Registrator-Plugin/wiki/presence_registrator-einrichten) via the Volumio web interface.

### 6. Assembly of door and room motionsensor & pins
The sensors need to be connected to the pins according to the settings of the presence registrator plugins. You can use [jumper wires](https://www.amazon.de/Female-Female-Male-Female-Male-Male-Steckbr%C3%BCcken-Drahtbr%C3%BCcken-bunt/dp/B01EV70C78/ref=asc_df_B01EV70C78/?tag=googshopde-21&linkCode=df0&hvadid=310491639325&hvpos=1o1&hvnetw=g&hvrand=10044612848852186026&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9044483&hvtargid=pla-362913641420&psc=1&th=1&psc=1&tag=&ref=&adgrpid=59900935617&hvpone=&hvptwo=&hvadid=310491639325&hvpos=1o1&hvnetw=g&hvrand=10044612848852186026&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9044483&hvtargid=pla-362913641420) for that. The [sensors](http://www.linkerkit.de/index.php?title=LK-PIR) have to be connected accordingly:
* VCC with GPIO pin for 3,3V or 5V voltage (e.g. pin no. 1)
* GND with GPIO pin for GND (e.g. pin no. 6)
* SIG with GPIO pin that is configured to listen for a signal (previously set in the plugin setttings, the default GPIO pin for the door is no. 17, for the room it is no. 27)

The [assignment of the GPIO pins](https://github.com/ElAsturiano/Volumio-Presence-Registrator-Plugin/wiki/GPIO-Pin-Belegung-Raspberry-Hifiberry) of a raspberry pi 3b can be found [here](https://github.com/ElAsturiano/Volumio-Presence-Registrator-Plugin/wiki/GPIO-Pin-Belegung-Raspberry-Hifiberry). 

### 7. Printing the 3D case for assembly above the door

We created [3D models](https://github.com/ElAsturiano/Volumio-Presence-Registrator-Plugin/tree/master/3d_models) for the door sensors that can be printed with a 3D printer. These cases can hold the pis and the two sensors each, and can be mounted above the door of each room that is part of the multi room system. You can use double-sided tape or screws to mount the case above your doors. 
