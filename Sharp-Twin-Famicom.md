# Functionality
[[https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Twins/functionality.jpg|width=800px]]

This mod, at its full configuration, allows you to toggle the role of the controllers connected to the side expansion port on the Twin Famicom.

- Toggling to the left will merge the inputs into the internal controller lines
  - This fixes compatibility issues with [certain games](https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/wiki#significant-titles-affected).
- Toggling to the right will revert the console back to its stock state.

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

- EG2208 Toggle Switch, DPDT - [Link](https://github.com/jeffqchen/JeffParts/tree/main/Switches/EG2208%20Toggle%20Switch/info.md) (Only needed for FULL configuration)

- [2x] SN74AHCT1G08DBVR SMD AND Gate, SOT-23-5 - [Link](https://github.com/jeffqchen/JeffParts/blob/main/Components/SN74AHCT1G08DBVR%20Single%20AND%20Gate/info.md) (For U1 & U2 in Full and Merge configurations)

- SMD Resistors, Imperial 0603 size
  - R1 - R4: 220 Ohm
  - R5 - R8: 10K Ohm

- 2.54mm-Pitched Pin Header, Straight - [Link](https://github.com/jeffqchen/JeffParts/blob/main/Connectors/Pin%20Header/2.54mm%20Pitch/Male%20Straight/info.md)

- 2.54mm-Pitched Pin Header, Right Angle (Optional)  - [Link](https://github.com/jeffqchen/JeffParts/blob/main/Connectors/Pin%20Header/2.54mm%20Pitch/Male%20Right-Angle/info.md)

------

# Alternative Configurations

[[https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Twins/main_PCB.png|width=600px]]

## MERGE

In this configuration, the expansion port controller inputs will be permanently merged into the internal controller signals.

The internal controllers will work along side the external ones.

Unnecessary parts:
- Switch board
- DPDT toggle switch
- R7, R8

Close the two sets of jumper pads in the MERGE box on the PCB.

## REPLACE

In this configuration, the expansion port controller inputs will be permanently wired into the internal controller signals.

The internal controllers will NOT function anymore in this configuration.

Unnecessary parts:
- Switch board
- DPDT toggle switch
- U1, U2, R7, R8

Close the two sets of jumper pads in the REPLACE box on the PCB.

------

# Preparing the Motherboard

De-solder, remove and discard resistor R140, R139, R142, R143 as indicated in the photo. Clean up the vias as much as possible.

[[https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Twins/prepare_motherboard.jpg]]

## Board Rev DUNTK5630DE Quirk

This board rev wired the P2D0 line directly up to pin 4 of IC102, then sent it to the pull-up resistor and DA-15 port. This is different from the old rev DUNTK4786DE and will interfere with the mod.

We need to first sever the connection between pin 3 of internal port B and pin 4 of IC102. To make things worse, there are two variants of DUNTK5630DE, and the location to cut are slightly different.

The line to cut is on the bottom of the motherboard, near the marking of R140. Pay attention and use the correct picture as your reference.

Seemingly Older Variant:

<img width="800" src="https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/assets/25773768/28d8a7aa-cd1e-436e-99eb-3ab44e793a5b">

Seemingly Newer Variant:

<img width="800" src="https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/assets/25773768/a30f4bb8-9e50-456e-92ae-65daa51ff362">

**After installing the mod**, solder a bodge wire from pin 3 of internal port B to the indicated via on R142. This is universal.

*Do NOT heat up the controller port pin for too long. They are quite weak and might get damaged.*

<img width="438" src="https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/assets/25773768/a30e2580-08cf-43dd-86b2-29806707e35d">


------

# Prepare The Mod PCBs

Clean up the outline of the ordered PCB with a file.

[[https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Twins/prepare_pcb.jpg|width=400px]]

## Assemble The Two PCBs
**For Full Configuration Only**

The main and the switch PCB can be connected by soldering all six sets of castellated vias.

[[https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Twins/PCB_solder.jpg|width=400px]]

### Alternative Method

You can produce a much stronger connection with the help of some right-angle header pins.

First, prepare two sets of 3-pin right-angled pin headers, with the middle one trimmed off, as shown:

[[https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Twins/optional_pin_01.jpg|width=500px]]

Lay the two PCBs together, insert the pins so they hold down the PCBs together in their final position.

Solder down the middle pins on each side.

[[https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Twins/optional_pin_02.jpg|width=500px]]

Remove the pin headers, then cut the metal pins loose from the plastic holder.

[[https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Twins/optional_pin_03.jpg|width=500px]]

Drop each individual metal pins into each of the four vias and solder them in place.

[[https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Twins/optional_pin_04.jpg|width=500px]]

Flip over the PCB assembly and trim the protruding pins flush to the board.

[[https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Twins/optional_pin_05.jpg|width=500px]]

## Populate Components

Solder on the SMD components. Use this project as your soldering practice and have some fun.

Note the DPDT switch is mounted upside-down.

[[https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Twins/populate_01.jpg|width=300px]]
[[https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Twins/populate_02.jpg|width=300px]]

[[https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Twins/populate_03.jpg|width=600px]]

------

# Installation

Prepare four sets of straight pin headers as shown below:

[[https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Twins/install_01.jpg|width=600px]]

Place the pin headers into place as shown in the photo.

[[https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Twins/install_02.jpg|width=400px]]
[[https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Twins/install_03.jpg|width=400px]]

Drop the populated PCB assembly into place, with the pins coming through the vias. Then solder everything down while applying pressure to make sure the entire PCB is as low as possible.

Trim the protruding pins on the top side.

Connect power to the PCB assembly. *You can use any Vcc or GND you find convenient.*
- Connect Vcc to pin 16 on TC40H368P.
- Connect GND to pin 12 on LHS2160-12.

[[https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Twins/install_04.jpg|width=600px]]

Note the casing of the upside-down toggle switch is actually touching the mainboard of the Famicom.
[[https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Twins/install_05.jpg|width=600px]]

------

# Misc

[[https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Twins/misc.jpg|width=600px]]

If in the future you needed to tap into the controller data lines (e.g. IGR, palette switching for NESRGB), please use these two points for controller data instead.