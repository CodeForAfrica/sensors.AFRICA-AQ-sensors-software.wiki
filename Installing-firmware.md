> Previous page: [Components supply](Components-supply) - Next page: [Known Errors](Errors)

# Installing USB2Serial driver
The operating system of the computer which will upload the sensor software or "firmware" to the NodeMCU - also called _to flash_ - will need a driver to communicate with it. The computer will interact with the USB2Serial chip on the NodeMCU. This will also depend on the version of the NodeMCU. Linux natively provides drivers already. 

# Identify NodeMCU version
If the version of the NodeMCU is unknown, a description of either `CP2102` or `CH340G` can be found on the back. Alternatively, the chips are marked, in which case you will most likely need a magnifying glass. 

## CP2102 (NodeMCU v2)
CP210x USB TO UART Bridge Drivers

* [Mac/Win drivers](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads)

## CH340G (NodeMCU v3)
CH340G Bridge Drivers

* [Driver page of the manufacturer (Chinese)](http://www.wch.cn/download/CH341SER_ZIP.html)
* [Mac drivers](http://www.wch.cn/download/CH341SER_MAC_ZIP.html), or for Sierra see [these successfully tested instructions](https://github.com/adrianmihalko/ch340g-ch34g-ch34x-mac-os-x-driver)
* [Windows drivers](http://www.arduined.eu/files/CH341SER.zip)
* [Raspberry Pi drivers](https://github.com/aperepel/raspberrypi-ch340-driver)

Restart the computer after installing the drivers. _Comment MacOS >10.9_: Unsigned drivers have to be explicitly allowed. A good description can be found [here](https://tzapu.com/making-ch340-ch341-serial-adapters-work-under-el-capitan-os-x/). 

# Install firmware
  
**Caution:** Do not use USB cables longer than 1m for uploading the firmware to NodeMCU. 

We will be describing _two_ variants of installing the sensor software. _VARIANT 1_ includes a compilation of the source code, whereas with _VARIANT 2_ you use the esptool to upload binaries. [VARIANT 2](#variant-2-command-line) is recommended for beginners. For both variants, you'll need the follow these instructions: 

1. Download and install [Visual Studio Code](https://code.visualstudio.com/download).
2. Install [PlatformIO for Visual Studio Code](https://platformio.org/install/ide?install=vscode).
3. Restart Visual Studio Code.

## Identifying the USB port
In order to upload the firmware you will need to supply information of the USB port the operating system is supposed to use. You can do this by connecting the NodeMCU to the port you want to use later on and then starting Visual Studio IDE, and starting the PlatformIO extension. At <kbd>Set upload/monitor/test port</kbd> on the status bar, the available ports will be listed and the NodeMCU should be easy to find. Close the IDE now to free up the ports. 

* MAC: `CP2102` on `/dev/cu.SLAB_USBTOUART` and `CH340G` on `/dev/cu.wchusbserialXXXXXXXX`.
* Windows: `COM3`. If it's not that port, just try the next ones in the list of available ports.
* Linux: `/dev/ttyUSB0` or similar

## VARIANT 1 Visual Studio Code IDE
Here we show how to compile the firmware yourself and upload it to the NodeMCU. 

4. Start Visual Studio Code IDE and the PlatformIO extension (after previously installing platform packages and closing them).
7. Now connect the NodeMCU via USB and select the port from <kbd>Set upload/monitor/test port</kbd> on the status bar.
8. Copy the [source code][] to your computer. The best and most convenient method is to clone the [repository][] or download the [repository as archive][] and unpack it. Alternatively all files from the [source code][] directory can be manually copied as well. 
9. Open the sketch (`INO`) file in Visual Studio Code via the PlatformIO extension. 
10. Change the `ext_def.h` to meet your requirements (WLAN configuration, sensors, ...)  
11. Now flash the NodeMCU with <kbd>PlatformIO: Upload</kbd> or the upload button (right arrow) on the status bar.
<img width="1439" alt="upload_firmware" src="https://github.com/CodeForAfrica/sensors.AFRICA-AQ-sensors-software/assets/28044355/047a5140-3e0c-4e11-b35c-6d7fb2e4c192">

[source code]: https://github.com/CodeForAfrica/sensors.AFRICA-AQ-sensors-software/tree/recent_luftdaten_master/airrohr-firmware
[repository]: https://github.com/CodeForAfricaLabs/sensors.AFRICA-AQ-sensors-software
[repository as archive]: https://github.com/CodeForAfricaLabs/sensors.AFRICA-AQ-sensors-software/releases

## VARIANT 2 Command line
In this variant, we will use the command line tool, _esptool_. 

4. Access the compiled firmware, in your preferred language, from the <kbd>builds</kbd> subfolder of the <kbd>airrohr-firmware</kbd> folder.
5. Open a command prompt or terminal in your operating system.
6. Paths below may differ due to different version numbers - also the location of the esptool might have changed with your installation:
    * Windows: `"PATH-TO-ESPTOOL" -vv -cd nodemcu -cb 57600 -ca 0x00000 -cp COM11 -cf "_PATH-TO-DOWNLOADED-FIRMWARE-FILE_"` 
      * Change the port after`-cp` to yours 
      * Use quotation marks as documented
    * Linux/MacOS: `$PATH-TO-ESPTOOL -vv -cd nodemcu -cb 57600 -ca 0x00000 -cp $USBPORT -cf $BINARY` 
      * `$USBPORT` might look like something like this `/dev/cu.wchusbserial1410` or `/dev/ttyUSB0` 
      * `$BINARY` is the path to the binary, eg. `latest_en.bin` or `sensors-software/airrohr-firmware/airrohr-firmware.ino.nodemcu.bin`  

# Deleting the configuration

For Linux, yet untested with macOS, there's a script to delete the config [here](https://github.com/CodeForAfricaLabs/sensors.AFRICA-AQ-sensors-software/tree/develop/utils/flash).

## rm config VARIANT 1
You can delete the config with Arduino IDE and the [ESP8266fs Plugin](https://github.com/esp8266/arduino-esp8266fs-plugin). After installing and executing the plugin, you'll have to confirm that you want to upload an _empty_ SPIFFS image. The upload process (3 MB) might take a while. Once finished, the NodeMCU can be restarted.  
You can also delete the config with Visual Studio Code and PlatformIO by:
* opening the terminal on VSCode.
* navigating to the root directory of the project in the terminal
* running <kbd>platformio run --target erase</kbd> to erase the flash
* waiting for the erase process to complete. 
Once this process is complete, the flash is now erased, and the NodeMCU flash memory should be now empty.
  
## rm config VARIANT 2
Download [this image file](https://github.com/CodeForAfricaLabs/sensors.AFRICA-AQ-sensors-software/blob/develop/airrohr-firmware/ppd42ns-wificonfig-ppd-sds-dht.spiffs.bin) and use the esptool, similar to [VARIANT 2](#variant-2-command-line), but with these modifications: 
* change `-ca 0x00000` to `-ca 0x100000` 
* change the path to match that of the downloaded file. See above mentioned [script](https://github.com/CodeForAfricaLabs/sensors.AFRICA-AQ-sensors-software/tree/develop/utils/flash).

# Testing sensor activity 
In Visual Studio code, activate the PlatformIO extension. In the toolbar, click on the plug symbol button/ <kbd>PlatformIO: Serial Monitor</kbd>. The output, including errors, can be monitored here.