# Upravljačka ploča

Upravljačka ploča je naša ploča koja se utiče u utor za micro:bit na JoyCar-u, umjesto samog micro:bit-a. Na njoj su mikrokontroler PIC24 i WiFi modul ESP-01, a preko nje idu svi signali: motori (I2C prema JoyCar-u), HC-SR04, IR senzor, servo i top.

Šemu i PCB smo radili u KiCad-u 10. Ploču lemimo sami, ručno.

![3D prikaz ploče](slike/ploca-3d.png)

## Osnovni podaci

| | |
|---|---|
| Mikrokontroler | PIC24FJ64GA702-I/SO (SOIC-28), takt 8 MHz |
| WiFi | ESP-01 (ESP8266), u ženskom podnožju 2×4, može se izvaditi |
| Napajanje | sa JoyCar-a: 3,3 V, 5 V i napon baterija (VBAT) preko kabla na J1 |
| Veza sa JoyCar-om | kontakti na donjoj ivici ploče (J5), raspored kao kod micro:bit-a |
| Dimenzije | 51,6 × 81 mm (širina ista kao micro:bit) |
| Slojevi | 2 sloja, debljina 1,6 mm |
| Komponente | otpornici i keramički kondenzatori 0805; PIC SOIC-28; elektroliti, LED, diode i LDO su SMD; konektori kroz rupe |
| Programiranje | PICkit preko J3 |
| Verzija | v0.2 (6.12.2026) |

## Blok šema

```mermaid
flowchart LR
    JOY[JoyCar<br/>3,3 V / 5 V / VBAT] -->|J1| PWR[Napajanje]
    PWR --> MCU[PIC24FJ64GA702]
    PWR --> ESP[ESP-01]
    MCU <-->|UART| ESP
    MCU <-->|I2C, P19/P20| MOT[JoyCar motori]
    MCU <-->|P8/P12 ili J6| HC[HC-SR04]
    MCU -->|P1 ili J7| SERVO[Servo]
    IR[IR distance click] -->|J8, ADC| MCU
    MCU -->|J9: CHARGE, FIRE| TOP[Top]
    TOP -->|J10: napon kondenzatora| MCU
    VBAT[Napon baterije sa JoyCar-a] -->|P2, ADC| MCU
```

## Šta je gdje na ploči

- **Lijeva strana:** konektori J3 (PICkit), J7 (servo), J1 (napajanje) i J12 (proširenje, rezervni pinovi).
- **Desna strana:** konektori za top (J10, JP1, J9), HC-SR04 (J6) i IR senzor (J8).
- **Gore:** podnožje za ESP-01 (J4). Modul i antena vire van ploče, da bakar ne smeta WiFi-ju.
- **Sredina:** PIC24 sa kondenzatorima oko njega.
- **Dole:** kontakti J5 koji ulaze u utor JoyCar-a. U toj traci nema bakra osim samih kontakata.

Pinout svakog konektora je na stranici [[Konektori i kratkospojnici]].

## Kako je ploča nastajala

| Datum | Šta |
|---|---|
| 22.–23.11. | prva verzija šeme |
| 24.11. | sastanak sa asistentom: JLCPCB, 2 sloja, 0805, PICkit, ESP na ženskom podnožju |
| 28.11. | šema završena, prelazak na PCB |
| 30.11. | PCB v0.1 (raspored i rutiranje, DRC bez grešaka) |
| 5.–6.12. | GND poligon i vije, strožija pravila za JLCPCB, oznake na silku → v0.2 |
| 7.–9.12. | Gerberi i BOM za Mouser, završna provjera |
| 10.12. | Gerberi i BOM poslani profesoru za narudžbu |

## Fajlovi u repozitorijumu

Sve je u `hardware/upravljacka-ploca-nikola/`:

| Fajl | Šta je |
|---|---|
| `golijat.kicad_sch` | šema |
| `golijat.kicad_pcb` | PCB |
| `libs/` | naše biblioteke (footprint za ivicu J5, simbol i footprint za PIC) |
| `production/golijat_v0.2_gerberi.zip` | Gerberi za JLCPCB |
| `production/golijat_v0.2_BOM_Mouser.xlsx` | spisak komponenti za narudžbu |

PDF šeme i PCB-a: `docs/sema-nikola/`.

## Dalje

- [[Šema]] – šta radi svaki dio šeme i zašto smo izabrali te vrijednosti
- [[PCB]] – raspored, pravila i slojevi
- [[Konektori i kratkospojnici]] – pinout i šta se lemi, a šta ne
- [[Proizvodnja i BOM]] – Gerberi, narudžba i komponente
- [[Tabela pinova]] – koji signal je na kojoj nožici PIC-a
