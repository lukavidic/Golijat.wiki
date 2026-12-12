# Arhitektura sistema

Ovdje opisujemo od kojih dijelova (blokova) se sistem sastoji, kako ti dijelovi međusobno komuniciraju, kako ide napajanje i kako se vozilo ponaša. Stranicu dopunjavamo kako saznajemo više.

Ovo je arhitektura cijelog sistema (pretežno hardver, plus ponašanje vozila u dijelu 4). Kako je firmware iznutra podijeljen i kako izgleda aplikacija opisujemo na posebnim stranicama, kad dođemo do toga.

---

## 1. Blokovi

| Blok | Gdje se nalazi | Posao |
|---|---|---|
| **PIC24FJ64GA702** | Naša ploča | "Mozak": odlučuje šta vozilo radi |
| **ESP8266** | Naša ploča | WiFi veza sa aplikacijom |
| **IR distance click** (Sharp GP2Y0A60SZ0F) | U plastičnom kućištu na servu, na visini mete | Traženje mete i ugao pod kojim je meta |
| **Servo motor** | Na autiću, nosi IR senzor | Okreće IR senzor lijevo-desno |
| **HC-SR04** | Fiksan, nisko na prednjem dijelu vozila, gleda naprijed. Kablom utaknut u JoyCar-ov priključak US | Izbjegavanje sudara i provjera prije paljbe (da između nas i mete nema prepreke) |
| **Elektromagnetski top** | Naša ploča + cijev sa zavojnicom | Puni se i ispaljuje projektil |
| **JoyCar ploča** | Na autiću (već postoji) | Pokreće motore, napaja servo i HC-SR04 i vodi njihove signale do slota. Na svom redu pinova daje 3.3 V, 5 V i napon baterija za našu ploču |
| **Napajanje** | Baterije 4× AA | Daje struju svim dijelovima |
| **Aplikacija** | PC ili Android | START, STOP, prikaz log poruka |

## Blok dijagram

```mermaid
flowchart LR
    APP["Aplikacija<br>(PC / Android)"] <-->|"WiFi"| ESP["ESP8266<br>(ESP-01)"]
    ESP <-->|"UART: TX, RX<br>EN (reset)"| PIC["<br><b>PIC24FJ64GA702</b><br>(naša ploča)<br><br>"]
    IR["IR senzor (Sharp)<br>na servu"] -->|"ADC: udaljenost"| PIC
    PIC -->|"debug UART (TX)"| DBG["Računar<br>(USB-UART)"]
    PIC <-->|"puni, pucaj, rezerva<br>napon kondenzatora (ADC)"| TOP["Elektromagnetski<br>top"]
    PIC <-->|"slot:<br>I2C (P19, P20)<br>servo PWM (P1)<br>TRIG, ECHO (P8, P12)<br>napon baterije (P2)"| JOY["JoyCar ploča"]
    JOY -->|"drajveri"| MOT["Motori"]
    JOY -->|"PWM (SERVO 1)"| SERVO["Servo<br>(nosi IR senzor)"]
    JOY <-->|"TRIG, ECHO (US)"| HC["HC-SR04<br>(nisko, naprijed)"]
```

Strelica pokazuje smjer signala. Šta tačno ide kojom vezom piše u tabeli u dijelu 2.

**Napomena:** servo priključujemo na JoyCar-ov priključak SERVO 1 (signal od PIC-a ide kroz kontakt P1). HC-SR04 priključujemo na JoyCar-ov priključak US: JoyCar ga napaja, a TRIG i ECHO idu kroz kontakte P8 i P12 do PIC-a. Između pina E i kontakta P12 je na JoyCar ploči čip, pa zvučni test ne pokazuje vezu; da ECHO stiže na P12 provjeravamo mjerenjem ("Šta još ne znamo"). Za svaki slučaj na našoj ploči je i rezervni konektor za HC-SR04. IR senzor je jedini senzor koji se kablom priključuje direktno na našu ploču.

**Naš JoyCar nema svojih senzora** (prepreke, linija, brzina). Sve što vozilo zna o okolini zna preko IR senzora i HC-SR04. Ako kasnije dobijemo JoyCar senzore, oni se ubadaju u JoyCar ploču i čitaju preko I2C, pa se naša ploča ne mijenja.

---

## 2. Veze između blokova

