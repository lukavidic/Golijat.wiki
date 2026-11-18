# Tabela pinova

Ovdje piše tačno koja nožica PIC-a ide na koji signal, i koji konektori su na našoj ploči. Po ovoj stranici se crta šema i piše firmware. Ako se na šemi nešto premjesti, mijenja se prvo ovdje.

**Status:** prijedlog (potvrditi u timu prije crtanja).

**Pravila po kojima je raspored napravljen** (izvor: datasheet PIC24FJ256GA705 porodice, DS30010118E):
- I2C je fiksan: SCL1 = RB8, SDA1 = RB9. Ne može se premjestiti preko PPS (str. 4, 136).
- Programiranje: PGD1 = RB0, PGC1 = RB1, i na njima ništa drugo: bez pull-up otpornika, dioda i kondenzatora (str. 3, 32).
- Analogni signali samo na nožicama sa ADC-om (AN0 do AN9, str. 20). Stavljamo ih na RB13 do RB15, uz analogno napajanje.
- ECHO je 5 V, pa ide na nožicu koja podnosi 5 V i ima RP. Napon od 5.5 V podnose samo RB5, RB6, RB7, RB8, RB10 i RB11 (str. 4, 126).
- UART, PWM za servo i Input Capture za ECHO idu preko PPS, pa moraju biti na RP nožicama: RB0 do RB15, RA0 i RA1 (str. 26, 136 do 140).
- Signali za top su na nožicama koje poslije reseta nemaju nikakvu posebnu funkciju, pa sigurno ostaju ulazi dok ih firmware ne postavi. Uz to imaju spoljne pull-down otpornike (Arhitektura, Bezbjednost topa).

---

## 1. Nožice PIC24FJ64GA702 (kućište SOIC-28)

| Nožica | Ime | Signal | Smjer | Kuda ide | Zašto ova nožica |
|---|---|---|---|---|---|
| 1 | MCLR | MCLR | ulaz | 10 kΩ prema 3.3 V, 100 do 470 Ω u seriji prema konektoru, mjesto za 100 nF prema masi (ne lemi se) | Fiksno (datasheet, str. 29, 30) |
| 2 | RA0 | TOP_DISCHARGE | izlaz | Top: aktivno pražnjenje (opciono) | Obična nožica. Ako aktivno pražnjenje ne treba, ostaje rezerva |
| 3 | RA1 | BTN | ulaz | Taster START/STOP prema masi, pull-up 10 kΩ (opciono) | Obična nožica |
| 4 | RB0 | PGD1 | | Programski konektor | Fiksno za programiranje |
| 5 | RB1 | PGC1 | | Programski konektor | Fiksno za programiranje |
| 6 | RB2 | IR_EN | izlaz | Konektor IR senzora, pin EN | Poslije reseta je ulaz, pa pull-up na pločici drži senzor uključenim |
| 7 | RB3 | ESP_EN | izlaz | ESP-01, nožica EN (uz pull-up 10 kΩ) | Poslije reseta je ulaz, pa pull-up drži modul uključenim |
| 8 | VSS | GND | | Masa | |
| 9 | RA2 | LED | izlaz | LED + otpornik prema masi | Nema RP ni ADC, dobra za običan izlaz |
| 10 | RA3 | TRIG | izlaz | Konektor HC-SR04, pin TRIG | Nema RP ni ADC. Treba isključiti izlaz takta (OSCIOFCN) |
| 11 | RB4 | DEBUG_TX | izlaz | Debug konektor (UART2 TX preko PPS) | RP nožica. Treba postaviti SOSCSEL na digitalni režim |
| 12 | RA4 | — | | Rezerva (izvesti na pin ili test tačku) | Slobodna. Treba SOSCSEL na digitalni režim |
| 13 | VDD | 3.3 V | | 100 nF prema masi | |
| 14 | RB5 | SERVO_PWM | izlaz | Kontakt P1 u slotu i rezervni priključak za servo (OC1 preko PPS) | RP nožica |
| 15 | RB6 | TOP_FIRE | izlaz | Konektor topa, uz pull-down 10 kΩ | Nema posebnu funkciju poslije reseta |
| 16 | RB7 | ECHO | ulaz | Konektor HC-SR04, pin ECHO, preko 1 kΩ (IC1 preko PPS) | Podnosi 5 V i ima RP |
| 17 | RB8 | SCL | | Kontakt P19 u slotu | Fiksno (I2C1) |
| 18 | RB9 | SDA | | Kontakt P20 u slotu | Fiksno (I2C1) |
| 19 | VSS | GND | | Masa | |
| 20 | VCAP | VCAP | | 10 µF keramički prema masi | Fiksno |
| 21 | RB10 | UART_TX | izlaz | ESP-01, nožica RXD (UART1 TX preko PPS) | RP nožica. Treba isključiti JTAG (JTAGEN) |
| 22 | RB11 | UART_RX | ulaz | ESP-01, nožica TXD (UART1 RX preko PPS) | RP nožica. Treba isključiti JTAG (JTAGEN) |
| 23 | RB12 | TOP_CHARGE | izlaz | Konektor topa, uz pull-down 10 kΩ | Poslije reseta je analogni ulaz, pa sigurno ne pali punjenje |
| 24 | RB13 | VBAT_SENSE | ulaz (ADC, AN7) | Kontakt P2 u slotu (JoyCar već dijeli napon) | ADC nožica |
| 25 | RB14 | VCAP_SENSE | ulaz (ADC, AN6) | Djelitelj napona kondenzatora topa + zener zaštita | ADC nožica |
| 26 | RB15 | IR_OUT | ulaz (ADC, AN9) | Konektor IR senzora, pin OUT | ADC nožica, najbliža analognom napajanju |
| 27 | AVSS | GND | | Masa | |
| 28 | AVDD | 3.3 V | | 100 nF između 28 i 27 | |

