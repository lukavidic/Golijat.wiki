# Tabela pinova

Ovdje piše tačno koja nožica PIC-a ide na koji signal, i koji konektori su na našoj ploči. Po ovoj stranici se crta šema i piše firmware. Ako se na šemi nešto premjesti, mijenja se prvo ovdje.

**Status:** dogovoreno 21.11. (izmjene u odnosu na prvi prijedlog su u dijelu 6).

**Pravila po kojima je raspored napravljen** (izvor: datasheet PIC24FJ256GA705 porodice, DS30010118E):
- I2C je fiksan: SCL1 = RB8, SDA1 = RB9. Ne može se premjestiti preko PPS (str. 4, 136).
- Programiranje: PGD1 = RB0, PGC1 = RB1, i na njima ništa drugo: bez pull-up otpornika, dioda i kondenzatora (str. 3, 32).
- Analogni signali samo na nožicama sa ADC-om (AN0 do AN9, str. 20). Stavljamo ih na RB13 do RB15, uz analogno napajanje.
- Napon od 5.5 V podnose samo RB5, RB6, RB7, RB8, RB10 i RB11 (str. 4, 126). Na njih idu TRIG i ECHO, jer linije ultrazvučnog senzora mogu biti na 5 V.
- UART, PWM za servo i Input Capture za ECHO idu preko PPS, pa moraju biti na RP nožicama: RB0 do RB15, RA0 i RA1 (str. 26, 136 do 140).
- Signali za top su na nožicama koje poslije reseta ne pokreću ništa (ulaz ili analogni ulaz), pa sigurno ostaju ulazi dok ih firmware ne postavi. Uz to imaju spoljne pull-down otpornike (Arhitektura, Bezbjednost topa). Na RA3 ne stavljamo ništa za top, jer RA3 može izbacivati takt (OSCO/CLKO) dok konfiguracija čipa nije podešena (str. 332).
- Nožice koje ostanu slobodne izvodimo na konektor kao **rezerve**, da se kasnije može nešto dodati bez nove ploče.

---

## 1. Nožice PIC24FJ64GA702 (kućište SOIC-28)

