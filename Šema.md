# Šema

Šema je u jednom listu (`golijat.kicad_sch`), podijeljena na blokove. Ovdje je za svaki blok objašnjeno šta radi, šta je na njemu i zašto smo izabrali baš te vrijednosti. Koji signal je na kojoj nožici PIC-a piše na stranici [[Tabela pinova]], pa to ovdje ne ponavljamo.

Oznaka **DNP** (do not populate) znači da mjesto postoji na ploči, ali se komponenta ne lemi. Takva mjesta smo ostavili da bismo grešku ili promjenu mogli riješiti lemilicom, bez nove ploče.

![Cijela šema](slike/sema.png)

## 1. Napajanje

![Napajanje](slike/sema-napajanje.png)

Ploča nema svoj izvor. Napon dolazi sa JoyCar-a preko kabla na **J1**: GND, 3,3 V, 5 V i VBAT (napon baterija, oko 6 V).

| Komponenta | Šta radi |
|---|---|
| R30 (0 Ω) | spaja 3,3 V sa JoyCar-a na naš +3,3V. **Lemi se.** |
| U3 + R31 | rezervni LDO 3,3 V (SOT-223) koji pravi 3,3 V iz VBAT. **DNP.** U šemi je upisan AMS1117-3.3, a u BOM-u je AZ1117CH-3.3. Isto kućište i isti raspored nožica (1 GND, 2 izlaz, 3 ulaz), pa na ploči nema razlike. |
| R11 | spaja kontakt 3V iz utora na +3,3V. **DNP.** |
| C6 | 100 µF na 3,3 V, uz ulaz |
| C16 | 10 µF na 5 V (servo, ultrazvuk, top) |
| C18 | 10 µF na VBAT |
| D2 + R4 | LED da ploča ima 3,3 V (1 kΩ) |

**Zašto LDO kao rezerva:** JoyCar već daje 3,3 V i taj napon je stabilan dok rade motori, pa regulator na ploči ne treba. Nismo bili sigurni da li će izdržati i ESP-01, koji pri slanju vuče jake strujne impulse. Zato je mjesto za LDO ostavljeno. Lemi se **ili R30 ili R31, nikad oba**, jer bi se tako dva izvora od 3,3 V spojila jedan na drugi.

Isto važi za R11: kontakt 3V u utoru je još jedan izvor 3,3 V, pa ostaje nezalemljen.

## 2. Mikrokontroler

![MCU](slike/sema-mcu.png)

PIC24FJ64GA702 u kućištu SOIC-28. Izabrali smo SOIC jer se ručno lemi lakše od SSOP-a.

| Komponenta | Šta radi |
|---|---|
| C1 (100 nF) | uz pin 13 (VDD) |
| C2 (100 nF) + C3 (10 µF) | uz pin 28 (AVDD) |
| C4 (10 µF, keramički) | na pin 20 (VCAP), za unutrašnji regulator PIC-a |
| R2 (10 kΩ) | pull-up na MCLR |
| R1 (470 Ω) | između nožice MCLR i čvora sa R2 |
| C5 (100 nF) | kondenzator na MCLR. **DNP.** |

Po dva kondenzatora od 100 nF na napajanju PIC-a tražio je i asistent. **C4 mora biti keramički** (mali ESR), inače unutrašnji regulator PIC-a može biti nestabilan. MCLR smo nacrtali kako ga crta datasheet: programator ide direktno na nožicu, a 470 Ω je između nožice i pull-upa.

## 3. Programiranje i debug

| Konektor | Šta je |
|---|---|
| J3 (1×6) | PICkit: 1 MCLR, 2 3,3 V, 3 GND, 4 PGD1, 5 PGC1, 6 nespojen |
| J11 (1×2) | debug UART: 1 DEBUG_TX preko R29 (1 kΩ), 2 GND |

