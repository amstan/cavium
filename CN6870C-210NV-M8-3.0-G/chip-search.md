# Chip search

## U65

`PCA9548A`

> PCA9548A Low Voltage 8-Channel I2C Switch with Reset

### Address

A0 - 4.7k to GND
A1 - 4.7k to GND
A2 - 4.94k to GND??
A2 - 4.7k to VCC
A0 - 4.96k to VCC??
A0, A1, A2 measurements inconclusive, probably because we're trying to charge VCC or something with the DMM.

Datasheet says:
> 0b1110 A2 A1 A0 R/W

But given we already know it's address experimentally (0x74'7), maybe this is ok. In theory A2=1 A1=0, A0=0, and kinda matches my 4.7k readings if i discard the 4.9k readings.

### I2C connections

#### Upstream

SDA (23), SCL (22) - connects to U29, so they're on the same bus

This is used for BOTH control and port to be connected to downstream ports.

#### Channel 0
SD0 (4), SC0 (5) - connect to SFP J13 Port 1 (bottom port) modref

#### Channel 1
SD1 (6), SC1 (7) - connect to SFP J11 Port 2 (top port) modref

#### Channel 2
SD2 (8), SC2 (9) - connect to SFP J9 not populated modref

#### Channel 3
SD3 (10), SC3 (11) - connect to SFP J7 not populated modref

#### Channel 4 -7

Not probed, I'm going to assume they're NC.

## U29

Chip markings:
  ```
  ATMLH908
  2ECL  CN
  1908A35
  ```

This is a AT24C256C - I²C-Compatible (Two-Wire) Serial EEPROM 256‑Kbit (32,768 x 8)

### Address

A0 - 100ohm(R256) to GND
A1 - 5.1k(R252) to VCC
A2 - 5.1k(R?) to VCC

It should be 0b1010_110_ == 0x56'7 or 0xac'8

## U35

`SMSC USB2241`

> Ultra Fast USB 2.0 Multi-Format, SD/MMC, and MS Flash Media Controllers

### Pins

Reset pin, kinda floating? I guess no pullup.

USB D+ D- vias near the pin 1 marker (up and toward the sfp modules).
Closest via to the chip is D+.

It has an LED pin too next to USB D+/-, probably NC, but it's in theory possible to hook up to this.

### I2C?

USB2241 has i2c master, and:
> The USB224x can be configured via a 2-wire (I2C) EEPROM (512x8) flash device containing the options for the
USB224x.

U29 is suspiciously close to it, but the SDA (pin 27) and SCL (pin 31) lines are not connected. In fact those lines don't even have pullups to the local vcc.

## U15
Chip marking: `NXP 56004ED`
Near fan connector
"SA56004X - ±2 °C Accuracy Temperature Sensor with 400 kHz I²C Interface in SO8 package"

### Address

0b1001_100_ == 0x4c'7

## U74

Markings:
  ```
  MPS1743
  MP2953A
  ```
Could only find the "B" version's datasheet:
> MP2953B
> Digital Multi-Phase Controller
> with PMBus Interface for VR12.5

Has 2x MP8695 (Intelli-Phase) chips nearby (U78, U79).

### I2C

Could not detect connection to U17

### Address

ADDR_S 160k+ to VDD33 (NS?)
ADDR_S 0ohm to GND
SVID Address = 00H

ADDR_P 0.5M+ to VDD3 (NS?)
ADDR_P 0 ohm to GND
PMBus address = 0x21'7

### Functionality

Maybe we shouldn't touch this yet?

It can set voltage and measure current for a load.

## RAM chip module

Markings:
  ```
  GTC
  S24
  .87
  ```

8 pin, weird long package.

GT24C02 or GT24C04, but markings don't exactly match.

> GT24C04
> 2-WIRE
> 4K Bits
> Serial EEPROM

Address: 0b 1010 A2 A1 A0 R/W, starting with 0x50'7 (this might be a collision with SFP), either they're on their own PCA9548A channel or the address bits are configured (very likely because we want to put 2 identical modules on the same bus) so this is shifted upwards (eg: A2A1A0=0b010 or more), so they could be one of: 0x52'7 0x53 0x54 0x55 0x56 0x57

### RAM stick information

The ram sticks that are current populated:
```
4GB DDR3 1600 ECC ULP MINI DIMM
M3MT-4GSSOCPC-E
```

Both ram slots are the same, serial numbers are:
* J5 slot (outer): `MCA11902150060646`
* J6 slot (inner): `MCA11902150060647`

## SFP module

### Pinout

Tracing was done by observing a row of resistors on each slot and tracing the signals from the unpopulated J7 connector.

| Pin Number | Pin Name           | via row & location | J7 NP     | J9 NP     | J11 Port 2  | J13 Port 1 (bottom) |
|:-----------|:-------------------|:-------------------|:----------|:----------|:------------|:---------|
| 1          | VeeT               | 1st far in         | ?         |           |             |          |
| 2          | TxFault            | 1st far out        | R211 1st  | R249      | R316 4.7k   | R316     |
| 3          | Tx Disable         | 2nd far out        | R213 2nd  | R250      | R319 4.7k   | R369     |
| 4          | MOD-DEF(2) (SDA)   | 3rd far out        | R214 3rd  | R254      | R321 10k    | R372     |
| 5          | MOD-DEF(1) (SCL)   | 4th far out        | R234 4th  | R257      | R326 10k    | R375     |
| 6          | MOD-DEF(0) (Pres?) | 7th far out        | R235 5th  | R265      | R333 4.1k?  | R377     |
| 7          | Rate Select        |                    | ?         |           |             |          |
| 8          | LOS                |                    | ?         |           |             |          |
| 9          | VeeR               |                    | ?         |           |             |          |
| 10         | VeeR               |                    | ?         |           |             |          |
| 16         | VccR               | top group of 3     | C278 L105 | C410 L103 | C678 L101   | C954 L99 |
| 15         | VccT               | bottom group of 3  | C251 L104 | C523 L102 | C778 L100   | C990 L98 |


### I2C

#### 0x50'7 - eeprom

#### 0x51'7 - DDM

* Alarm & Warning Thresholds (Bytes 0–55): Factory-calibrated internal limits for high/low warnings and critical alarms.
* Real-Time Telemetry / Diagnostic Values (Bytes 96–105): Live operational metrics measured by the module's internal ADCs:
    * Transceiver Internal Temperature
    * VCC Supply Voltage (+3.3V rail)
    * Laser Bias Current
    * Transmitted Optical Power (Tx Power)
    * Received Optical Power (Rx Power)
* Control & Status Registers (Bytes 110–111): Software control bits for features like Tx_Disable, Rate_Select, and status bits mirroring Tx_Fault or Rx_LOS (Loss of Signal).
* Alarm & Warning Flags (Bytes 112–119): Status bits indicating whether any live telemetry parameter has crossed its warning or alarm threshold.
* User EEPROM (Bytes 128–247): General-purpose scratchpad area available for host-side storage.
