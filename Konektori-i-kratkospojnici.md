# Konektori i kratkospojnici

Svi konektori su letvice sa korakom 2,54 mm. Pin 1 je označen kvadratnim padom, a nazivi pinova su na donjoj strani ploče.

> **Ploču u utor i kablove utikati samo kad je JoyCar ugašen.** Konektori se mogu utaknuti i naopako. Zato prije prvog uključivanja multimetrom provjeriti napone na kablu.

## Konektori

**J1 – napajanje sa JoyCar-a**

| Pin | Signal |
|---|---|
| 1 | GND |
| 2 | 3,3 V (sa JoyCar-a, preko R30) |
| 3 | 5 V |
| 4 | VBAT |

**J3 – PICkit**

| Pin | Signal |
|---|---|
| 1 | MCLR |
| 2 | 3,3 V |
| 3 | GND |
| 4 | PGD1 |
| 5 | PGC1 |
| 6 | – |

PICkit ne smije napajati ploču dok je ploča u JoyCar-u. U MPLAB IPE programatoru isključiti napajanje mete sa programatora.

**J4 – ESP-01** (gledano sa strane čipa, antena prema van)

```
1 TXD    2 GND
3 EN     4 GPIO2
5 RST    6 GPIO0
7 VCC    8 RXD
```

**J6 – HC-SR04 (rezerva)**

| Pin | Signal |
|---|---|
| 1 | 5 V |
| 2 | TRIG |
| 3 | ECHO |
| 4 | GND |

**J7 – servo (rezerva)**

| Pin | Signal |
|---|---|
| 1 | GND |
| 2 | 5 V |
| 3 | SERVO (preko 330 Ω) |

**J8 – IR distance click**

| Pin | Signal |
|---|---|
| 1 | 3,3 V |
| 2 | GND |
| 3 | IR_SIG |
| 4 | IR_EN (nije spojen, R21 DNP) |

**J9 – top**

| Pin | Signal |
|---|---|
| 1 | VBAT_TOP (samo ako je JP1 zatvoren) |
| 2 | GND |
| 3 | 5 V |
| 4 | TOP_CHARGE |
| 5 | TOP_FIRE |
| 6 | TOP_EXTRA |
| 7 | 3,3 V |

Top ima svoje baterije, pa se spajaju samo GND i signali (pinovi 2, 4, 5, 6). Pinovi 1, 3 i 7 se ne spajaju.

**J10 – napon kondenzatora topa**

| Pin | Signal |
|---|---|
| 1 | CAP_V (napon kondenzatora, do ~69 V mjerljivo) |
| 2 | GND |

**J11 – debug UART**

| Pin | Signal |
|---|---|
| 1 | DEBUG_TX (preko 1 kΩ) |
| 2 | GND |

USB-UART adapter mora biti podešen na 3,3 V.

**J12 – proširenje**

| Pin | Signal |
|---|---|
| 1 | 5 V |
| 2 | GND |
| 3 | 3,3 V |
| 4 | SCL |
| 5 | SDA |
| 6 | RB2 |
| 7 | RA1 |
| 8 | RA4 |
| 9 | RA3 (preko 1 kΩ) |

Rezervne nožice (6–9) ne podnose 5 V.

## Kratkospojnik JP1

JP1 spaja VBAT (preko F1) na pin 1 konektora za top.

- **Otvoren (bez kapice):** top nema napajanje sa naše ploče. Ovako ostaje, jer top ima svoje baterije.
- **Zatvoren:** top se napaja sa JoyCar baterija. Tada F1 mora biti zalemljen ili premošten.

## Šta se lemi, a šta ne

| Oznaka | Lemi se? | Napomena |
|---|---|---|
| R30 | da | 3,3 V sa JoyCar-a |
| R31, U3 | **ne** | rezervni LDO. **Lemi se ili R30 ili R31, nikad oba.** |
| R11 | **ne** | 3V iz utora, bio bi drugi izvor 3,3 V |
| R14, R16 | da | HC-SR04 preko utora. **Skinuti ako se senzor spoji na J6.** |
| R18 | da | izlaz IR senzora na ADC |
| C15 | **ne** | RC filter za IR, ako zatreba (tada umjesto R18 staviti otpornik) |
| R19, R20 | **ne** | I2C pull-up, JoyCar ih već ima |
| R21 | **ne** | EN IR senzora na RB2 |
| C5 | **ne** | kondenzator na MCLR |
| F1 | **ne** | osigurač za napajanje topa (JP1 otvoren) |

## Signali kroz utor

| Kontakt | Signal | Napomena |
|---|---|---|
| P0 | – | 10 kΩ na masu |
| P1 | servo | JoyCar SERVO 1 |
| P2 | VBAT_SENSE | kratkospojnik na JoyCar-u na **BAT** |
| P8 | TRIG | JoyCar priključak za ultrazvuk |
| P12 | ECHO | JoyCar priključak za ultrazvuk |
| P19 | SCL | motori (I2C) |
| P20 | SDA | motori (I2C) |
| GND | masa | |
