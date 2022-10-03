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

I have designed a [3D-printed jig](https://github.com/jeffqchen/Famicom-Expansion-Port-Switcher/blob/main/3D%20Print/Famicom/GPM/Drilling%20Jig.stl) to help with this task.