| Od → Do | Preko čega | Šta se šalje |
|---|---|---|
| Aplikacija ↔ ESP8266 | WiFi (postojeća mreža) | START, STOP, log poruke |
| ESP8266 ↔ PIC | UART (dvije linije: TX PIC-a na RXD modula, TXD modula na RX PIC-a) | Iste poruke, prosljeđene PIC-u |
| PIC → ESP8266 | GPIO (ESP_EN) | Reset modula (PIC kratko spusti EN na 0) |
| PIC → računar | Debug UART (samo TX, druga UART jedinica) | Poruke za praćenje firmware-a, nezavisno od WiFi-ja |
| PIC → JoyCar ploča | I2C (kroz slot) | Komande za motore |
| JoyCar → PIC | Direktno kroz slot | Napon baterije, podijeljen (oko 2.6 V pri 6.45 V), pa je bezbjedan za PIC (kontakt P2, uključuje se kratkospojnikom BAT na JoyCar ploči) |
| IR senzor → PIC | ADC (analogni napon) | Udaljenost. Napon opada sa udaljenošću, ali ne linearno |
| PIC → servo (kroz P1 i JoyCar-ov priključak SERVO 1) | PWM, 50 Hz | Ugao: impuls 1.5 ms = sredina. Krajnje pozicije očekujemo oko 0.5 i 2.5 ms (ukupno oko 90°). Tačne granice mjerimo na našem servu |
| PIC ↔ HC-SR04 (kroz P8, P12 i JoyCar-ov priključak US) | GPIO (TRIG, ECHO) | PIC pošalje impuls na TRIG, senzor vrati impuls na ECHO čija dužina odgovara udaljenosti (mjeri se modulom Input Capture) |
| PIC → top | GPIO | "puni", "pucaj" i rezervni signal (npr. aktivno pražnjenje; stalni otpornik za pražnjenje postoji u svakom slučaju) |
| Top → PIC | ADC, preko djelitelja napona | Napon na kondenzatoru (da znamo kad je napunjen). Visok napon se ne smije dovesti direktno na PIC! |

### Kontakti slota

Imena kontakata (P0, P1...) su ista kao na micro:bit-u. Tabela je napravljena po zvaničnoj Joy-IT biblioteci za JoyCar i JoyCar uputstvu (str. 48).

**Kontakti su na gornjoj strani naše ploče.** micro:bit u JoyCar-u leži vodoravno, sa tasterima nagore, a signali su mu samo na toj strani (JoyCar uputstvo, str. 35; micro:bit dokumentacija).

| Kontakt | JoyCar ga koristi za | Šta mi radimo |
|---|---|---|
| P19, P20 | I2C (SCL, SDA): motori JoyCar-a | Koristimo |
| P1 | Servo 1 | Servo sa IR senzorom (JoyCar-ov priključak SERVO 1) |
| P13 | Servo 2 | Ne koristimo |
| P8, P12 | Ultrazvučni senzor (TRIG, ECHO) | Koristimo: HC-SR04 je u JoyCar-ovom priključku US. Kontakti idu preko 0 Ω (lemi se) i 1 kΩ do PIC-a. Ako veza kroz slot ne radi, 0 Ω se skidaju i HC-SR04 ide na naš rezervni konektor |
| P2 | Napon baterije, podijeljen (kratkospojnik BAT). Oko 2.6 V pri 6.45 V | Na ADC nožicu |
| P14, P15 | Senzori brzine, samo kod revizije 1.3 i novije | Ne koristimo, nemamo senzore brzine |
| P0 | LED svjetla (8 adresabilnih LED) | Ne koristimo. Otpornik prema masi, da se LED ne pale nasumično |
| P16 | Zvučnik (kratkospojnik SPK) | Ne koristimo. Skidamo kratkospojnik SPK |
| 3V | 3.3 V (nije potvrđeno da ga JoyCar daje) | Ne koristimo za napajanje. Do našeg 3.3 V samo preko mjesta za 0 Ω (DNP) |
| GND | Masa | Zajednička masa |
| Ostali | Ništa | Ostaju nespojeni |

**Na ivici nema kontakta za 5 V** (vidi Napajanje).

**Kontakte na ivici pravimo samo za ono što koristimo** (GND, 3V, P0, P1, P2, P8, P12, P19, P20), ali na tačno onim mjestima gdje su kod micro:bit-a. Ostala mjesta ostaju bez bakra. P0 dodajemo samo zbog otpornika prema masi za LED svjetla.

