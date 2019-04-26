This simple code is used to upload data in csv format to [Thingspeak](https://thingspeak.com/) with Arduino. Using the support page there are [examples](https://la.mathworks.com/help/thingspeak/bulkwritecsvdata.html) for csv format using Ethernet and wifi but not with GSM Modules like the SIM900. 
This code use POST method that is available on AT commands from the SIM900. Some commands are available only on new firmware version  and not  the version that the module comes with.
The firmware used was 1137B06SIM900M64_ST_ENHANCE which is available on SIMCOM [support](https://simcom.ee/documents/?dir=SIM900) page for SIM900.![](https://afel.cl/content/uploads/sim900.jpg)

A procedure of how upload new firmware to the module is available on [Acoptex.com](http://acoptex.com/project/394/basics-project-070c-how-to-update-firmware-of-sim900-gsm-gprs-quad-band-development-board-shield-at-acoptexcom/#sthash.VLnVWIvE.5MKFZ3R5.dpbs)
