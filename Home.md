### LightServer Introduction

#What is LightServer?

LightServer is a Wifi enabled embedded device which controls RGB Intelligent lighting in various ways. You can control the lights via iOS Apps or via a webpages that are on the device.

The quickest way to understand what LightServer does, is to view the demos on the Vimeo - https://vimeo.com/album/3015956 

# iOS Apps

I have developed a number of iOS Apps which make controlling the lights super simple. These are being sold on the App Store for a minimal cost. The Apps include about months of hard works, so I hope you understand the need to include a small price. If you do not have an iOS device, or if you do not wish to purchase the iOS Apps, you can still control the lights via any web browser. Though some features, for example music synchronization are only possible via the iOS Apps. 

LightKit is the main app, which has many features which are listed below. There is also LightTunes, which is a dedicated music synchronization app and LightDrum, which is an interactive Light and Drum App.
What makes LightServer special is the Apps, which include 1000s of hours of coding to build Apps that make controlling RGB lights simple. 

#LightKit Feature Lists

**Home:**
•	Scenes: Save 6 lighting scenes, which can be instantly recalled when desired. Set the right lighting atmosphere for the moment, mood lighting to rave party.

•	Lights: Connect as many lights as you wish, you can control in a group or individually.

•	Random: Quickly create scenes by using the random colors and effect feature.

•	Store: Have a specific scene load when you re-power the device.

•	Add: Simply add a new set of lights to your Wi-Fi network, with a one step process.

**Color Wheel:**
•	Selection: Select the exact color you want, and run a lighting effect on the color.

•	Banks: Bank A for subtle mood lighting effects, bank B for party lighting effects.

•	Control: Adjust the speed, brightness and direction of the effect.

**Candy Cane:**
•	Selection: Select up to 5 colors and have different lighting effects run on these colors.

•	Banks: Bank A for subtle mood lighting effects, bank B for party lighting effects.

•	Control: Change speed, direction and brightness of the selected effect.

**Music & Microphone:**
•	Music: Use music in your music library to create lighting effects. 

•	Microphone: Use your devices microphone to create lighting effects.

•	Effects: There are 32 different effects, located in 4 banks. 

•	Auto-Sound Levelling: For best result with various volumes, use auto-sound leveling.

•	Auto-Rotate: Automatically rotate through different lighting effects at a set time interval.

**Photo Scan:**
•	Photo Library: Use photos in your photo library to change the colors of your lights.

**Tilt Adjust:**
•	Accelerometer: Use the devices accelerometer to change the light's color.

**Sports Teams:**
•	Color Database: Select your favourite sports team from our color database and then run lighting effects from its colors.

•	Banks: Bank A for subtle mood lighting effects, bank B for party lighting effects.

•	Control: Change the speed, brightness or direction of the lighting effect.

**Events and Nations:** 
•	Color Database: Select an event or nation and have its colors displayed, these colors can then be effected in various ways.

•	Banks: Bank A for subtle mood lighting effects, bank B for party lighting effects.

•	Control: Change the speed, brightness and direction of the lighting effect.

**Effects:**
•	16 Random Color Effects: Randomly create colors to be used in effects, press again to generate new colors.

•	4 Multi Color Effects: These effects will use many different colors.

•	2 Set Color Effects: Rainbow and Color Wheel.

•	Control: Adjust the speed, brightness and direction of the lighting effects

# Software and Hardware Prerequisites

### Software Required 
1)	LightServer Application Binary  – Github location

2)	LightServer Web Pages (Only required if you want to control LightServer via a web browser) – Github location

3)	Texas Instruments Uniflash for TI Microcontrollers (MCU) and Sitara Processors - http://www.ti.com/tool/uniflash 

4)	Texas Instruments UniFlash for the CC3100/CC3200 – http://processors.wiki.ti.com/index.php/CCS_UniFlash_-_CC3100/CC3200_Edition 

5)	Texas Instruments CC3100/CC3200 Firmware Service Packs - http://www.ti.com/tool/cc3100sdk 

### iOS Control Software
Here are links to the currently published Apps on the iOS App Store.
1)	LightKit – https://itunes.apple.com/us/app/lightkit-rgb/id914825400?mt=8 

2)	LightDrum – https://itunes.apple.com/us/app/lightdrum/id915624484?mt=8 

3)	LightTunes – https://itunes.apple.com/us/app/lighttunes/id915369275?mt=8 

If you do not have an iOS device, you can control via the LightServer with any web browser by loading LightServer’s internal webpages. Features are limited, but you can still do many things such as select the colors you want, select effects etc.

### Software Required for Development
If you would like to get involved in development, the source code to LightServer has been open sourced and placed in GitHub – Link to source code on Github

You will also need some tools and resources.

1)	Code Composure Studio v6 – http://www.ti.com/tool/ccstudio 

2)	CC3100 SDK (Software Development Kit) - http://www.ti.com/tool/cc3100sdk 

### Hardware Items Required

1)	Texas Instruments Tiva C LaunchPad – https://store.ti.com/Tiva-C-LaunchPad.aspx 

2)	Texas Instruments SimpleLink Wi-Fi CC3100 BoosterPack and Advanced Emulation BoosterPack - https://store.ti.com/cc3100boost-cc31xxemuboost.aspx

3)	LightServer BoosterPack  - Github location for eagle

4)	LightServer BoosterPack BOM items – Githib location for BOM

5)	RGB Lights (WS8212b). Recommend the NeoPixels - https://www.adafruit.com/category/168

6)	3-Pin JST SM Plug + Receptacle Cable - https://www.adafruit.com/products/1663 

7)	Female DC Power Adapter (2.1mm jack to screw terminal block) - https://www.adafruit.com/products/368 

8)	5v Power Supply (+ center). We recommend the following for many lights - https://www.adafruit.com/products/658 


# Installation Steps

### Assemble LightServer BoosterPack


### Install LightServer Application Firmware


### Install LightServer Web Pages 
This is only required if you want to control LightServer via any web browser. 

### Assemble LightServer and Lights

### Installing Apps

### Adding LightServer to Wifi Network Using SmartConfig
If you wish to add LightServer to your home Wifi network, this can be accomplished simply from within LightKit. 


### Connecting Directly to LightServer
If you do not have a Wifi network available, or if you just prefer to. You can connect to LightServer directly, by placing LightServer into AccessPoint mode. Please see the steps below.

1)	Hold down button SW2 button on the Tiva C LaunchPad when you connect the power

2)	The light will now be XXXXXXX

3)	Use any device to connect to the Wifi Access Point you will now see, it will be called LIghtServerAP. You can do this via a computer or mobile device.

4)	You can now control the Lights via the Apps or a web browser (if you included the internal webpages)
Adding LightServer to Wifi Network Using Access Point Mode





