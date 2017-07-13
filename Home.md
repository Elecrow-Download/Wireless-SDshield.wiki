The Wireless SD card shield allows an Arduino board to communicate wirelessly using a wireless module, and adds storage to your Arduino project. The XBee Shield is based on the Xbee modules from Digi,but can use any Bee module with the same footprint. It supports SD, SDHC, or MicroSD TF cards. Use the on-board toggle switch to select the SD card type. And when you want plug a sd card on it, you should select the switch to the right direction. About the wireless module, it only uses you two pins from PD0 to PD7. With two jump wire, you can select the wireless module to communicate with USB-to-serial converter or with the microcontroller. About the storage, It just uses the SPI ports of Arduino to transfer data with SD , and you can plug more other shield on it. When using the SD Library to access the card, Pin 10 is CS and cannot be used otherwise. SPI also relies on pins 11, 12, and 13 for communication.

![1](https://www.elecrow.com/wiki/images/thumb/f/fb/Wireless_SD_Shield.jpg/400px-Wireless_SD_Shield.jpg)

Features

Arduino , Seeeduino and Crowduino compatible

XBee, Bluetooth Bee, RF Bee and other with the same footprint module compatible

SD card, Micro SD card and SDHC card supportable

3.3v and 5v logical voltage compatible

2.6~3.6v DC power supply

Specifications


Item	          Min	       Typical	        Max	                     Unit

Voltage	           2.7	        3.3	        3.6	                      V

Current	           0.159	40	         200	                      mA

Supported Card Type	SD card(<=2G); Micro SD card(<=2G); SDHC card(<=16G)	/

Supported Card Type	XBee, Bluetooth Bee, RF Bee, GPS Bee.                 	/

Interface Function

![2](https://www.elecrow.com/wiki/images/thumb/f/f8/Wireless_Sd_Interface.jpg/600px-Wireless_Sd_Interface.jpg)

PD0~PD7 –Can be used to communicate with USB-to-serial converter or with the microcontroller.

D10 – Used for CS of SPI

D11 – Used for MOSI of SPI

D12 – Used for MISO of SPI

D13 – Used for SCK of SPI

Usage

How to use SD card

Hardware Installation

![3](https://www.elecrow.com/wiki/images/thumb/f/fb/Wireless_SD_Shield.jpg/400px-Wireless_SD_Shield.jpg)

Size of this preview:800 x 600 pixels

Full resolution (1,383 × 1,037 pixels, file size: 374 KB, MIME type: image/jpeg)



		