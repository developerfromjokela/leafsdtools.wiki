### Prepare LeafSDTools and use test mode pin
You can boot into LeafSDTools with missing, broken or invalid MAP SD Card by connecting TEST MODE B0 (K23) and forcing the unit into upgrade mode.

Prepare LeafSDTools SD card normally ([1.1 of this wiki guide](https://github.com/developerfromjokela/leafsdtools/wiki/Maintenance-&-Cloning-of-Map-SD-Card#1-prerequisites)) and insert it to the map slot B. Remove any SD cards in map slot B if present.
At this point it won't work, no point to try powering on navi.

K23 is a blank spot in the wiring harness. We need to prepare a small wire to make contact with the pin.

Connector diagram:
![Wiring Diagram of QY7XXX Vehicle interface connector](https://github.com/user-attachments/assets/a83226a8-96f1-40b5-8fa4-1aed9aede23d)

Highlighted spot for a wire:
<img alt="K23 highlighted on connector" src="https://github.com/user-attachments/assets/b976f69a-4b43-4fad-ac1d-834c38830b0f" />

### Making the wire

Any wire, preferably thin signal cable can be used as a wire. Strip roughly 17 mm of the wire and twist it. 

<img alt="Stripped wire length" src="https://github.com/user-attachments/assets/0160ac99-dd1c-4286-a4d6-e4d64ed4984e" />

Insert the wire to the connector (aim the bare wire to the top, a tiny hole is located on the top portion.) and push it until you see the wire like this:

<img alt="Wire coming out of the connector front" src="https://github.com/user-attachments/assets/b9fe8d62-e8f5-403a-9e41-86c34ce709a6" />


You can try holding the wire in place or you could wrap the wire with electrical tape for tight fitment.

### Connecting the wire and booting

The wire needs to be connected to ground, simplest way is to just touch the chassis of navi unit. Then proceed to turn on the navi. If successful, LeafSDTools will boot and you can release the cable. 

From here you can lock your new replacement/clone SD, re-lock original MAP SD, disable SECURE screen using Disable Immo function, etc.
Some stock SD images are available [here](https://files.viaaq.eu/sd-images/).

