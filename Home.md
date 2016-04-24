# RetroPie Tutorial

This tutorial explains how to create a retro gaming emulator on the Raspberry Pi 1. 

### What you will need

1. Raspberry Pi 1
2. MicroSD Card
3. MicroSD Card Adapter
4. HDMI Cable
5. 5V 2A Power Supply 
6. Monitor
7. XBOX 360 Controller (any USB controller should work)
8. USB Keyboard
9. USB Flash Drive

## Setting Up the SD Card

Visit [PetRockBlock's RetroPie Project](http://blog.petrockblock.com/retropie/) and download the SD image for the Raspberry Pi 1. This file runs the Retropie image without needing to download the Raspbian operating system beforehand. 

Extract the downloaded file. 

Visit the [SD Association website](https://www.sdcard.org/downloads/formatter_4/index.html) and download the SD Card Formatter. Format the SD card using this program. Make sure you set "FORMAT SIZE ADJUSTMENT" to ON in the Options menu. The entire SD card should be formatted to FAT32 (you will see an alert at the end confirming if it has been formatted this way).

Flash the .img file you downloaded onto the SD card. Since I used Windows, I used the program [Win32 Disk Imager](https://sourceforge.net/projects/win32diskimager/).

Once that is complete, your SD card has been successfully set up. 

## Setting Up the Raspberry Pi

First, insert your SD card and adapter into the Raspberry Pi. Connect the XBOX controller, keyboard and monitor to the Raspberry Pi. 

Once you have connected everything else, you can connect the Raspberry Pi to the power supply and begin initialization. 

The Raspberry Pi will run the .img file, beginning with Raspbian and once complete, running Emulation Station.

## Configuring the Controller

Once Emulation Station has launched, you will be prompted to define your controls. Hold any button on your controller to allow Emulation Station to detect the controller. 

You will now see a list of buttons. Press the corresponding keys on your controller to set the controls as you go down the list. To skip a button in the list, hold down a used button on your controller. 

Once you reach the end of the page, you can use the "A" button to confirm your configurations.

## Emulation Station

Now that your controller is set up, you will be taken to the Emulation Station. Here is where all your emulators will be listed and where you will be able to access your configurations. 

To edit your RetroPie settings, navigate to the RetroPie icon. Select it by pressing "A". The list displays all relative RetroPie configurations. Here you can set up Wifi, audio and many other configurations. You can browse through the list and make your desired changes by typing them in with your keyboard. 

The File Manager option allows the user to access additional files from the SD card or USB drive on the Raspberry Pi. This will be helpful when setting up emulators that require BIOS.

## Setting Up the USB Drive

Plug the USB stick into your computer. Create a folder on the USB drive called "retropie".

Plug the USB drive into the Raspberry Pi. Wait for the Pi to stop blinking.

Remove the USB drive and plug it back into your computer.

Disconnect the Raspberry Pi from the power source. 

## Transferring ROMs

Download your desired ROMs. [Check this list](https://github.com/retropie/retropie-setup/wiki/Supported-Systems) to make sure you download ROMs with compatible extensions for the RetroPie.

Once you have re-plugged your USB stick into your computer, you will see that the Pi created more folders on the drive. 

Navigate to the retropie/roms folder and find the system you wish to emulate. Open the folder and drag and drop your ROMs here.

Remove your USB stick from your computer and plug it back into your Raspberry Pi. Reconnect the Raspberry Pi to the power source to reboot.

## Running the Emulators

When the Raspberry Pi reboots, you will see your emulators in the Emulation Station. Select your system and you will be taken to a list of your downloaded ROMs. 

Select the game you wish to run and play.