| Nožica | Ime | Signal | Smjer | Kuda ide | Zašto ova nožica |
|---|---|---|---|---|---|
| 1 | MCLR | MCLR | ulaz | Direktno na programski konektor. 470 Ω između nožice i čvora sa 10 kΩ prema 3.3 V i mjestom za 100 nF prema masi (ne lemi se) | Fiksno (str. 29, 30) |
| 2 | RA0 | TOP_AUX | izlaz | Konektor topa, rezervni signal (npr. aktivno pražnjenje), pull-down 10 kΩ | Ima RP i ADC, pa može poslužiti za šta god top zatraži |
| 3 | RA1 | REZERVA | | Konektor za proširenje | Ima RP i ADC |
| 4 | RB0 | PGD1 | | Programski konektor | Fiksno za programiranje |
| 5 | RB1 | PGC1 | | Programski konektor | Fiksno za programiranje |
| 6 | RB2 | REZERVA | | Konektor za proširenje. Mjesto za 0 Ω (ne lemi se) prema pinu EN IR senzora | Ima RP i ADC |
| 7 | RB3 | ESP_EN | izlaz | ESP-01, nožica EN (CH_PD), uz pull-up 10 kΩ | Poslije reseta je ulaz, pa pull-up drži modul uključenim |
| 8 | VSS | GND | | Masa | |
| 9 | RA2 | TOP_FIRE | izlaz | Konektor topa, uz pull-down 10 kΩ | Poslije reseta je ulaz i nema nikakvu izlaznu funkciju |
| 10 | RA3 | LED | izlaz | LED + 1 kΩ prema masi | Nema RP ni ADC. Ako izbaci takt prije podešavanja, samo LED zatreperi |
| 11 | RB4 | DEBUG_TX | izlaz | Debug konektor preko 1 kΩ (UART2 TX preko PPS) | RP nožica |
| 12 | RA4 | REZERVA | | Konektor za proširenje | Samo digitalna (nema RP ni ADC) |
| 13 | VDD | 3.3 V | | 100 nF prema masi | |
| 14 | RB5 | SERVO_PWM | izlaz | Kontakt P1 u slotu i rezervni priključak za servo (OC1 preko PPS) | RP nožica |
| 15 | RB6 | TRIG | izlaz | Kontakt P8 u slotu (preko 0 Ω) i rezervni konektor HC-SR04, pa 1 kΩ do nožice | Podnosi 5 V (linija TRIG može mirovati na 5 V, vidi Arhitektura) i ima RP |
| 16 | RB7 | ECHO | ulaz | Kontakt P12 u slotu (preko 0 Ω) i rezervni konektor HC-SR04, pa 1 kΩ do nožice (IC1 preko PPS; RB7 je i INT0) | Podnosi 5 V i ima RP |
| 17 | RB8 | SCL | | Kontakt P19 u slotu | Fiksno (I2C1) |
| 18 | RB9 | SDA | | Kontakt P20 u slotu | Fiksno (I2C1) |
| 19 | VSS | GND | | Masa | |
| 20 | VCAP | VCAP | | 10 µF keramički (X5R ili X7R, 16 V ili više) prema masi | Fiksno |
| 21 | RB10 | UART_TX | izlaz | ESP-01, nožica RXD (UART1 TX preko PPS) | RP nožica |
| 22 | RB11 | UART_RX | ulaz | ESP-01, nožica TXD, preko mjesta za otpornik (0 Ω) (UART1 RX preko PPS) | RP nožica |
| 23 | RB12 | TOP_CHARGE | izlaz | Konektor topa, uz pull-down 10 kΩ | Poslije reseta je analogni ulaz, pa sigurno ne pali punjenje |
| 24 | RB13 | VBAT_SENSE | ulaz (ADC, AN7) | Kontakt P2 u slotu (JoyCar već dijeli napon), preko 1 kΩ, uz 100 nF prema masi | ADC nožica |
| 25 | RB14 | VCAP_SENSE | ulaz (ADC, AN6) | Djelitelj napona kondenzatora topa, 1 kΩ, zaštitne diode i 100 nF | ADC nožica |
| 26 | RB15 | IR_OUT | ulaz (ADC, AN9) | Konektor IR senzora, pin OUT, uz mjesto za 100 nF prema masi | ADC nožica, najbliža analognom napajanju |
| 27 | AVSS | GND | | Masa | |
| 28 | AVDD | 3.3 V | | 100 nF između 28 i 27 | |

**Rezerve:** RB2, RA1 i RA4 na konektoru za proširenje, i RA0 (TOP_AUX) na konektoru topa. Rezerve ne podnose 5 V: signal od 5 V na njih samo preko djelitelja napona.

---

## 2. Šta firmware mora podesiti zbog ovog rasporeda

Izvor: datasheet, str. 126 do 140 (nožice i PPS) i 331 do 337 (konfiguracioni bitovi), i errata čipa (DS80000718).

| Šta | Zašto |
|---|---|
| JTAGEN isključen | Inače JTAG drži RB8 do RB11, pa ne rade I2C i UART |
| FNOSC: FRC ili FRC sa PLL-om; PLLSS: FRC; PLLMODE: ×4 (ako koristimo PLL) | Podrazumijevani izbor oscilatora na nekim revizijama čipa ne proradi, a bez kristala PLLSS mora biti FRC, inače čip stane (errata) |
| POSCMD isključen | Nemamo kristal. Inače RA2 (TOP_FIRE) i RA3 (LED) rade za kristal |
| OSCIOFCN isključen | Inače RA3 (LED) izbacuje takt |
| SOSCSEL digitalni režim | Inače RB4 (DEBUG_TX) i RA4 rade za kristal od 32 kHz |
| ALTI2C1 ne dirati | Inače I2C1 prelazi na RB5 i RB6, gdje su servo i TRIG |
| Watchdog (FWDTEN) isključen na početku | Po defaultu je uključen, pa bi se čip stalno resetovao. Uključujemo ga kad firmware bude spreman |
| ANSELA i ANSELB | Poslije reseta su analogne RA0 do RA3, RB0 do RB3, RB9 i RB12 do RB15 (str. 127, 132). Analogne ostaju samo RB13, RB14 i RB15. Sve ostale prebaciti u digitalne, **i RB9 (SDA)**, inače I2C ne radi |
| PPS | UART1 TX → RB10, UART1 RX ← RB11, UART2 TX → RB4, OC1 → RB5, IC1 ← RB7 |
| Na početku programa | TOP_CHARGE, TOP_FIRE i TOP_AUX postaviti na 0 i tek onda ih napraviti izlazima |
| Rezerve dok se ne koriste | RB2, RA1 i RA4 kao izlazi na 0 (datasheet, str. 34) |

