# Functionality

<img src="https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Famicom/GPM/functionality.jpg" width=800>

- External 1P and 2P can be switched between internal and external separately.
- Original internal controllers can be preserved and work along side the expansion controllers simultaneously.
- Zapper will still work regardless of the switching.

-----
# Parts

- PCB
  - DA-15 Board - [Link](https://oshpark.com/projects/hTcfULga)
  - Internal Controller Board - [Link](https://oshpark.com/projects/1shnBFIh)

- [2x] SS12SDP2 Slide switch, SPDT, 2.54mm Pitched, Through Hole - [Link](https://github.com/jeffqchen/JeffParts/blob/main/Switches/SS12SDP2%20SPDT%20Switch/info.md) (or any SPDT slide switch in similar dimensions)
- [2x] SN74AHCT1G08DBVR SMD AND Gate, SOT-23-5 - [Link](https://github.com/jeffqchen/JeffParts/blob/main/Components/SN74AHCT1G08DBVR%20Single%20AND%20Gate/info.md)
- [2x] 330pF SMD Capacitors, Imperial 0603 or 0805 size
- [4x] 10K SMD Resistors, Imperial 0603 or 0805 size

-----
# Preparing The Famicom Motherboard

## Straighten Through Hole Component Pins

There are a few areas with bent protruding pins that will interfere with our PCBs during installation. They must be straightened out first. Here they are marked out:
<img src="https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Famicom/GPM/straightenpins_01.jpg" width=800>

To easily manipulate these pins, put a syringe needle over the bent pin, heat it up, then bend them in the way you want. I find this method to be quite reliable.

<img src="https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Famicom/GPM/straightenpins_02.jpg" width=400>
<img src="https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Famicom/GPM/straightenpins_03.jpg" width=400>

## Cut Traces

There are two traces that need to be cut. They are connected to pin 3 and 6 on the pull-up resistor array RM1, counted from right to left.

<img src="https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Famicom/GPM/cuttrace.jpg" width=800>

*If you are planning to stop using the internal controllers altogether, you can skip the trace cutting and move on.*

## Drill Out Traces

There are three traces that need to be cut, but they are hidden under the top layer of the PCB, and have to be drilled out instead.

The following picture shows the pins that we wish to break continuity between them, and the approximate location of the drilling.

<img src="https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Famicom/GPM/drill_01_intention.jpg" width=800>

I have designed a [3D-printed jig](https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/3D%20Print/Famicom/GPM/Drilling%20Jig.stl) to help with this task. As shown, this jig has multiple purposes. Please make good use of them.

<img src="https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Famicom/GPM/jig.jpg" width=800>

The drill bit size we are going to use will be 1/16 inch (1.59mm).

First, make use of the drill bit length guide to fit the drill bit so only the desired length of the bit is exposed (or if your chuck is too shallow, at least mark the target depth with a piece of tape or marker pen).

Then, undo the screw near the DA-15 port. Lay the jig over the work area, make sure it's lying flush to the motherboard with no gap, and then secure the jig with the screw. The jig should be snug and NOT moving.

Start drilling straight into the two holes indicated on the jig. Make sure you let the drill and the bit do the work.

<u>**DO NOT try to push the bit through while drilling, as this will cause damage to the motherboard in unwanted ways, lift certain traces and ground planes against your favor.**</u>

<img src="https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Famicom/GPM/drill_02_withjig.jpg" width=800>

After drilling, undo the screw again and remove the jig.

<img src="https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Famicom/GPM/drill_03_afterwards.jpg" width=800>

*Positions of drilled holes have been improved and revised after this photo was taken, so please don't use this photo as a reference.*

Test continuity between the indicated pin pairs and make sure there is none. None of these pairs should have continuity to any adjacent pins as well.

<img src="https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Famicom/GPM/drill_01_intention.jpg" width=800>

Also test all the involved pins against GND to make sure there is no continuity or any resistance. It should be an open line on each of them.

*If in any case, there is continuity or resistance from any of the involved pins to ground, that means the traces to such pin is touching nearby ground planes (likely P1D1 or P2D1). You need to carefully inspect the board on both sides. Remove the DA-15 port if necessary, as there is a big ground plane right under the DA-15 port.*

*There are replacement DA-15 ports being sold on AliExpress so there is no need to worry if you ruined it during removal, though try and not let happen if possible.*

And preparation is concluded.

-----
# Populate The PCBs

## DA-15 PCB
Fit the sliding switch into the slot inside the 3D-printed jig, push it all the way in. Then, with a side cutter, trim the protruding legs flush to the surface of the jig. This is to make sure these legs won't be protruding from the under side of the PCB.

<img src="https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Famicom/GPM/trim_01.jpg" width=400><img src="https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Famicom/GPM/trim_02.jpg" width=400>

Then, fit the switches onto the PCB, and solder them in thoroughly. Clean up the excessive solder from joints with your iron so they are as flat as possible.

<img src="https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Famicom/GPM/da15_populate.jpg" width=400>

Lastly, isolate the area indicated on the underside of the DA-15 PCB with a piece of tape

<img src="https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Famicom/GPM/da15_isolate.jpg" width=400>

*If you wish to make the modification permanent and save a few bucks on the switches, leave the board unpopulated and close the indicated jumpers instead.*

## Internal Controller PCB
Populate the PCB with the aforementioned components, according to the silkscreen. Plain and simple.

<img src="https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Famicom/GPM/internalpcb_populate.jpg" width=800>

*If you are planning to stop using the internal controllers altogether, leave the board unpopulated and instead bridge the indicated pin pairs in red. I'm not 100% sure about the implication of bridging the green pair, so if things become unresponsive, unbridge those as a start. (Picture made small since this is a hack)*

<img src="https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Famicom/GPM/internalpcb_hack.jpg" width=200>

# Installing The PCBs

## DA-15 PCB

Lay the PCB over the area and try to fit it in. If any corner feels it's being raised by something under it, check the near by pins for excessive solder, and suck it up with some solder wick.

After the PCB is relatively sitting flat to the motherboard as close as possible, try closing the under lid of the console and check for fitment. Both of the switch "handles" should stick out of the slits and be almost flush to the underside of the shell.

<img src="https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Famicom/GPM/dryfit_01.jpg" width=400>
<img src="https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Famicom/GPM/dryfit_02.jpg" width=400>

If everything checks out, solder in the board as indicated below. I strongly suggest checking whether the board remains flat after soldering the first and 2nd point, and make adjustments accordingly before it's too late.

<img src="https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Famicom/GPM/da15_solder_in.jpg" width=400>

## Internal Controller PCB

Lay the PCB over the internal controller pins and see if the board goes down properly. Straighten pins if any of them is preventing the PCB from going down flat. Suck up excessive solder if necessary.

Then, fill in the round through holes with solder. Make sure enough solder goes down and touches the pins. You can verify connectivity with the contacts in the connector on the other side of the board to make sure.

# Finalizing

<img src="https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Famicom/GPM/finish.jpg" width=800>

Connect the 3 pairs of pins between and DA-15 board and the internal controller board. The easiest way is to use 3 positions of 2.54mm-pitched straight pin headers. Just remember to trim them so they don't touch anything near by.

Then, solder wires from the big pads marked 3 and 6 in the center part of the internal controller board to pin 3 and 6 of RM1 directly above them.

(*if you went with the no-internal-controller hacky configuration, you don't need to solder these wires*)

This concludes the installation.

-----
# Notes

## Case Not Completely Closing
After putting the machine back together, you might noticed that the case doesn't close nicely around the DA-15 port. This is caused by the lower corners of the SPDT switches slightly pushing up against the bottom shell.

<img src="https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Famicom/GPM/case_crack_01.jpg" width=400>

You might be able to fix that by filing down said corners by a little bit. Just make sure you don't file off too much and ruin those switches.

<img src="https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Famicom/GPM/case_crack_02.jpg" width=400>

Not over-tightening the shell screws will also help in such cases.

## Pads On The Internal Controller PCB

There are two sets of SMD pads on the top of this PCB. They are output pads so you can connect them to mods such as NESRGB palette switching or IGR. Pin definitions are written on the silkscreen for your convenience.