### Koliko pinova PIC-u otprilike treba

| Namjena | Broj pinova | Napomena |
|---|---|---|
| I2C prema JoyCar-u | 2 | Fiksne nožice, ne mogu se premještati |
| UART prema ESP8266 | 2 | Mogu se mapirati (PPS) |
| Debug UART (samo TX) | 1 | Druga UART jedinica PIC-a, na konektor sa 2 pina (TX, GND). Tako firmware šalje poruke na računar i dok ESP radi |
| Reset ESP8266 | 1 | Ide na nožicu EN modula (EN mora imati pull-up, inače modul ne startuje) |
| IR senzor (OUT) | 1 | OUT na ADC nožicu. EN se ne spaja: pull-up na pločici drži senzor uključenim, a gašenje nam ne treba |
| Servo | 1 | Nožica sa PWM-om (Output Compare), kroz kontakt P1 |
| HC-SR04 (TRIG, ECHO) | 2 | Kroz kontakte P8 i P12. Obje na nožice koje podnose 5 V (RB6 i RB7), preko 1 kΩ. ECHO se mjeri modulom Input Capture |
| Top (puni, pucaj, napon, rezerva) | 4 | Napon na ADC nožicu |
| Napon baterije (kroz slot, P2) | 1 | ADC nožica. Za log "baterija slaba" |
| Programiranje (ICSP: PGC1, PGD1) | 2 | Plus MCLR, koja ionako ima svoju nožicu |
| LED za debug | 1 | |
| Rezerve | 3 | Na konektor za proširenje, za ono što zatreba kasnije |
| **Ukupno** | **21** | Od 21 slobodne nožice |

PIC24FJ64GA702 ima 28 nožica, ali je 7 zauzeto napajanjem, VCAP-om i MCLR-om, pa za ulaze/izlaze ostaje 21. Taster START/STOP nismo stavili (START/STOP ide iz aplikacije), a ni EN za IR senzor, pa ostaju **tri rezervne nožice** i jedna rezervna za top. Tačan raspored je na stranici [[Tabela pinova]]. Raspored zavisi i od slota: signal koji ide kroz slot mora doći na tačno određen kontakt (I2C na P19 i P20, servo na P1, napon baterije na P2).

---

## 3. Napajanje

> Ovo je plan iz novembra. Kako je napajanje na kraju urađeno na ploči (R30/R31, JP1, top sa svojim baterijama) piše na stranicama [[Šema]] i [[Konektori i kratkospojnici]].

**Šta dolazi kroz slot:** od napona samo **3V** i **GND**. **Kontakta za 5 V na ivici micro:bit-a nema** (micro:bit dokumentacija za ivični konektor; isto pokazuje i Joy-IT pregledni dijagram JoyCar ploče). Uz to, nije potvrđeno da li JoyCar na kontakt 3V daje napon ili ga očekuje od micro:bit-a. Zato kontakt 3V ne koristimo za napajanje.

**Plan: napajanje kablom sa reda pinova JoyCar ploče, bez regulatora na našoj ploči.** Na tom redu pinova očekujemo 3.3 V, 5 V i oko 6.4 V (izmjeriti, vidi "Šta još ne znamo").
- Kabl sa 4 žice ide sa reda pinova JoyCar ploče (pinovi **3v3, 5V, V_BAT, GND**, JoyCar uputstvo, str. 32) na **konektor napajanja naše ploče**.
- **3.3 V** (pin 3v3): PIC, ESP i IR senzor. Izmjeriti da li ostaje stabilan dok rade ESP i motori.
- **5 V** (pin 5V): samo rezervni priključci (za HC-SR04 i servo), konektor topa i konektor za proširenje. HC-SR04 normalno napaja JoyCar preko priključka US.
- **V_BAT**: samo top, preko osigurača i kratkospojnika kojim se top može odvojiti.
- **Servo** ostaje na JoyCar-ovom priključku SERVO 1 (signal kroz P1). Napaja ga JoyCar.
- Red pinova je iza JoyCar-ovog prekidača, pa se cijela naša ploča pali i gasi JoyCar-ovim prekidačem.

