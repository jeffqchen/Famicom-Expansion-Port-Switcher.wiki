# Parts

- PCB
  - DA-15 Board
  - Internal Controller Board

- [2x] SS12SDP2 Slide switch, SPDT, Through Hole (or any SPDT slide switch in similar dimensions)
- [2x] SN74AHCT1G08DBVR SMD AND Gate, SOT-23-5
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

There are two traces that need to be cut. They are pin 3 and 6 on the pull-up resistor array RM1, counted from right to left.
<img src="https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Famicom/GPM/cuttrace.jpg" width=800>

## Drill Out Traces

There are three traces that need to be cut, but they are hidden under the top layer of the PCB, and have to be drilled out instead.

The following picture shows the pins that we wish to break continuity between them, and the approximate location of the drilling.

<img src="https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Famicom/GPM/drill_01_intention.jpg" width=800>

I have designed a [3D-printed jig](https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/3D%20Print/Famicom/GPM/Drilling%20Jig.stl) to help with this task. As shown, this jig has multiple purposes. Please make good use of them.

<img src="https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Famicom/GPM/jig.jpg" width=800>

The drill bit size we are going to use will be 1/16 inch (1.59mm).

First, make use of the drill bit length guide to fit the drill bit so only the desired length of the bit is exposed (or if your chuck is too shallow, at least mark the target depth with a piece of tape or marker pen).

Then, undo the screw near the DA-15 port. Lay the jig over the work area, make sure it's laying flush to the PCB, and then secure the jig with the screw. The jig should be snug and NOT moving.

Start drilling straight into the two holes indicated on the jig. Make sure you let the drill and the bit do the work.

<u>**DO NOT try to push the bit through while drilling, as this will cause damage to the motherboard in unwanted ways, lift certain traces and ground planes against your favor.**</u>

<img src="https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Famicom/GPM/drill_02_withjig.jpg" width=800>

After drilling, undo the screw again and remove the jig.

Test continuity between the indicated pin pairs and make sure there is none.

<img src="https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/pics/Famicom/GPM/drill_01_intention.jpg" width=800>

Also test all the involved pins against GND to make sure there is no continuity or any resistance. It should be an open line on each of them.

*If in any case, there is continuity or resistance from any of the involved pins to ground, that means the traces to such pin is touching nearby ground planes. You need to carefully inspect the board on both sides. Remove the DA-15 port if necessary, as there is a big ground plane right under the DA-15 port.*

*There are replacement DA-15 ports being sold on AliExpress so there is no need to worry if you ruined it during removal, though try and not let happen if possible.*

