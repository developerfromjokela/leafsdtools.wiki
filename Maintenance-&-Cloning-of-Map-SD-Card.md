Maintaining Map SD card is important and necessary with age. SD cards have limited cycles of Read&Write, and after 10 years it is recommended to make a clone with fresh SD card. In this guide will be documented the process of making a clone of your SD with LeafSDTools.

---
Table of contents:
* [1 Prerequisites](#1-prerequisites)
  * [1.1 Flashing LeafSDTools to SD](#11-flashing-leafsdtools)
* [2 Entering software update mode](#2-entering-software-update-mode)
  * [2.1 Starting LeafSDTools](#21-starting-leafsdtools)
* [3 Unlocking the SD](#3-unlocking-the-sd)
* [4 Making a backup image](#4-making-a-backup-image)
* [5 Restoring backup image on new SD](#5-restoring-backup-image-on-new-sd)
* [6 Re-locking the SD](#6-re-locking-the-cards)
* [7 Exiting update mode](#7-exiting-update-mode)
---

## 1. Prerequisites
This guide covers CARWINGS navigation units with two SD Card slots, this guide is not compatible with newer NissanConnect navigation units. Separate guide will be posted later.

If your SD card is not functioning or missing, please follow this guide: [Booting LeafSDTools without working SD Card](https://github.com/developerfromjokela/leafsdtools/wiki/Booting-LeafSDTools-without-working-SD-card-(test-mode-pin,-QY7XXX))

### 1.1. Flashing LeafSDTools
> To get original SD card unlocked, you will need a SD card for running the tool with minimum capacity of 1 GB. It will be necessary only for running the utility and doesn't need to be left in the car.

> It is also recommended to backup the card and use a spare SD card as new Map SD-card, while keeping the original safe as a backup. For new Map SD, it is highly recommended to choose a reputable brand, like Lexar, Verbatim and some of Kingston models. If available, preferably full-size SD Card without microSD conversion. Performance issues with lower quality cards can occur in extreme heat or cold.

1. Use disk image writer utility like [LeafSDTools Companion](https://github.com/developerfromjokela/leafsdtools_companion/), Rufus, balenaEtcher, Win32DiskImager, etc. For ease of use and compatibility, balenaEtcher is way to go with support on Windows, Linux and macOS.
2. Download latest image from [here](https://github.com/developerfromjokela/leafsdtools/releases/latest).
3. Uncompress the archive and select .img file from archive as disk image to be flashed.
4. Once flashed on to the SD card, no further steps are required.

## 2. Entering software update mode

To enter software update mode, follow the steps:

1. Start your car. With the navigator fully booted, enter the map view by pressing button MAP
2. Turn off audio by pressing small, black power button under volume rocker, on the left button panel. This button will be referred as media on/off.
3. In quick succession, press three times "MAP" button, then press media on/off button two times and finally press "MAP" button once again. If successful, you will see this screen:   
![Diagnostic menu](https://opencarwings.viaaq.eu/static/img2.jpeg)
4. Continue by pressing `Confirmation/Adjustment` and scroll down to option `Software Update`:
![Software Update](https://opencarwings.viaaq.eu/static/img3.jpeg)
5. Confirm dialog shown below and wait for head unit to reboot to update mode:
![Dialog](https://opencarwings.viaaq.eu/static/img4.jpeg)

### 2.1. Starting LeafSDTools
![Update](https://opencarwings.viaaq.eu/static/img5.jpg)
Once presented with following screen, turn off the head unit and remove SD slot B, also labeled as MAP. Insert SD card with LeafSDTools flashed onto it to slot B and turn on the unit. 

If everything is done correctly, you should see a blue screen with Leaf SD Tools written on top left corner. This is the interface of LeafSDTools.

## 3. Unlocking the SD
Start the unlock process by clicking `SD unlock` button and clicking once anywhere on the screen to continue with the process.
![LeafSDTools](https://github.com/user-attachments/assets/5e23c2c1-0e6e-4af6-a6d6-8c95d4df9647)

When prompted to insert your original Map SD into slot A, tilt the screen and insert to slot A. Tilt back and click anywhere on the screen to run the unlock process on the SD. 

## 4. Making a backup image

After successful unlock, the SD card will be recognised by a computer. Map files are visible in file manager, but SD card has hidden system partitions that need to be backed up. To make a full backup image, use program [ImageUSB from osforensics](https://www.osforensics.com/tools/write-usb-images.html) for Windows. 

**For Linux and Mac, use DD command `sudo dd if=<sd device> of=myfilename.img bs=10M status=progress`**

![ImageUSB](https://www.osforensics.com/img/imageusb-screenshot.png)

In the program: 
1. Select your SD card reader with original Nissan SD
2. Select "Create image from USB drive"
3. Choose your desired output file location
4. Press button Create. 

Once finished, you now have full image backup of your Map SD.  

## 5. Restoring backup image on new SD

Restoring a backup image is reversal of step 4.   
![ImageUSB](https://www.osforensics.com/img/imageusb-screenshot.png)


**For Linux and Mac, use DD command `sudo dd if=myfilename.img of=<sd device> bs=10M status=progress`**

1. Select your SD card reader with new Map SD card (not the original!)
2. Choose "Write image to USB Drive"
3. Pick your backup file
4. Press Write

After successful write, you may proceed to update the maps with latest available data, by following this guide: [Updating Map Data](https://github.com/developerfromjokela/leafsdtools/wiki/Updating-Map-Data#downloading-latest-maps).
Follow to step 6 to re-lock both SD cards, after which they become usable on the navi unit.

## 6. Re-locking the cards
This step needs to be done with both SD cards, your new Map SD and original Nissan SD! So follow this step two times, with both SD cards.

Start the locking process by clicking `SD lock` button and clicking once anywhere on the screen to continue with the process.
![LeafSDTools](https://github.com/user-attachments/assets/5e23c2c1-0e6e-4af6-a6d6-8c95d4df9647)

When prompted to insert the SD into slot A, tilt the screen and insert to slot A. Tilt back and click anywhere on the screen to run the lock process on the SD. After successful lock process, remove the SD from Slot A.

## 7. Exiting update mode

When all SD cards are locked and you're ready to quit the update mode, turn off the car. Remove LeafSDTools SD card from MAP slot B and insert your new Map SD card into slot B. 

Start the car and you will be prompted again with this dialog, click Yes and you will be rebooted back to normal operation mode:
![Dialog](https://opencarwings.viaaq.eu/static/img20.jpg)
