# Cavium CN2360-225SVPN-G

![Front Picture](front.jpg)
![Back Picture](back.jpg)

# Introduction

Octeon III Processor (GC-CN7322), 8GB soldered ram, 2x sata ports, 25Gbit SFP28 cages
(backwards compatible with 10G SFP+ or lower), no external power, firmware boot medium.

# My particular card's details
```bash
CN2360-225SVPN-G
SN: 4.0G1748-GBC001662
Rev 0.4
```

# Firmware

Each of these firmwares are compatible with the stock host liquidio driver.

## Stock app (`lio_23xx_nic.bin`)

This firmware image comes directly from the [linux-firmware-liquidio](https://archlinux.org/packages/core/any/linux-firmware-liquidio/)
package found in many linux distros.

This is an app (read: linux-less), using the executive library, that runs
bare-metal on the card and just makes the card be a simple NIC toward the
host (so no fancy switching magic).

This seems to work ✅ pretty out of the box. If you just want a 10G/25G NIC
you can stop at these paragraphs.

Depending on the card's uboot settings (which can be changed) the card might
be stuck on the 25G mode ⚠️ (for some reason the card doesn't autodetect and it
also doesn't offer writable knobs in the host's ethtool). You can check if
this is the case once the module successfully binds to the card (and you see
the f[01] interfaces show up, if `ethtool *f0` shows 25000baseCR and no 10000
(despite having only an SFP+ module plugged in).

If you want to switch to 10000, you have 2 options. You can temporarily [boot the card manually](#manually-booting-the-simple-executive-app)
or you can edit the uboot env file (it does require writing stuff to the card,
but a partition that won't brick manual boot attempts, so it can easily be
fixed/changed).

## VSwitch firmware (`lio_23xx_vsw.bin`)

If one looks in the [history of linux-firmware/liquidio](https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git/log/liquidio?h=main),
yet another firmware type can be found for this (23xx) card.

It's quite a **gold mine** of functionality:

* ✅ Boots a 3.10⚠️ linux OS on the card
* Contains an era appropriate openvswitch deployment with a default policy
* Has full hw acceleration (unlike what an upstream kernel can do) for cage<->host traffic
* A few kernel modules for this purpose + a userspace linux binary that configures the hw for above to work
* Has a card side mgmnt interface that the host can route to (with some special host magic)

I believe this image covers a lot of the full intended functionality for this
card, as described in the ["Enabling OVS Hardware Offload using
LiquidIO" presentation](http://www.openvswitch.org/support/ovscon2017/panicker.pdf) ([youtube](https://www.youtube.com/watch?v=qjXBRCFhbqU)).
This [github project](https://github.com/chaudron/ovs_perf) also goes into
detail on how to use this vsw firmware.

### Drama

But a few years back, [this image was removed](https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git/commit/liquidio?h=main&id=c6008409440f18da7109e20a3f8db0c6c0a0586b). The [cited reason](https://www.marvell.com/content/dam/marvell/en/public-collateral/server-processors/marvell-security-advisory-liquid-io2.pdf)(March 2023)
was a security vulnerability due to a **default password (`liquidio` btw)**
and the fact that the card is "end-of-life" (yet here we are 3+ years later with
renewed interest).

#### GPL

Due to the cool functionalities in there, I wish we had more complete sources
for this. Looks like others were pretty angry at this lack of sources, enough
to remove it from other places:

```
* Mon Oct 15 2018 Herton R. Krzesinski <herton@redhat.com> - 20181015-89.gitc6b6265d
  - Remove liquidio/lio_23xx_vsw.bin from linux-firmware until GPL violation is
    fully resolved (rhbz 1637694)
```

As far as I can tell, the closed .ko binaries from that image load lots of GPL
symbols from the kernel, making the binary modules also GPL (IANAL).

Unfortunately the 3 year window of being able to request the sources is over
(did you know this is a thing?)

Alas, we have to reverse engineer.

### Kernel

Luckily, the [SDK](../README.md#sdk) contains very similar 3.10.87 kernel
sources that can be substituted into this image, enough to be able to load
all the binary parts just fine.

I organized these SDK files in git (found in the `linux-3.10/` git submodule),
on top of the correct upstream git tag with extra patches for modern toolchains
and extra printks (optional) at the binary blob interface as instrumentation
for reverse engineering purposes.

### EMMC takeover

⚠️ Warning: This firmware will take over you emmc, so if you previously installed
something else (eg: openwrt) on there, be prepared for this firmware to
blow it up indiscriminatelly (via liquidio-init/conf.db).

### OpenWrt

OpenWrt can be made to boot on top of this 3.10 era kernel + binary blobs.

⚠️ But... it's still an ancient 3.10 kernel with all the security vulnerabilities
and implications that has (ew, 3.10 era btrfs drivers).

## OpenWrt + Upstream kernel port

✅ TODO

# DIP Switches

There's 2 of them, labeled SW-2 and SW-3

## SW-2

Both seem to work to boot the card:

* **Pos 0:** `Found bootloaders, booting bootloader 2 of 2 at offset 0x178000.`
* **Pos 1:** `Found bootloaders, booting failsafe bootloader 1 of 2 at offset 0x10000.`

## SW-3

No idea what this does, the card seems to behave pretty much the same regardless of this state.

# Temperatures

Chip die: `i2cget -f -y 0 0x4c 0x01`, 90C is pretty normal (but probably bad, die warn 85, T_CRIT 105) with poor cooling. 70C with a little fan. 60C with a lot of fan.

Board temp (at U15): `i2cget -f -y 0 0x4c 0x00`

## From U-boot

```bash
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

# Booting

## Manually booting the simple executive app

To start you probably want to keep liquidio blacklisted and unloaded,
since it has a tendency to get mad.

```bash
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


% cat env-10g  # the octeth*_speed=10 is important!
bootdelay=-1
pci_console_active=1
serial_console_active=1
pci_console_size=1048576
octeth0_speed=10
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

## Particular SFP+ module cause booting errors

The card sometimes refuses to work when particular SFP+ modules are
plugged into cage 0 (upper).

Cage 0 shares the same i2c bus (TWSI bus 0) with some builtin hardware on the
board (AVSP-5410 retimer, TLV (aka: place where the card gets its identity)).
Depending on the SFP module's behavior, and how the card boots (host bioses
like resetting the card a couple of times), the module might get confused and
wedge the i2c bus. This causes lots of problems.

### Bad SFP Modules

* SFP-10G-SR-S CISCO-OPLINK, as far as I know, all 3 that I own are bad, but here's one of the bad serial numbers: TPP4XGDS0CCISE3G / OPM254111MP
* XZS-SFP10G-RTL-T 10GBase-T RJ45 30m (maybe... but can't reproduce anymore?)

### Good SFP Modules in cage 0:

* SFP-10G-SR-S CISCO-LUMENTUM
* SFP-10G-SR-S CISCO-FINISAR
* SFP-10G-SR-S CISCO-JSDU

### Symptoms

* Errors during uboot:
   * `ERROR: board type detection failed, and no board type specified with --board option` during uboot loading with oct-remote-boot-cn70xx
   * `octeon_i2c_wait: Timed out on bus 0`
   * `ERROR: (avago_sbus:109): SBus function failed.`
* RX power present on remote side, but no link because card flipped back to `25000baseCR/Full` (despite uboot settings), see ethtool
* sometimes the liquidio host driver doesn't load

### Workaround

* Boot with cage 0 not populated with these problematic modules, in theory just
moving them to cage 1 and/or leaving cage 0 blank should be enough.
* Problematic modules can be plugged in later after the card has booted
(but not advised, in case you want to reboot the host)

### Fix?

In theory something like [cros_ec/i2c_unwedge()](https://chromium.googlesource.com/chromiumos/platform/ec/+/a765485d7713b5c7a9b9822fd65f92922e13c74d/common/i2c.c#231)
could handle such a case. A few error paths could also be massaged, but without the root i2c wedge fix this gets at most to a booted card, but still dark modules (since it'll skip the 
In practice i ran out of patience waiting for my
agent to debug this while having limited flashing access (failure in fix
implementation would essentially mean it can't easily flash again without
helping hands), having to maintain a custom u-boot, reflashing the
otherwise working stock u-boot and the ease of just swapping modules.

# [Chip Identifications](chip-search.md)

This is a deep dive into every identifiable chip on the board and what it's connected to.

![zoom picture](back-zoom-eeproms.jpg)
![zoom picture](back-zoom-sfp.jpg)
![zoom picture](front-zoom-chip.jpg)
![zoom picture](front-zoom-ram.jpg)