---

## 3. Konektori na našoj ploči

Brojevi pinova su prijedlog. Bitno je da su isti na šemi i na kablu.

| Konektor | Pinovi | Napomena |
|---|---|---|
| Napajanje (sa reda pinova JoyCar-a) | 1 GND, 2 3V3, 3 5V, 4 VBAT | Konektor sa ključem (JST XH, 4 pina). Na strani JoyCar-a pojedinačne žice na pinove 3v3, 5V, V_BAT, GND. **Prije prvog utakanja ploče izmjeriti napone na kablu** |
| Ivica za slot | GND, 3V, P0, P1, P2, P8, P12, P19, P20 | Samo ovi kontakti, na mjestima kao kod micro:bit-a (40 pozicija, razmak 1.27 mm), na gornjoj strani ploče (micro:bit dokumentacija; JoyCar uputstvo, str. 35) |
| Programiranje: mikroProg | 2×5: 1 3V3, 3 PGC1, 5 PGD1, 7 MCLR, 9 i 10 GND; 2, 4, 6, 8 nespojeni | Uputstvo za mikroProg, str. 12 do 15 |
| Programiranje: PICkit | 1×6: 1 MCLR, 2 3V3, 3 GND, 4 PGD1, 5 PGC1, 6 nespojen | Na iste veze kao mikroProg. Lemi se samo konektor programatora koji koristimo. Na programatoru ne uključivati napajanje ploče |
| Debug UART | 1 TX (RB4, preko 1 kΩ), 2 GND | Na USB-UART adapter na **3.3 V** (RX adaptera na pin 1) |
| ESP-01 | Podnožje 2×4 | Pull-up 10 kΩ na EN, RST, GPIO0, GPIO2. Raspored nožica provjeriti na samom modulu prije crtanja footprinta |
| IR senzor | 1 3V3, 2 GND, 3 OUT, 4 EN | Na pločici: OUT je pin AN, EN je pin RST (MikroE). Kratkospojnici PWR SEL na 3V3. EN se ne spaja (pull-up na pločici drži senzor uključenim); prema RB2 samo mjesto za 0 Ω |
| HC-SR04 (rezervni) | 1 5V, 2 TRIG, 3 ECHO, 4 GND | Normalno se HC-SR04 utiče u JoyCar-ov priključak US. Ovaj konektor se koristi samo ako veza kroz slot ne radi; tada se skidaju 0 Ω na P8 i P12 |
| Rezervni priključak za servo | 1 GND, 2 5V, 3 SERVO_PWM | Isti raspored kao kabl serva (masa, plus, signal). Koristi se samo ako servo ne radi dobro na naponu baterija sa JoyCar-ovog priključka. Tada se servo ne priključuje na JoyCar |
| Top | VBAT (preko osigurača i kratkospojnika), GND, CHARGE, FIRE, TOP_AUX, 3V3, 5V | Konektor sa ključem. Raspored i vrijednosti čekaju komplet topa |
| Napon kondenzatora topa | CAP_V, GND | Poseban konektor, odvojen od ostalih, zbog mogućeg visokog napona |
| Proširenje | 3V3, 5V, GND, SDA, SCL, RB2, RA1, RA4 | Rezerve. I2C je magistrala, pa se kasnije može dodati senzor bez nove nožice |

---

## 4. Veze sa ivice slota

