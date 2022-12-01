# Functionality
[[https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Twins/functionality.jpg|width=600px]]

This mod, at its full configuration, allows you to toggle the role of the controllers connected to the side expansion port on the Twin Famicom.

- Toggling to the left will merge the inputs into the internal controller lines, eliminating compatibility issues with certain games.
- Toggling to the right will revert the console back to its stock stage.

*Other simpler configurations are also available and listed below.*

## Operation

Power down the console first.

Press the cassette eject button all the way down to reveal the switch stem.

Toggle the switch with a flat and thin tool
  - The lateral travel of the switch stem is only 2mm. Over-doing it will damage the switch.

------

# Parts
- PCB
  - [Main PCB](https://oshpark.com/projects/wDw3YZYy)
  - [Switch PCB](https://oshpark.com/projects/oGLUxDYX) (Only needed for FULL configuration)

- EG2208 Toggle Switch, DPDT - [Link](https://github.com/jeffqchen/JeffParts/tree/main/Switches/EG2208%20Toggle%20Switch/info.md)

- [2x] SN74AHCT1G08DBVR SMD AND Gate, SOT-23-5 - [Link](https://github.com/jeffqchen/JeffParts/blob/main/Components/SN74AHCT1G08DBVR%20Single%20AND%20Gate/info.md) (For U1 & U2 in Full and Merge configurations)

- SMD Resistors, Imperial 0603 size
  - R1 - R4: 220 Ohm
  - R5 - R8: 10K Ohm

- 2.54mm-Pitched Pin Header, Right Angle  - [Link](https://github.com/jeffqchen/JeffParts/blob/main/Connectors/Pin%20Header/2.54mm%20Pitch/Male%20Right-Angle/info.md)

- 2.54mm-Pitched Pin Header, Straight - [Link](https://github.com/jeffqchen/JeffParts/blob/main/Connectors/Pin%20Header/2.54mm%20Pitch/Male%20Straight/info.md)

------

# Preparing the Motherboard

De-solder, remove and discard resistor R142, R143, R140, R139 as indicated in the photo. Clean up the vias as much as possible.

[[https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Twins/prepare_motherboard.jpg]]

------

# Prepare The Mod PCBs

Clean up the outline of the ordered PCB with a file.

[[https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Twins/prepare_pcb.jpg|width=400px]]

## Assemble The Two PCBs
## Populate Components

------

# Installation