**Slobodno:** RA4, a ako se ne koriste opcioni signali, i RA0 (pražnjenje) i RA1 (taster).

---

## 2. Šta firmware mora podesiti zbog ovog rasporeda

Izvor: datasheet, str. 126 do 140 (nožice i PPS) i 331 do 337 (konfiguracioni bitovi), i errata čipa (DS80000718).

| Šta | Zašto |
|---|---|
| JTAGEN isključen | Inače JTAG drži RB8 do RB11, pa ne rade I2C i UART |
| OSCIOFCN isključen | Inače RA3 (TRIG) izbacuje takt |
| SOSCSEL digitalni režim | Inače RB4 (DEBUG_TX) i RA4 rade za kristal od 32 kHz |
| ANSELA i ANSELB | RA0 do RA3, RB0 do RB3, RB9 i RB12 do RB15 su poslije reseta analogne (str. 127, 132). U digitalne prebaciti RA0, RA1, RA2, RA3, RB2, RB3, RB9 i RB12. Analogne ostaju samo RB13, RB14 i RB15 |
| PPS | UART1 TX → RB10, UART1 RX ← RB11, UART2 TX → RB4, OC1 → RB5, IC1 ← RB7 |
| Na početku programa | TOP_CHARGE i TOP_FIRE postaviti na 0 i tek onda ih napraviti izlazima |

---

## 3. Konektori na našoj ploči

Brojevi pinova su prijedlog. Bitno je da su isti na šemi i na kablu.

| Konektor | Pinovi | Napomena |
|---|---|---|
| Napajanje (sa reda pinova JoyCar-a) | 1 GND, 2 3V3, 3 5V, 4 VBAT | Konektor sa ključem (npr. JST XH 4 pina). Na strani JoyCar-a pojedinačne žice na pinove 3v3, 5V, V_BAT, GND |
| Ivica za slot | GND, 3V, P0, P1, P2, P8, P12, P19, P20 | Samo ovi kontakti, na mjestima kao kod micro:bit-a (40 pozicija, razmak 1.27 mm), na gornjoj strani ploče, jer micro:bit u JoyCar-u leži sa tasterima nagore (micro:bit dokumentacija; JoyCar uputstvo, str. 35) |
| Programiranje (mikroProg) | 2×5: 1 3V3, 3 PGC1, 5 PGD1, 7 MCLR, 9 i 10 GND | Uputstvo za mikroProg, str. 12 do 15. Opciju "napajanje ploče sa programatora" ne uključivati |
| Debug UART | 1 TX (RB4), 2 GND | Na USB-UART adapter (RX adaptera na pin 1) |
| ESP-01 | Podnožje 2×4 | Pull-up 10 kΩ na EN, RST, GPIO0, GPIO2. Raspored nožica provjeriti na samom modulu prije crtanja footprinta |
| IR senzor | 1 3V3, 2 GND, 3 OUT, 4 EN | Na pločici: OUT je pin AN, EN je pin RST (MikroE). Kratkospojnici PWR SEL na 3V3 |
| HC-SR04 | 1 5V, 2 TRIG, 3 ECHO, 4 GND | Isti redoslijed kao na samom senzoru (VCC, TRIG, ECHO, GND), pa ide ravan kabl |
| Rezervni priključak za servo | 1 GND, 2 5V, 3 SERVO_PWM | Isti raspored kao kabl serva (masa, plus, signal). Koristi se samo ako servo ne radi dobro na 6.4 V sa JoyCar-ovog priključka. Tada se servo ne priključuje na JoyCar |
| Top | VBAT (preko osigurača i kratkospojnika), GND, CHARGE, FIRE, CAP_V, DISCHARGE | Raspored i vrijednosti čekaju komplet topa |

---

## 4. Veze sa ivice slota

| Kontakt | Kuda ide na našoj ploči |
|---|---|
| GND | Masa |
| 3V | Do 3.3 V naše ploče samo preko 0 Ω, ne lemi se (DNP) |
| P0 | Otpornik 10 kΩ prema masi (da se LED svjetla ne pale nasumično) |
| P1 | SERVO_PWM (RB5) |
| P2 | VBAT_SENSE (RB13) |
| P8 | Preko 0 Ω (DNP) na TRIG |
| P12 | Preko 0 Ω (DNP) na ECHO |
| P19 | SCL (RB8), mjesto za pull-up 10 kΩ prema 3.3 V (DNP) |
| P20 | SDA (RB9), mjesto za pull-up 10 kΩ prema 3.3 V (DNP) |

---

## 5. Sitnice za šemu i ploču (prijedlog)

- **Test tačke** (mali bakarni krugovi za sondu): 3.3 V, 5 V, VBAT, GND, SDA, SCL, UART_TX, UART_RX, IR_OUT, ECHO. Mnogo olakšavaju prvo oživljavanje ploče.
- **Otpornici i kondenzatori u kućištu 0805.** Dovoljno su veliki za ručno lemljenje.
- **LED:** otpornik oko 1 kΩ prema masi (struja nekoliko mA, PIC daje najviše 25 mA po nožici).
- **Taster:** prema masi, sa pull-up otpornikom 10 kΩ. Odskakivanje kontakata rješava firmware.
- **Konektori** sa razmakom 2.54 mm, osim konektora napajanja koji mora imati ključ.
- **Ivica za slot:** ploča debljine 1.6 mm, kontakti pozlaćeni (ENIG ili tvrdo zlato) i zakošena ivica, da lakše ulazi u slot. Provjeriti šta fabrika nudi.
- **Kondenzatori:** 100 nF uz svako napajanje čipa, a uz ESP i uz konektor IR senzora i veći (100 µF + 10 µF + 100 nF).