| Kontakt | Kuda ide na našoj ploči |
|---|---|
| GND | Masa |
| 3V | Do 3.3 V naše ploče samo preko 0 Ω, ne lemi se (DNP) |
| P0 | Otpornik 10 kΩ prema masi (da se LED svjetla ne pale nasumično) |
| P1 | SERVO_PWM (RB5) |
| P2 | VBAT_SENSE (RB13), preko 1 kΩ |
| P8 | 0 Ω (lemi se) → TRIG (RB6, preko 1 kΩ) |
| P12 | 0 Ω (lemi se) → ECHO (RB7, preko 1 kΩ) |
| P19 | SCL (RB8), mjesto za pull-up 10 kΩ prema 3.3 V (DNP) |
| P20 | SDA (RB9), mjesto za pull-up 10 kΩ prema 3.3 V (DNP) |

**Redoslijed na TRIG i ECHO:** kontakt u slotu → 0 Ω → čvor sa pinom rezervnog konektora HC-SR04 → 1 kΩ → PIC. Kad se 0 Ω skine, slot je odvojen, a rezervni konektor ostaje spojen na PIC.

**Nivo ECHO na P12:** PIC24 jedinicu prepoznaje tek iznad 2.64 V. Visinu impulsa mjerimo prije narudžbe ploče. Ako je preniska, HC-SR04 ide na rezervni konektor (ploča se ne mijenja).

---

## 5. Sitnice za šemu i ploču

- **Test tačke** (mali bakarni krugovi za sondu): 3.3 V, 5 V, VBAT, GND, SDA, SCL, UART_TX, UART_RX, IR_OUT, TRIG, ECHO, rezerve. Mnogo olakšavaju prvo oživljavanje ploče.
- **LED za napajanje** na 3.3 V (sa 1 kΩ). Ne troši nožicu, a odmah se vidi da ploča ima napajanje.
- **Otpornici i kondenzatori u kućištu 0805.** Dovoljno su veliki za ručno lemljenje.
- **LED:** otpornik oko 1 kΩ prema masi (struja nekoliko mA, PIC daje najviše 25 mA po nožici).
- **Konektori** sa razmakom 2.54 mm, osim konektora sa ključem (napajanje, senzori, top).
- **Ivica za slot:** ploča debljine 1.6 mm, kontakti pozlaćeni (ENIG ili tvrdo zlato) i zakošena ivica, da lakše ulazi u slot. U dijelu koji ulazi u slot nema bakra osim kontakata, ni na donjoj strani. Provjeriti šta fabrika nudi.
- **Kondenzatori:** 100 nF uz svako napajanje čipa; uz ESP 100 µF + 10 µF + 100 nF; uz konektor IR senzora 100 µF + 100 nF.

---

## 6. Izmjene u odnosu na prvi prijedlog (21.11.)

| Šta | Prije | Sada | Zašto |
|---|---|---|---|
| TRIG | RA3 | RB6, preko 1 kΩ | Linija TRIG može mirovati na 5 V, a RA3 ne podnosi 5 V |
| TOP_FIRE | RB6 | RA2 | Oslobođena RB6 za TRIG; RA2 poslije reseta ništa ne pokreće |
| LED | RA2 | RA3 | Na RA3 ne smije ništa za top (može izbacivati takt) |
| Taster START/STOP | RA1 | Izbačen, RA1 je rezerva | START/STOP ide iz aplikacije |
| IR_EN | RB2 | Izbačen, RB2 je rezerva (mjesto za 0 Ω prema EN) | Senzor radi kad EN nije spojen, a gašenje nam ne treba |
| TOP_DISCHARGE | RA0 | TOP_AUX (rezerva za top) | Komplet topa ne znamo |
| HC-SR04 | Konektor na našoj ploči | JoyCar-ov priključak US, kroz slot (P8, P12); naš konektor kao rezerva | Manje žica; veza kroz slot se provjerava mjerenjem |
| Programski konektor | Samo mikroProg | mikroProg i PICkit | Ne znamo kojim programatorom programiramo ploču |
| Debug UART | Direktno | Preko 1 kΩ | RB4 ne podnosi 5 V |
| Dodato | | Konektor za proširenje, LED za napajanje | Rezerve i lakše oživljavanje |
