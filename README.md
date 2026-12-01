# Introduction

This is meant to be like an "awesome" style repo for Cavium NIC cards that I own.

Cavium (now part of Marvell) made a few of these SmartNICs. Their purpose was to
offload networking (VLANs, complex L2/switching, topologies, decryption, DPI)
from busy servers (read: full of VMs) CPUs onto an ASIC that could this quickly.

See more: [Open vSwitch](https://www.openvswitch.org/), [Wikipedia/SmartNIC](https://en.wikipedia.org/wiki/SmartNIC)

Cavium SmartNICs of that era were sporting Octeon II or OCTEON III processors,
both of them with the MIPS64 architecture.

This project goes into documenting the cards, from chips, connectors to what
firmware can run on them (including a nice openwrt port).

## Inspiration

This project and the first purchasing decision was inspired by
[nicologiuliani6's cn6640 port](https://github.com/nicologiuliani6/cavium-cn6640-snic10e-octeon-ii-nic).

## Other hardware

Besides the cards I mentioned, the Octeon chips were popular in other kinds of
network appliances, including quite a lot of
[older ubiquity gear (which is supported by openwrt)](https://downloads.openwrt.org/snapshots/targets/octeon/generic/).

# Debugging methodology

## SDK

Despite the very NDA like nature of the manufacturer, and the aggressive pruning
of docs for "end-of-life" devices, there's a few tidbits out there on how to
get these cards working.

A big goldmine is this [SDK dump, gathered by darkfader](https://codeberg.org/darkfader/octeon-sdk-all).
You probably want to find something era appropriate matching the card,
I had good luck with SDK-3.1.2.

The SDK has a few tools that are handy to get the cards alive in a debugging setting:
* oct-remote-boot - loads an uboot image onto the card via PCIe
* oct-remote-load - copy stuff to arbitrary ram location, good for loading a
  kernel after uboot started
* oct-remote-console - a way to access a virtual console that goes over PCIe,
  driver support for this varies
      * the kernel usually has gaps here
      * this is usually mutually exclusive with the host liquidio driver.

The SDK also contains an era appropriate U-Boot and Linux kernel (3.10 ;).

## Booting method

U-Boot loads first, either from an on-board spi flash or via a set of PCIe
commands (where the host provides the ram contents).

From there either a bare metal "app" loads (using the "executive" statically
linked library) or a whole linux kernel + accompanied rootfs.

On the host, a stock linux kernel has the [liquidio driver](#liquidio-kernel-driver)
that handles both booting a card (equivalent to oct-remote-load + telling it to
go) and handling the host side networking interfaces.

## UART Port Connector

A lot of these cards have a physical UART accessible, which is kind of nice and
reliable given the drawbacks of the PCIe console.

On my cards, physical UART took form of a white, D-shaped, 3 pin, 2.50mm Pitch,
[Mini-SPOX connector](https://www.molex.com/en-us/products/part-detail/22035035)
with the following pinout:

```
 -------
/ 3 2 1 \
|       |
---------
```

![Image](CN6870C-210NV-M8-3.0-G/uart.png)

1. Card TX
2. GND
3. Card RX

The UART is 3.3V referenced.

# Cards I Own

## [Cavium CN6870C-210NV-M8-3.0-G](CN6870C-210NV-M8-3.0-G/README.md)

![Picture](CN6870C-210NV-M8-3.0-G/front.jpg)

It looked like a bigger version of the CN6640-SNIC10E, where there were
previous attempts at doing something similar (see credits).

Octeon II Processor (CN6870), 2x4GB of ECC DDR3L DIMMs, unpopulated external power footprint, fan connector.

### Status

* 💔 Stock app (`lio_210nv_nic.bin`) refuses to work due to unpopulated boot medium.
* 🚧 A kernel can be made to boot on it (based on the sdk) pretty easily, but
there is no networking hw acceleration (read: 2.9GBit/s out of the full 10G)
and no easy way to have the card talk to the host (Satellite Link Interface, aka SLI),
especially using the stock liquidio driver.

## [Cavium CN2360-225SVPN-G](CN2360-225SVPN-G/README.md)

![Picture](CN2360-225SVPN-G/front.jpg)

Fancier card than the CN6870C, brought in a moment of greedy optimism once I
saw the early progress with that first card.

Octeon III Processor (GC-CN7322), 8GB soldered ram, 2x sata ports, 25Gbit SFP28 cages
(backwards compatible with 10G SFP+ or lower), no external power, firmware boot medium.

Yes, this card's processor, CN7322, >CN6870C despite the board name (CN2360)
having a smaller number, kind of confusing.

### Status

* ✅ Stock app (`lio_23xx_nic.bin`) works well, ⚠️ but it's stuck at 25GB only, you have to change 2 u-boot settings for 10G.
* ✅⚠️ `lio_23xx_vsw.bin`, ancient 3.10 kernel + openvswitch demo that's fully hw accelerated
* ✅ fresh openwrt port + 7.4 linux kernel (containing reverse engineered drivers from above)
    * ram bootable
	* or installable on card storage so it boots before the host talks to it

All bootable with mainline (or near mainline) host kernel liquidio drivers.

# LiquidIO Kernel Driver

This is the host side driver that talks to the cards.

The host liquidio driver can either talk to whatever's already booted on the
card (fw_type=auto) or it can force a boot of a new firmware (usually from
[`/lib/firmware/liquidio/lio_${board}_${fw_type}.bin`](https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git/tree/liquidio?h=main)).

My goal here is to keep this vanilla, or close to vanilla.

Optional: One modifications I had to do was a patch to improve the rmmod behavior.
When debugging these cards, sometimes they can get stuck, so one wants to
reboot both the card and rebind the driver to it. Unfortunately rmmod stalls
(it's rare for drivers to have this path tested thoroughly), so without the
fix one is forced to power cycle the whole machine.

TODO: Add link to patch

# Notes about old server hardware

Due to the relative age of these cards, they are quite easy to find on places
like ebay for cheap (<$50). They were prime server grade hardware back then.

If you care about power consumption (~20W idle) or don't want to deal
with aggressive cooling (heat will burn your hand, hardware without a lot of
airflow), you might want to avoid old server hardware like this.

The thermal paste might also need maintenance. Though in one of my cases I
achieved higher temperatures after I replaces the thermal paste with amazon
grade (FWIW) PTM7950, so your mileage might vary.

# Credits

* [darkfader for his awesome archival work](https://codeberg.org/darkfader/octeon-sdk-all)
* The [folks from the openwrt forums](https://forum.openwrt.org/t/wip-porting-openwrt-to-cavium-cn6640-snic10e-octeon-ii-nic/88461)
  that were banging their heads, including [sintel's project](https://codeberg.org/stintel/openwrt/wiki/Cavium-SNIC10E)

## [nicologiuliani6's CN6640 card](https://github.com/nicologiuliani6/cavium-cn6640-snic10e-octeon-ii-nic)

His claude implemented project covers the CN6640-SNIC10E card.

His approach is a fresh kernel driver for the card, and a custom host driver (not liquidio). He manages to almost saturate one SFP+ cage.

# AI Usage + Human Distilling

This repo contains a lot of reverse engineering and trial and error work by an AI agent. I essentially let an agent loose on the cards by giving it ssh access to a host + outlet power cycling abilities when it got wedged + physical serial console. The agent made a mess, multiple times, as one does. Therefore content in this repo has been heavily distilled, artisanally, by a human.
