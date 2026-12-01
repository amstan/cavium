# Cavium CN2360-225SVPN-G

![Front Picture](front.jpg)
![Back Picture](back.jpg)

# Introduction

Octeon III Processor (GC-CN7322), 8GB soldered ram, 2x sata ports, 25Gbit SFP28 cages
(backwards compatible with 10G SFP+ or lower), no external power, firmware boot medium.

# My particular card's details
```
CN2360-225SVPN-G
SN: 4.0G1748-GBC001662
Rev 0.4
```

# Status

**TODO: Expand**

* ✅ Stock app (`lio_23xx_nic.bin`) works well, ⚠️ but it's stuck at 25GB only, you have to change 2 u-boot settings for 10G.
* ✅⚠️ `lio_23xx_vsw.bin`, ancient 3.10 kernel + openvswitch demo that's fully hw accelerated
* ✅ fresh openwrt port + 7.4 linux kernel (containing reverse engineered drivers from above)

All bootable with mainline (or near mainline) host kernel liquidio drivers.

# DIP Switches

There's 2 of them, labeled SW-2 and SW-3

## SW-2

Both seem to work to boot the card.

Pos 0: Found bootloaders, booting bootloader 2 of 2 at offset 0x178000.
Pos 1: Found bootloaders, booting failsafe bootloader 1 of 2 at offset 0x10000.

## SW-3

No idea what this does, the card seems to behave pretty much the same regardless of this state.

# Temperatures

Chip die: `i2cget -f -y 0 0x4c 0x01`, 90C is pretty normal (but probably bad, die warn 85, T_CRIT 105) with poor cooling. 70C with a little fan. 60C with a lot of fan.
Board temp (at U15): `i2cget -f -y 0 0x4c 0x00`

## From U-boot

```
gpio set 9
i2c dev 0
i2c md 0x4c 0x01 0x01 # die
i2c md 0x4c 0x00 0x01 # board
i2c loop 0x4c 0x00 0x02 # board

```

# Fan

A simple Noctua 40x40x10 12V noctua fan ziptied to the heatsink (centered on
the big ASIC) is pretty effective. But the fan power connection has to come
somewhere (like the motherboard).

# Boot card

## Simple executive app
```
cd ~/octboot/cn2360/

% unzstd -k -o lio_23xx_nic.bin /usr/lib/firmware/liquidio/lio_23xx_nic.bin.zst
/usr/lib/firmware/liquidio/lio_23xx_nic.bin.zst: 1287264 bytes                 
% tail -c +1313 lio_23xx_nic.bin > app172.bin                                  
% md5sum /usr/lib/firmware/liquidio/lio_23xx_nic.bin.zst lio_23xx_nic.bin app172.bin
d6807db07785a316aa84ce45a449f90c  /usr/lib/firmware/liquidio/lio_23xx_nic.bin.zst
e748f82fca6d85bc3e382dbf8b9c094b  lio_23xx_nic.bin
7cc8ccdd6c1cb73eccded9bccb68883d  app172.bin

% git clone https://github.com/HighW4y2H3ll/OCTEON-im8724-SDK.git
% md5sum OCTEON-im8724-SDK/target/bin/u-boot-octeon_nic225e.bin/u-boot-octeon_nic225e.bin                                                               
72b8c1fd4ac37cc6ee62e0d3c9055e24  u-boot-octeon_nic225e.bin
%# see also /host/bin/{oct-remote-boot-cn70xx,oct-remote-load,oct-remote-bootcmd}


% cat env-10g 
bootdelay=-1
pci_console_active=1
serial_console_active=1
pci_console_size=1048576
octeth0_speed=10 # < these are important
octeth1_speed=10

% cat /etc/modprobe.d/liquidio.conf
options liquidio fw_type=auto console_bitmask=3

cd ~/octboot/cn2360
sudo OCTEON_REMOTE_PROTOCOL=PCI:0 ./bin/oct-remote-boot-cn70xx --envfile=env-10g u-boot-octeon_nic225e.bin
# printf 'env print octeth0_speed\n' | sudo OCTEON_REMOTE_PROTOCOL=PCI:0 ./bin/oct-remote-console --noraw 0
## want octeth0_speed=10
sudo OCTEON_REMOTE_PROTOCOL=PCI:0 ./bin/oct-remote-load 0x21000000 app172.bin
# printf 'md.b 0x21000000 16\n' | sudo OCTEON_REMOTE_PROTOCOL=PCI:0 ./bin/oct-remote-console --noraw 0
## want: 7f 45 4c 46 ...   (ELF magic)
sudo OCTEON_REMOTE_PROTOCOL=PCI:0 ./bin/oct-remote-bootcmd "bootoct 0x21000000 numcores=16"
sleep 10
sudo modprobe liquidio
sleep 2
ip addr
```

Note: don't boot with SFP0 populated (the top one)

## SFP+ caused booting errors

The card sometimes refuses to work when particular sfp modules are plugged in into port 0 (upper).

SFP modules affected:
* XZS-SFP10G-RTL-T 10GBase-T RJ45 30m
* One of or both: Cisco-Oplink Cisco-Finisair
* Cisco-lumentum is fine!

Symptoms:
* `ERROR: board type detection failed, and no board type specified with --board option` during uboot loading with oct-remote-boot-cn70xx, i2c bus 0 seems broken?
* RX power present on remote side, but no link because card flipped back to `25000baseCR/Full` (despite uboot settings), see ethtool
* sometimes the liquidio host driver doesn't load

Perhaps this is a power issue?

# [Chip Identifications](chip-search.md)

This is a deep dive into every identifiable chip on the board and what it's connected to.

![zoom picture](back-zoom-eeproms.jpg)
![zoom picture](back-zoom-sfp.jpg)
![zoom picture](front-zoom-chip.jpg)
![zoom picture](front-zoom-ram.jpg)