Prvo smo imali i konektor za mikroProg (2×5). Izbacili smo ga kad smo saznali da programiramo PICkit-om. Na J11 se spaja USB-UART adapter i **mora biti na 3,3 V**, jer RB4 ne podnosi 5 V. Otpornik od 1 kΩ ograničava struju ako neko ipak spoji adapter od 5 V.

## 4. ESP-01 (WiFi)

![ESP-01](slike/sema-esp.png)

| Komponenta | Šta radi |
|---|---|
| J4 (2×4) | podnožje za modul |
| R6, R7, R8, R9 (10 kΩ) | pull-up na EN, RST, GPIO0 i GPIO2 |
| R5 (0 Ω) | na vodu TXD modula → RX PIC-a (mjesto za otpornik ako zatreba) |
| C11 (100 µF) + C8 (10 µF) + C9 (100 nF) | kondenzatori na 3,3 V za modul |

UART je unakrsno: TXD modula ide na RX PIC-a, a RXD modula na TX PIC-a. EN modula vodi PIC (ESP_EN), pa zaglavljen modul možemo resetovati iz programa.

Modul se utiče u žensko podnožje da se može izvaditi i flešovati posebno. Na ploči je footprint `PinHeader_2x04`, iako se lemi ženski konektor. Razlog: KiCad-ov `PinSocket_2x04` ima numeraciju pinova u ogledalu, pa bi 3,3 V završio na pogrešnom pinu modula. Raspored pinova smo provjerili na pravom modulu:

```
1 TXD    2 GND
3 EN     4 GPIO2
5 RST    6 GPIO0
7 VCC    8 RXD
```

Veliki elektrolit (100 µF) je tu jer ESP pri slanju preko WiFi-ja vuče kratke strujne impulse, a bez njega bi napon na 3,3 V propadao.

## 5. Veza sa JoyCar-om (ivica J5)

J5 nije komponenta nego kontakti na ivici ploče, isti raspored kao kod micro:bit-a. Koristimo ove kontakte:

| Kontakt | Signal | Šta je na našoj strani |
|---|---|---|
| P0 | – | R10 (10 kΩ) na masu, da se LED svjetla JoyCar-a ne pale sama |
| P1 | servo | R12 (330 Ω) → SERVO_PWM |
| P2 | VBAT_SENSE | R13 (1 kΩ) + C10 (100 nF) → ADC |
| P8 | TRIG | R14 (0 Ω) → R15 (1 kΩ) → PIC |
| P12 | ECHO | R16 (0 Ω) → R17 (1 kΩ) → PIC |
| P19 | SCL | direktno na PIC |
| P20 | SDA | direktno na PIC |
| 3V | – | R11, DNP (vidi napajanje) |
| GND | masa | |

Ostali kontakti nisu spojeni.

**Motori:** komande idu preko I2C na JoyCar. JoyCar već ima pull-up otpornike na SDA i SCL, pa su naši R19 i R20 DNP.

**Baterija:** JoyCar na P2 već daje podijeljen napon baterija, pa mi samo dodajemo filter (1 kΩ + 100 nF). Kratkospojnik na JoyCar-u mora biti na **BAT**.

**Servo:** R12 (330 Ω) štiti nožicu PIC-a. Na servo priključku je signal odmah pored plusa, a plus je napon baterija. Ako se nešto kratko spoji, otpornik ograniči struju. Servu otpornik ne smeta, jer ima ulaz velike otpornosti.

## 6. Senzori

**HC-SR04** se primarno utiče u JoyCar-ov priključak za ultrazvuk, a signali dolaze kroz utor (P8 i P12). Za svaki slučaj postoji i naš konektor **J6**. Redoslijed na vodu je:

```
kontakt u utoru → 0 Ω (R14/R16) → J6 → 1 kΩ (R15/R17) → PIC
```

