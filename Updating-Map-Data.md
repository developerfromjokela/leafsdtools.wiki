**NOTE: Before proceeding with updates, please check if newer map data for your map region is available [here](https://files.viaaq.eu/maps/).**     
Current map year is visible in navigation system by clicking "MENU" button, then Information.

# Prerequisites

To update map data files, the SD needs to be unlocked. If you haven't done so, please follow steps 1-3 of [this guide](https://github.com/developerfromjokela/leafsdtools/wiki/Maintenance-&-Cloning-of-Map-SD-Card). 

It is also highly recommended to make map updates on new Map SD, not with original Nissan Map SD. Keep the original as backup, in case of any problems.

## Downloading latest maps

Download latest map data archive from [https://files.viaaq.eu/maps/](https://files.viaaq.eu/maps/) for your region.

Extract the archive on your computer.

>  **WARNING!** $\color{Red}{\textsf{Mismatching regions (example: US -> EU, JP -> US, JP -> EU) has not been tested, most likely it won't work. Try at your own risk!}}$

## Copying the files
![Directory structure](https://github.com/user-attachments/assets/072959ce-8e51-453e-8dd0-6df9cafd5410)

Above you see directory structure of map data.

Start by deleting all folders **EXCEPT VER_INFO**. Leave the folder intact.

When all data is deleted, copy all new files from extracted archive, **EXCEPT VER_INFO**.

## Re-locking the SD

If you came to this guide from [Maintenance & Cloning of Map SD Card, Step 5](https://github.com/developerfromjokela/leafsdtools/wiki/Maintenance-&-Cloning-of-Map-SD-Card#5-restoring-backup-image-on-new-sd), please continue from [Step 6](https://github.com/developerfromjokela/leafsdtools/wiki/Maintenance-&-Cloning-of-Map-SD-Card#6-re-locking-the-cards) and lock both original and new Map SD.

In other case, lock your Map SD to which you copied new Map Data.