```mermaid
flowchart TD
    BAT["Baterije 4× AA (~6 V)"] --> SW["Prekidač JoyCar ploče"]
    SW --> JOY["JoyCar ploča"]
    JOY --> MOT["Motori (preko I2C komandi)"]
    JOY --> SERVO["Servo (priključak SERVO 1, napon V_BAT)"]
    JOY -->|"kabl sa reda pinova: 3v3, 5V, V_BAT, GND"| IN["Konektor napajanja naše ploče"]
    IN -->|"3.3 V"| PIC[PIC24]
    IN -->|"3.3 V"| ESP[ESP8266]
    IN -->|"3.3 V"| IR["IR senzor (Sharp)"]
    JOY -->|"priključak US, 5 V"| HC["HC-SR04"]
    IN -->|"5 V"| RES["Rezervni priključci (HC-SR04, servo)"]
    IN -->|"V_BAT, preko osigurača i kratkospojnika"| BOOST["Kolo za punjenje topa"]
    BOOST --> CAP["Kondenzator topa (visok napon)"]
```

**Na šta pazimo:**
- Masa (GND) naše ploče i JoyCar ploče je zajednička (kroz slot i kroz kabl), inače I2C neće raditi.
- **Konektor napajanja mora imati ključ** (ne smije se moći okrenuti naopako), npr. JST XH sa 4 pina. Okrenut kabl bi doveo V_BAT na 3.3 V i uništio PIC i ESP. Na strani JoyCar-a su pojedinačne žice, pa se mogu zamijeniti: žice različitih boja i označene, i **prije prvog utakanja ploče izmjeriti napone na našem kraju kabla**.
- **Rezervno mjesto za naš regulator 3.3 V** (ne lemi se): ako se pokaže da JoyCar-ov 3.3 V ne drži ESP i IR senzor, zalemi se LDO (ulaz sa V_BAT), a veza sa JoyCar-ovim 3.3 V se prekine skidanjem otpornika 0 Ω. Nikad oba istovremeno.
- **Kontakt 3V u slotu** vodimo do 3.3 V naše ploče samo preko mjesta za otpornik 0 Ω, koji se **ne lemi** (DNP). Tako dva izvora od 3.3 V nikad ne rade jedan protiv drugog, a vezu možemo napraviti kasnije ako zatreba.
- **Struja sa pina 3v3** još nije izmjerena. Naša ploča u prosjeku vuče oko 125 mA (ESP 80 mA, IR senzor 33 mA, PIC oko 10 mA), a u kratkim naletima i do oko 500 mA (ESP pri slanju, IR dioda u impulsima). Zato **uz ESP (100 µF + 10 µF + 100 nF) i uz priključak IR senzora (100 µF + 100 nF) idu veliki kondenzatori**. Oni pokrivaju kratke nalete.
- **Pull-up otpornici na I2C:** očekujemo da ih JoyCar ploča ima (SDA i SCL u mirovanju na 3.3 V). Na našoj ploči ostavljamo mjesta za dva pull-up otpornika, ali ih **ne lemimo** (DNP). Provjeriti na našem JoyCar-u.
- **IR senzor** radi na 3.3 V (oba kratkospojnika PWR SEL na pločici su na strani 3V3, provjereno 20.11.). Zato je njegov izlaz bezbjedan za PIC.
- **Servo** dobija sa priključka SERVO 1 napon baterija, oko 6.4 V sa novim baterijama. Datasheet SG90 navodi radni napon 4.8 V (prodavci 4.8 do 6 V), pa je 6.4 V iznad toga. JoyCar je priključak ipak napravio upravo za servo iz svog kompleta. Pratiti da li se servo grije ili čudno ponaša. Za svaki slučaj na našoj ploči ostavljamo **rezervni priključak za servo** (signal sa PIC-a, 5 V, GND), pa se servo može prebaciti na 5 V bez nove ploče (Tabela pinova, dio 3). Signal od 3.3 V sa PIC-a servo prihvata.
- **HC-SR04** dobija 5 V sa JoyCar-ovog priključka US. Očekujemo da ECHO na kontaktu P12 dolazi kao oko 3.3 V (prolazi kroz čip na JoyCar ploči), a da linija TRIG (P8) miruje na oko 5 V kad je senzor utaknut. Zato **i TRIG i ECHO idu na nožice PIC-a koje podnose 5 V** (RB6, RB7), preko otpornika od 1 kΩ u seriji, a **na ECHO ne stavljamo djelitelj napona** (signal od 3.3 V bi pao ispod praga jedinice). PIC24 jedinicu sigurno prepoznaje tek iznad 2.64 V (0.8 × 3.3 V), pa visinu ECHO impulsa na P12 mjerimo prije narudžbe ploče. Ako je preniska, HC-SR04 se prebacuje na rezervni konektor na našoj ploči (tamo ECHO dolazi kao 5 V, koje RB7 podnosi). Pošto PIC i HC-SR04 dobijaju napajanje sa JoyCar-a, iza istog prekidača, ne može se desiti da HC-SR04 radi, a PIC nema napajanje.
- **Boost za top** možda dolazi uz top. Ako pločica za punjenje dolazi u kompletu, na našoj ploči je ne pravimo.
- **Baterije dijelimo sa motorima i servom.** Kad motori kreću, servo se okreće i top se puni u isto vrijeme, napon može kratko pasti i resetovati PIC ili ESP. Zato top punimo samo dok vozilo stoji (firmware).
- **Napon baterije** čitamo sa kontakta P2 (JoyCar ga dijeli: oko 2.6 V pri 6.45 V) i šaljemo log "baterija slaba".

