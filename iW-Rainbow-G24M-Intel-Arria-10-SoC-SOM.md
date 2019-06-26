# _**iW Rainbow G24M Intel Arria 10 SoC SOM**_
![](https://www.bing.com/images/search?view=detailV2&ccid=4647+qWb&id=3CF47BC3A71473DA62BBC889DF03CC11274E7C52&thid=OIP.4647-qWbi7WPzVHhCuad8wHaJN&mediaurl=http%3A%2F%2Fwww.iwavesystems.com%2Fmedia%2Fcatalog%2Fproduct%2Fcache%2F1%2Fimage%2F9df78eab33525d08d6e5fb8d27136e95%2Fa%2Fr%2Farria-10-soc-som-iw-g24m-iwave-systems.jpg&exph=749&expw=602&q=arria+10+&simid=607994929406280594&selectedindex=9&mode=overlay&adlt=demote&shtp=GetUrl&shid=c83e92bc-9732-44a7-a3d4-e344692f0ba9&shtk=QXJyaWEgMTAgU29DIE1vZHVsZSB8IGlXYXZlIFN5c3RlbXM%3D&shdk=Rm91bmQgb24gQmluZyBmcm9tIHd3dy5pd2F2ZXN5c3RlbXMuY29t&shhk=Bhcqqu4SNCm834fZz5Xeyhm0VhY9eay%2FBaBUrlUSXlE%3D&form=EX0023&shth=OSH.ATEw3MIBQMp9HBp5IvZMdw)

# Overview
* Arria 10 SoC System on Module is based on the Arria 10 SX family device with F34 package. The module is equipped with 32-bit DDR4 memory support for HPS with optional ECC and 64-bit DDR4 support for FPGA. All the IOs and high speed transceiver blocks will be available on the SOM board to board connector
* The specifications of Arria 10 SOC FPGA System On Module (SOM) are given below:
SoC: Arria10 SoC
Dual Core, ARM Cortex - A9 CPU @ 1.5GHz
SX270 (10AS027) FPGA Fabric
35mm x 35mm F34 Package

## Useful Links
* [Full Schematic](<https://github.com/ConnerZimmerman/SkeletonWebsite-/blob/master/IW-PRFXR-Schematic-CS-01-R1.0-REL0.13.pdf>)
* [Arria10 Hardware Guide](<https://github.com/ConnerZimmerman/SkeletonWebsite-/blob/master/Arria10_HardwareUserGuide.pdf>)
* [Arria10 Software Guide](<https://github.com/ConnerZimmerman/SkeletonWebsite-/blob/master/Arria10_Linux4.9.78-SoftwareUserGuide.pdf>)
## Memory:
* 1GB DDR4 with optional ECC for HPS
* 1GB SLC NAND Flash for HPS
* Optional 64-bit DDR4 for FPGA*
* QSPI Flash for FPGA (Optional)
## Communication:
* 10/100/100 Ethernet PHY For HPS
* USB2.0 transceiver for HPS UTMI
* _240 Pin Board to Board Connector:_
* _Arria10 SoC HPS IO interfaces:_
* Gigabit Ethernet x 1 Port
* USB 2.0 OTG x 1 Port
* SD (4bit) x 1 Port
* SPI x 1 Port, I2C x 1 Port
* Full Function UART x 1 Port
* Console UART, GPIOs – 4 Nos
* Arria10 SoC FPGA IO interfaces:
* 24 high-speed transceivers
* 76LVDS/152SE FPGA IOs
* 8LVDS/8SE General purpose clock outputs
* 7LVDS/7SE General purpose clock inputs
## Headers: 
* HPS/FPGA JTAG, FPGA AS headers
## Power Supply:
* 5V through SOM B2B connectors
## Temperature support:
* -40°C to +85°C Industrial
## OS Support:
* Linux 4.1.22
## Form Factor:
* 95mm x 75mm
* _Note *: 64-bit FPGA DDR4 support available only for SX480/GX480 or higher devices_

# Block Diagram 
![](https://github.com/ConnerZimmerman/practice/blob/master/Block%20diagram%20for%20Arria%2010.png)