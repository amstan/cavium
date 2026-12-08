# Cavium CN6870C-210NV-M8-3.0-G

![Front Picture](front.jpg)
![Back Picture](back.jpg)

# Introduction

Octeon II Processor (CN6870), 2x4GB of ECC DDR3L DIMMs, unpopulated external power footprint, fan connector.

# Status

Despite the amount of RE work and refurbishment I put into this card, it's the unhappy one.

## Stock App
In theory `/lib/firmware/liquidio/lio_210nv_nic.bin` is the app that's supposed to "just work" out of the box

# Hardware

## UART

![Image](uart.png)

J25 has uart! It's a connector at the back of the card, near the fans.

3.3V reference
inline R640 0 ohm
inline R642 0 ohm

### [Connector & Pinout](../README.md#uart-port-connector)

## Power

While the card seems to take its power from the PCIe slot (which I'm assuming
has to be a 75W capable connector), it also has an unpopulated PCIE power
connector on the back side:

## PCIE PWR 8 pin

Seems to have the standard 8 pin pcie power pinout:
```
     GND 5 1 12V
 Sense A 5 2 12V
     GND 7 3 12V
     GND 8 4 Sense B
```

I have seen even fancier versions of this card (CN68**8**0C), that have this
connector populated, and they have 4x SFP ports.

Populating this connector alone is not enough, the power coming in is routed
through an unpopulated L5 before it gets to the same rail as the PCIe slot.
~~I do find it weird that L5 is all that stands from the PCIE connector being
able to backfeed into the motherboard's power rail, so this is a little sketchy
perhaps.~~ Powering this card through the 2x4 PCIe Auxiliary connector requires
moving L133 to L5, doing so makes the card not powered by the slot anymore
(source: CN6880C-410NV, big brother, card pictures).

I have tried to inject power past L15, (in order to run the **card standalone**),
but the PWR_OK led won't come on until the PCIe slot gives it lower voltages
(like 3.3V) as well.

## Fan

This card runs hot, needs constant airflow

There is a spot for a fan near the back of the card, with 4 screw holes:
```
50x50x10mm
44mm screw pitch, m3
```

[Delta BSB0512LAA01](https://www.ebay.com/itm/127784026760) seems to fit well into it. Even at 100% 12V it's very quiet.

### Fan Connectors

* J12 pinout (up to down, 1->3): \ GND 12V TACH /
    * unpopulated ~2.54 connector, it could be a Mini-SPOX
    * I'm willing to bet a PC style 3-pin fan connector would fit here too
    * i just used a bare 0.1inch 3-pin header connector, worked well enough with my fan
* J31 pinout (up to down, 1->4): 12V GND TACH GND (populated MX1.25mm 4 pin male header)
    * I'm disappointed that the 4th pin (which I expected to be PWM) is just GND
      (hardwired, ~0ohm when off), making 4 pin fans just stay off.

## JTAG

### J15
Possibly a "Xilinx Platform Cable" pinout, ala https://www.amd.com/en/products/adaptive-socs-and-fpgas/board-accessories/hw-usb-ii-g.html

Pin numbers are so nonsensical, so here's an exact drawing of what we found.

```
       1-J15-13
         1 2 GND
         3 4 GND
         5 6 GND
         7 8 GND
         9 10 GND
        11 12 
        13 14 PP?1
      2------14
```

Resistors:
```
GND -  R102 1k     - J15.1 
       R106 22ohm  - J15.5 
PP?1 - R107 1k     - J15.5 
GND -  R565 1k     - J15.7 
       R108 NP     - J15.7 
PP?1 - R109 1k     - J15.9 
       R110 NP     - J15.11
PP?1 - R111 1k     - J15.11
       R112 10k    - J15.13
```
* `PP?1` also connects to nearby C1593, so it might be a local power rail

## Other Connectors

IDK what these are for.

J30 pinout (left to right): Signal coming from U91.O7 (LCX244), GND
J28 (under label) (right to left, 1->3): _ GND _

## [Chip Identifications](chip-search.md)

This is a deep dive into every identifiable chip on the board and what it's connected to.