### Bezbjednost topa (obavezno na šemi)
- **Osigurač i kratkospojnik na napajanju topa.** Osigurač štiti baterije i ploču ako se u topu napravi kratak spoj. Kratkospojnikom se top fizički odvoji od napajanja, npr. dok se ispituje ostatak vozila.
- **Otpornik za pražnjenje kondenzatora, stalno spojen, i to na samom kondenzatoru (na topu).** Kad se vozilo ugasi, PIC više ne radi i ne može isprazniti kondenzator. Samo stalno spojen otpornik ga sigurno isprazni. Na našoj ploči ne bi pomogao: kad se kabl izvuče, kondenzator bi ostao napunjen. Aktivno pražnjenje (preko PIC-a, signal TOP_AUX) može biti dodatak, ali ne i jedina zaštita.
- **Pull-down otpornici na signalima "puni", "pucaj" i rezervnom signalu topa.** Dok se PIC pali, resetuje ili programira, njegove nožice "plutaju". Bez pull-down otpornika top bi mogao sam početi da se puni ili čak opaliti.
- **Signal "pucaj" sa PIC-a je 3.3 V i male struje.** Element za okidanje (MOSFET ili tiristor) mora se tim signalom sigurno uključiti. Ako ne može, između ide drajver (tranzistor). Biramo ga kad saznamo šta dolazi uz top.
- **Zaštita ADC ulaza za napon kondenzatora:** osim djelitelja, otpornik 1 kΩ i dvostruka Schottky dioda (prema 3.3 V i prema masi) na ulazu PIC-a, za slučaj da djelitelj zakaže ili je pogrešno izabran. Zener dioda od 3.3 V nije dobra, jer pušta struju već ispod 3.3 V i kvari mjerenje.
- **Napon kondenzatora ima svoj konektor**, odvojen od signala topa. Ako je napon visok, djelitelj je bolje staviti na strani topa, pa kroz kabl ide samo napon ispod 3.3 V.
- **Dio pod visokim naponom** je na ploči fizički odvojen od ostatka, sa većim razmakom između vodova, i jasno označen.
- **Velike struje topa** (pražnjenje kroz zavojnicu) vode se posebnim, širokim vodovima (napajanje topa najmanje 1.5 mm), da ne prolaze ispod PIC-a i ESP-a i ne ometaju ih.

**Ako ne smijemo top napajati sa JoyCar baterija:** top dobija **posebne baterije** i svoj boost. Ostatak ploče se napaja kao i do sada.

---

## 4. Stanja vozila

Vozilo je uvijek u tačno jednom stanju i prelazi u drugo kad se nešto desi. Imamo samo dva senzora: IR senzor na servu (meta) i HC-SR04 (sudar i provjera prije paljbe).

