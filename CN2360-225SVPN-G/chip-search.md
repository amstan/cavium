# Chips

## U-EPR1

Markings:
	```
	ATMLH726
	54BL
	```

> 1/2/4-Kbit SPI Serial EEPROM, Automotive Grade
> AT25010B/AT25020B/AT25040B

## U-SPD1

Markings:
	```
	AACK
	1704
	```

Based on "SPD", maybe this is the ram chip info.

## U-EEPROM1
## U-TLV1

Same chip for both TLV1 and EEPROM1. Markings:
	```
	ATMLH724
	2EC L  Y
	*A8ZVKA
	```

> I²C-Compatible (Two-Wire)
> Serial EEPROM 256‑Kbit (32,768 x 8)

## U5
Markings:
	```
	NXP 56004ED
	```

> SA56004X
> SMBus-compatible, 8-pin, remote/local digital temperature
> sensor with overtemperature alarms

Location: behind the ram, airwise upstream of the cpu

## U14

Markings:
  ```
  MPS1720
  MP2958A
  ```

No public datasheet. Probably an I2C device too, just like the MP2953A on the CN68xx card.

Similar chip (with public datasheet):
> MP2953B
> Digital Multi-Phase Controller
> with PMBus Interface for VR12.5

There's a big resistor shunt near it. Whole card power measurement perhaps? ;)