Ako se senzor spoji na J6, **R14 i R16 se skidaju**, jer JoyCar drži P12 na nuli i smetao bi signalu. TRIG i ECHO su na nožicama koje podnose 5 V (RB6, RB7), a 1 kΩ ograničava struju. Na ECHO namjerno **nema djelitelja napona**: signal je već niži od 5 V, pa bi ga djelitelj spustio ispod praga koji PIC prepoznaje kao jedinicu.

**IR distance click** je na konektoru **J8** i napaja se sa 3,3 V, ne sa 5 V, da mu izlaz ne pređe 3,3 V na ADC ulazu.

| Komponenta | Šta radi |
|---|---|
| R18 (0 Ω) | spaja izlaz senzora na ADC (RB15). Lemi se. |
| C15 (100 nF) | za RC filter ako zatreba. **DNP.** |
| C13 (100 µF) + C14 (100 nF) | na 3,3 V, jer IR dioda vuče impulse preko 300 mA (na ploči nisu odmah uz J8, vidi [[PCB]]) |
| R21 | EN senzora na RB2. **DNP** (senzor ima svoj pull-up i stalno je uključen) |

**Servo** je primarno u JoyCar-ovom priključku SERVO 1 (signal kroz P1). Rezervni konektor je **J7**.

## 7. Top

![Top](slike/sema-top.png)

Top ima svoju ploču i svoje baterije. Naša ploča mu samo daje komande i mjeri napon kondenzatora.

| Komponenta | Šta radi |
|---|---|
| J9 (1×7) | komande za top: CHARGE, FIRE, EXTRA, uz GND i napajanja |
| R22, R23, R24 (10 kΩ) | pull-down na CHARGE, FIRE i EXTRA |
| JP1 + F1 | napajanje topa iz VBAT. **JP1 otvoren, F1 DNP.** |
| J10 (1×2) | napon kondenzatora topa (CAP_V) i GND |
| R25, R26 (100 kΩ) + R27 (10 kΩ) | djelitelj napona kondenzatora |
| R28 (1 kΩ) + D3 (BAT54S) + C17 (100 nF) | zaštita ADC ulaza |

**Pull-down otpornici** drže komande topa na nuli dok se PIC resetuje ili programira, da top ne opali sam od sebe.

**JP1 i F1:** prvobitno smo planirali da se top napaja sa JoyCar baterija preko osigurača F1 i kratkospojnika JP1. Kasnije smo dobili gotov top sa svojim baterijama, pa JP1 ostaje otvoren, a F1 se ne lemi. Mjesto je ostalo na ploči ako se plan promijeni.

**Mjerenje napona kondenzatora:** djelitelj je (100 k + 100 k) / 10 k, tj. napon se dijeli sa 21. Najviše što ADC može izmjeriti je 3,3 V × 21 ≈ 69 V, a mi smo na topu izmjerili oko 51 V (to je oko 2,4 V na ADC-u). Ako napon ipak pređe opseg, BAT54S ograniči ulaz na približno 3,3 V, a R28 ograniči struju kroz diodu. CAP_V ima poseban konektor J10, odvojen od ostalih signala, jer na njemu može biti visok napon.

## 8. Proširenje (J12)

Na J12 su izvedene sve slobodne nožice PIC-a, plus I2C i napajanja:

```
1 5V   2 GND   3 3V3   4 SCL   5 SDA   6 RB2   7 RA1   8 RA4   9 RA3
```

3V3 i 5V namjerno nisu jedan do drugog: jedan krivo nataknut kratkospojnik bi inače pustio 5 V u PIC i ESP. RA3 ide preko R32 (1 kΩ), jer RA3 može izbacivati takt dok konfiguracija PIC-a nije dobro podešena. Nijedna rezervna nožica **ne podnosi 5 V**.

Prvo je na RA3 bila LED za status. Izbacili smo je da bismo dobili još jednu rezervnu nožicu.

## ERC

ERC je bez grešaka. Isključeno je nekoliko upozorenja (`pin_to_pin` i jedno za vezu footprinta) koja smo pregledali i nisu stvarna greška.