```mermaid
stateDiagram-v2
    [*] --> STOP
    STOP --> TRAZENJE: START iz aplikacije
    TRAZENJE --> OKRETANJE: IR senzor našao metu
    TRAZENJE --> PREMJESTANJE: cijeli krug pretražen, mete nema
    PREMJESTANJE --> TRAZENJE: odvezao se kratko naprijed
    OKRETANJE --> PRILAZENJE: poravnato, meta van dometa
    OKRETANJE --> PAUZA: poravnato, meta u dometu
    PRILAZENJE --> PAUZA: meta ušla u domet ili protivnik tik ispred
    PRILAZENJE --> OKRETANJE: meta skrenula u stranu
    PAUZA --> PALJBA: svi uslovi za paljbu ispunjeni
    PAUZA --> PRILAZENJE: meta se udaljila van dometa
    PAUZA --> OKRETANJE: meta skrenula u stranu
    PALJBA --> PAUZA: ispaljeno, top se puni, servo prati metu
    OKRETANJE --> TRAZENJE: izgubio metu
    PRILAZENJE --> TRAZENJE: izgubio metu
    PAUZA --> TRAZENJE: izgubio metu
    PRILAZENJE --> IZBJEGAVANJE: HC-SR04 javio prepreku
    PREMJESTANJE --> IZBJEGAVANJE: HC-SR04 javio prepreku
    IZBJEGAVANJE --> TRAZENJE: prepreka izbjegnuta
```

**Pravila koja važe uvijek (nisu nacrtana da dijagram ne bude zbrkan):**
- **STOP** iz aplikacije ili **prekid WiFi veze** vodi u stanje STOP iz bilo kog stanja.
- **Za sudar HC-SR04 gledamo samo dok vozilo vozi naprijed** (PRILAŽENJE, PREMJEŠTANJE i kratka vožnja naprijed u IZBJEGAVANJU). Dok vozilo stoji ili se okreće u mjestu, ne može ni u šta udariti. Ako HC-SR04 javi nešto bliže od granice (npr. 20 cm, podešava se testiranjem):
  - ako IR senzor (servo na sredini) u isto vrijeme vidi metu na otprilike istoj udaljenosti, to je **protivničko vozilo**: vozilo stane i prelazi u PAUZA,
  - inače je to **prepreka**: vozilo prelazi u IZBJEGAVANJE.
- **Ivica poligona:** ako je ivica zid ili ograda, HC-SR04 je vidi kao prepreku (pravilo iznad). Ako je ivica linija na podu ili ivica stola, ne vidimo je (pitanje za asistenta, vidi Analiza, dio 3).
- **Unazad vozimo samo kratko i po vremenu**, jer pozadi nemamo senzor.
- **Greška** (npr. top se ne napuni u očekivanom vremenu) vodi u stanje STOP, uz log poruku.
- **Po uključenju i poslije svakog reseta** PIC prvo šalje JoyCar ploči komandu da motori stanu. JoyCar ploča pamti zadnju komandu, pa bi poslije reseta PIC-a motori inače nastavili da rade. Iz istog razloga uključujemo watchdog: ako se program zaglavi, PIC se sam resetuje i vozilo stane.

| Stanje | Šta vozilo radi |
|---|---|
| **STOP** | Stoji, top se ne puni i kondenzator se prazni. Čeka START. U ovom stanju je i odmah po uključenju, dok se ESP ne spoji na WiFi i ne stigne START. |
| **TRAŽENJE** | Vozilo stoji, servo okreće IR senzor. Ako je meta upravo izgubljena, servo prvo pravi male zamahe oko zadnjeg ugla. Servo pokriva samo oko 90° (SG90, očekivano; izmjeriti na našem servu). Ako pređe cijeli opseg bez mete, vozilo se okrene za malo manje od četvrt kruga (po vremenu) i traži ponovo. Kad pretraži cijeli krug (oko 4 okreta) bez mete, prelazi u PREMJEŠTANJE. Kad ugleda metu, servo pređe preko nje i odredi joj sredinu. Objekat mnogo širi od mete (zid) ne smatra metom. Top se puni. |
| **PREMJEŠTANJE** | Vozi kratko naprijed (po vremenu, npr. 1–2 s), da metu traži sa novog mjesta. HC-SR04 pazi na sudar. |
| **OKRETANJE** | Vozilo se okreće u mjestu prema sredini mete. Kad je servo na sredini (0°) i gleda u sredinu mete, vozilo je poravnato. |
| **PRILAŽENJE** | Vozi prema meti dok ne uđe u domet topa. Servo i dalje prati metu, HC-SR04 pazi na sudar. |
| **PAUZA** | Stane, sačeka kratko da se umiri i provjeri uslove za paljbu 2–3 puta zaredom: IR na sredini vidi sredinu mete, meta je u dometu, HC-SR04 ne pokazuje ništa bitno bliže od mete. Ako top još nije napunjen, ostaje ovdje i prati metu. |
| **PALJBA** | Ispali projektil i pošalje log poruku. |
| **IZBJEGAVANJE** | Stane, kratko se povuče unazad (po vremenu), okreće se u mjestu dok HC-SR04 ne pokaže slobodan put (najduže oko pola kruga), pa kratko odveze naprijed, da se ne vrati na isto mjesto. Ima prednost nad svim stanjima osim STOP. |

U svakom stanju vozilo šalje log poruke aplikaciji (npr. "meta pronađena", "ispaljeno", "baterija slaba").

**Napomena:** ako se ispostavi da se projektil u cijev vraća ručno, poslije stanja PALJBA dodajemo stanje ČEKANJE (vozilo stoji dok neko ne vrati projektil).

---

## Šta još ne znamo

- **Kako je označena ivica poligona** (zid, linija na podu, ivica stola)? Bez senzora linije vidimo samo zid ili ogradu (Analiza, dio 3).
- **Da li mreža fakulteta dozvoljava da telefon/računar i vozilo razgovaraju** (izolacija klijenata)? Provjeriti čim proradi ESP (Analiza, dio 4).
- Smijemo li napon JoyCar baterija dovesti kablom direktno na našu ploču, ili top treba posebne baterije?
- Koje baterije koristimo: alkalne ili punjive? (bitno za punjenje topa i za napon na servu)
- **Šta izmjeriti na našem JoyCar-u prije narudžbe ploče** (multimetrom, oko 15 minuta):
  - napone na redu pinova (očekujemo 3.3 V, 5 V i oko 6.4 V) i da li 3.3 V ostaje stabilan dok rade ESP i motori,
  - **V_BAT na redu pinova sa prekidačem na OFF: mora biti 0 V** (inače bi top ostao pod naponom i kad je vozilo ugašeno),
  - pull-up otpornike na I2C: JoyCar uključen, prazan slot, napon na SDA i SCL (P20 i P19) prema GND; oko 3.3 V znači da postoje,
  - **da li ECHO stiže na P12:** HC-SR04 u priključak US, EasyPIC ulaz preko 1 kΩ na P12, TRIG preko 1 kΩ na P8 (oba su izvedena i na red pinova), HC-SR04 test program. Zvučni test tu ne pomaže, jer je između pina E i P12 čip,
  - **visinu ECHO impulsa na P12** (osciloskopom ili ADC-om): treba biti bar oko 2.9 V. PIC24 jedinicu prepoznaje tek od 2.64 V, a dsPIC na EasyPIC-u već od oko 2.3 V, pa to što test radi na EasyPIC-u nije dovoljan dokaz,
  - napon na P8 u mirovanju sa utaknutim senzorom (očekujemo oko 5 V),
  - napon na P2 (kratkospojnik na BAT; očekujemo oko 2.6 V pri 6.4 V),
  - motore preko I2C sa EasyPIC-a (adresa 0x70), točkovi u zraku,
  - napon na priključku SERVO 1 (očekujemo napon baterija),
  - da li JoyCar daje napon na kontakt 3V u slotu,
  - mjere slota i prostora oko njega (koliko visoko i široko smije biti ono što stoji na našoj ploči).
- Koji servo koristimo, koliki mu je opseg (očekujemo oko 90°) i podnosi li 6.4 V sa priključka SERVO 1?
- Šta dolazi u kompletu topa, na koji napon se puni kondenzator i kako se projektil vraća u cijev?

- Gdje se ploča fabrikuje i koja su ograničenja (broj slojeva, najmanja širina vodova, debljina ploče i pozlaćeni ivični kontakti zbog slota)?
- Dobijamo li komponente (konektori, PIC u kom kućištu, ESP modul) od fakulteta ili ih naručujemo sami, i koliko traje nabavka?

## Šta dalje

- **Tabela pinova** je na posebnoj stranici [[Tabela pinova]] (dogovorena 21.11.). Sljedeće **biramo komponente**.
- Zatim crtamo **električnu šemu**, pa **štampanu ploču**. Sve osim topa se može crtati odmah. Za top na šemu idu konektori i zaštita (osigurač, kratkospojnik, pull-down, djelitelj sa zaštitom); otpornik za pražnjenje je na samom kondenzatoru topa, a vrijednosti se upisuju kad stigne komplet. Ploča ide u fabrikaciju okvirno do kraja novembra.
- **Stanje 10.12.:** šema i PCB su gotovi, a Gerberi i BOM poslani na narudžbu. Opis ploče je na stranici [[Upravljačka ploča]].
