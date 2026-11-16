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
| **HC-SR04** | Fiksan, uz cijev topa, gleda naprijed | Udaljenost do mete prije paljbe (potvrda da je u dometu) |
| **Elektromagnetski top** | Naša ploča + cijev sa zavojnicom | Puni se i ispaljuje projektil |
| **JoyCar ploča** | Na autiću (već postoji) | Pokreće motore i čita senzore JoyCar-a. Ima priključke za servo i ultrazvučni senzor |
| **Senzori JoyCar-a** (prepreke, linija, brzina) | Na autiću (već postoje) | Izbjegavanje sudara, ivica poligona, mjerenje okretanja |
| **Napajanje** | Baterije 4× AA | Daje struju svim dijelovima |
| **Aplikacija** | PC ili Android | START, STOP, prikaz log poruka |

## Blok dijagram

```mermaid
flowchart LR
    APP["Aplikacija (PC/Android)"] <-->|WiFi| ESP[ESP8266]
    ESP <-->|UART| PIC[PIC24FJ64GA702]
    IR["IR senzor (Sharp)"] -->|"ADC: udaljenost"| PIC
    PIC -->|"GPIO: EN"| IR
    PIC -->|"PWM: ugao"| SERVO[Servo motor]
    SERVO -. nosi .-> IR
    HC["HC-SR04 (uz cijev)"] <-->|"GPIO: TRIG, ECHO"| PIC
    PIC -->|"GPIO: puni, pucaj, prazni"| TOP[Elektromagnetski top]
    TOP -->|"ADC: napon kondenzatora (preko djelitelja)"| PIC
    PIC <-->|"I2C kroz slot"| JOY[JoyCar ploča]
    JOY --> MOT[Motori]
    JSEN["Senzori JoyCar-a (prepreke, linija, brzina)"] --> JOY
```

**Napomena:** servo i HC-SR04 mogu biti priključeni i na JoyCar-ove priključke. Tada njihovi signali idu od PIC-a kroz slot (servo: kontakt P1 ili P13, HC-SR04: P8 za TRIG i P12 za ECHO), a napaja ih JoyCar ploča.

---

## 2. Veze između blokova

| Od → Do | Preko čega | Šta se šalje |
|---|---|---|
| Aplikacija ↔ ESP8266 | WiFi (postojeća mreža) | START, STOP, log poruke |
| ESP8266 ↔ PIC | UART | Iste poruke, prosljeđene PIC-u |
| PIC → JoyCar ploča | I2C (kroz slot) | Komande za motore |
| JoyCar ploča → PIC | I2C (kroz slot) | Stanje senzora JoyCar-a (prepreke, linija) |
| JoyCar → PIC | I2C (kroz slot) | Senzori brzine: kod starije revizije JoyCar-a (≤ 1.2) idu preko IO expandera, pa ih čitamo preko I2C-a bez dodatnih nožica. Kod revizije 1.3 i novije idu direktno kroz slot (kontakti P14 i P15) |
| JoyCar → PIC | Direktno kroz slot | Napon baterije, podijeljen oko 2.8 puta, pa je bezbjedan za PIC (kontakt P2, uključuje se kratkospojnikom BAT na JoyCar ploči) |
| IR senzor → PIC | ADC (analogni napon) | Udaljenost. Napon opada sa udaljenošću, ali ne linearno |
| PIC → IR senzor | GPIO (EN) | Uključivanje senzora (može i trajno na 3.3 V) |
| PIC → servo | PWM, 50 Hz | Ugao: impuls ~1 ms = jedna krajnja pozicija, ~1.5 ms = sredina, ~2 ms = druga krajnja pozicija |
| PIC ↔ HC-SR04 | GPIO (TRIG, ECHO) | PIC pošalje impuls na TRIG, senzor vrati impuls na ECHO čija dužina odgovara udaljenosti (mjeri se modulom Input Capture) |
| PIC → top | GPIO | "puni", "pucaj" i, opciono, "prazni" (brže aktivno pražnjenje; stalni otpornik za pražnjenje postoji u svakom slučaju) |
| Top → PIC | ADC, preko djelitelja napona | Napon na kondenzatoru (da znamo kad je napunjen). Visok napon se ne smije dovesti direktno na PIC! |

### Kontakti slota

Imena kontakata (P0, P1...) su ista kao na micro:bit-u. Tabela je napravljena po zvaničnoj Joy-IT biblioteci za JoyCar. Detalji su na stranici Bilješke JoyCar.

**Kontakti su na gornjoj strani naše ploče.** micro:bit u JoyCar-u leži vodoravno, sa tasterima nagore, a signali su mu samo na toj strani (Bilješke JoyCar, dio 3).

| Kontakt | JoyCar ga koristi za | Šta mi radimo |
|---|---|---|
| P19, P20 | I2C (SCL, SDA): motori i senzori JoyCar-a | Koristimo |
| P1 | Servo 1 | Servo sa IR senzorom, ako ga priključimo na JoyCar |
| P13 | Servo 2 | Ne koristimo |
| P8, P12 | Ultrazvučni senzor (TRIG, ECHO) | HC-SR04, ako ga priključimo na JoyCar |
| P2 | Napon baterije, podijeljen oko 2.8 puta (kratkospojnik BAT) | Opciono, na ADC nožicu |
| P14, P15 | Senzori brzine, samo kod revizije 1.3 i novije | Zavisi od revizije |
| P0 | LED svjetla (8 adresabilnih LED) | Ne koristimo. Otpornik prema masi, da se LED ne pale nasumično |
| P16 | Zvučnik (kratkospojnik SPK) | Ne koristimo. Skidamo kratkospojnik SPK |
| 3V | 3.3 V sa JoyCar ploče (provjeriti) | Ne spajamo sa našim LDO-om (vidi Napajanje) |
| GND | Masa | Zajednička masa |
| Ostali | Ništa | Ostaju nespojeni |

### Koliko pinova PIC-u otprilike treba

| Namjena | Broj pinova | Napomena |
|---|---|---|
| I2C prema JoyCar-u | 2 | Fiksne nožice, ne mogu se premještati |
| UART prema ESP8266 | 2 | Mogu se mapirati (PPS) |
| Reset ESP8266 | 1 | Preporučeno. Ide na nožicu EN modula (Bilješke ESP8266, dio 4) |
| IR senzor (OUT, EN) | 2 | OUT mora na ADC nožicu, EN opciono |
| Servo | 1 | Nožica sa PWM-om (Output Compare / MCCP) |
| HC-SR04 (TRIG, ECHO) | 2 | ECHO na nožicu sa Input Capture, 5 V tolerantnu ili preko djelitelja |
| Top (puni, pucaj, napon, prazni) | 3–4 | Napon na ADC nožicu |
| Senzori brzine | 0 | Kod starije revizije JoyCar-a idu preko I2C-a (IO expander) |
| Napon baterije (kroz slot) | 1 | Opciono, ADC nožica |
| Programiranje (ICSP: PGEC, PGED) | 2 | Plus MCLR, koja ionako ima svoju nožicu |
| LED za debug | 1 | |
| Konektor za debug (UART linije prema ESP-u izvedene na pinove) | 0 | Iste nožice kao UART prema ESP-u. Ako je ESP u podnožju, izvadimo ga i preko USB-UART adaptera razgovaramo sa PIC-om direktno sa računara. Mnogo olakšava testiranje firmware-a. |
| **Ukupno** | **oko 15–18** | |

**Pretpostavka:** imamo stariju reviziju JoyCar ploče (≤ 1.2). Provjeravamo na donjoj strani ploče (issue za JoyCar). Ako je revizija 1.3 ili novija, senzori brzine idu direktno kroz slot, pa za njih trebaju 2 nožice.

PIC24FJ64GA702 ima 28 nožica, ali je oko 7 zauzeto napajanjem, VCAP-om i MCLR-om, pa za ulaze/izlaze ostaje oko 21. **Pinova je dovoljno, ali tijesno.** Zato prvo planiramo obavezne, a opcione dodajemo ako ostane mjesta. Tačan raspored pravimo u tabeli pinova, kad budu gotovi issue-i za PIC i JoyCar. Raspored zavisi i od slota: signal koji ide kroz slot mora doći na tačno određen kontakt (npr. I2C, ili servo na P1 ili P13).

---

## 3. Napajanje

Kroz slot (micro:bit ivicu) vjerovatno stiže samo 3.3 V, i to iz malog JoyCar regulatora koji je pravljen za micro:bit (provjeravamo u issue-u za JoyCar). Zato je ideja da napon baterija (~6 V) dovedemo **posebnim kablom** na našu ploču i iz njega napravimo sve napone koji nam trebaju. Slot koristimo za I2C, signale JoyCar-a i zajedničku masu.

Napon baterija ne moramo uzimati sa same stezaljke za baterije: JoyCar ploča ima red pinova na kojem su izvedeni V_BAT i GND (Bilješke JoyCar, dio 4). Kratak kabl sa tih pinova je najjednostavnije rješenje. Prije toga izmjeriti da li je V_BAT iza prekidača JoyCar-a.

```mermaid
flowchart TD
    BAT["Baterije 4× AA (~6 V), kablom na našu ploču"] --> REG3["LDO 3.3 V"]
    BAT --> SERVO["Servo motor (direktno sa baterija)"]
    BAT --> HCP["5 V za HC-SR04 (vidi napomenu)"]
    BAT --> BOOST["Kolo za punjenje topa (podiže napon)"]
    REG3 --> PIC[PIC24]
    REG3 --> ESP[ESP8266]
    REG3 --> IR["IR senzor (Sharp)"]
    HCP --> HC[HC-SR04]
    BOOST --> CAP["Kondenzator topa (visok napon)"]
```

Dijagram prikazuje varijantu u kojoj sve napajamo sami. Ako servo i HC-SR04 priključimo na JoyCar-ove priključke, njih napaja JoyCar ploča, pa ta dva dijela na našoj ploči ne trebaju.

**Na šta pazimo:**
- Masa (GND) naše ploče i JoyCar ploče mora biti zajednička (kroz slot), inače I2C neće raditi.
- **Pull-up otpornici na I2C:** micro:bit ih ima na sebi (4.7 kΩ), pa je moguće da ih JoyCar ploča nema. Zato na našoj ploči ostavljamo mjesta za dva pull-up otpornika prema 3.3 V. Lemimo ih ako se pokaže da ih JoyCar nema. Bez njih I2C ne radi, a time ni motori.
- **Kontakt 3V na slotu:** preko njega JoyCar ploča napaja micro:bit sa 3.3 V. Taj kontakt i izlaz našeg LDO-a nikad ne spajamo zajedno, jer bi dva regulatora radila jedan protiv drugog. Koristimo ili jedno ili drugo: u glavnom planu naš LDO (kontakt 3V ostaje nespojen), a u planu B kontakt 3V (bez našeg LDO-a).
- **Regulator za 3.3 V** treba izdržati oko 1 A: proizvođač za ESP8266 traži izvor od 500 mA, a IR senzor vuče kratke nalete preko 300 mA (Bilješke ESP8266, dio 3; Bilješke IR senzor, dio 2). Treba da bude u kućištu koje podnosi malo toplote.
- **Regulator mora imati mali pad napona** (tip "low dropout"). Baterije pod opterećenjem padnu na oko 4.8 V i niže. Regulator kojem treba više od 1 V razlike između ulaza i izlaza tada više ne bi davao 3.3 V, pa bi se ESP i PIC resetovali. Pri izboru gledati podatak "dropout voltage" na struji od 1 A.
- **IR senzor** radi na 3.3 V (oba kratkospojnika PWR SEL na pločici moraju biti na strani 3V3; provjeriti na našoj pločici, vidi Bilješke IR senzor, dio 8). Zato je njegov izlaz bezbjedan za PIC i ne treba nikakvo prilagođenje.
- **Servo** se napaja direktno sa baterija (obično radi na 4.8–6 V) i pri pokretanju vuče i nekoliko stotina mA. Signal sa PIC-a je 3.3 V, što servo uglavnom prihvata. JoyCar ploča ima dva priključka za servo. Ako ga priključimo tamo, napaja ga JoyCar (kojim naponom, provjeravamo na šemi).
- **5 V za HC-SR04 je problem.** 4× AA alkalne baterije pod opterećenjem brzo padnu na oko 4.8 V, pa LDO za 5 V veći dio vremena ne bi davao 5 V. Sa punjivim baterijama (4 × 1.2 V) ne bi radio nikad. Mogućnosti:
  - **JoyCar-ov priključak za ultrazvučni senzor.** JoyCar ploča ga napaja, a signali idu kroz slot. Na šemi provjeravamo kojim naponom ga napaja i da li prilagođava ECHO signal.
  - **HC-SR04P**, verzija koja radi na 3.3 V. Nema 5 V i nema problema sa ECHO signalom.
  - mali boost na 5 V na našoj ploči.
- Ako HC-SR04 radi na 5 V, njegov ECHO signal je 5 V, pa ga treba prilagoditi (djelitelj napona) ili koristiti 5 V tolerantnu nožicu PIC-a.
- **Boost za top** možda dolazi uz top. Ako pločica za punjenje dolazi u kompletu, na našoj ploči je ne pravimo.
- **Baterije dijelimo sa motorima i servom.** Kad motori kreću, servo se okreće i top se puni u isto vrijeme, napon može kratko pasti i resetovati PIC ili ESP. Zato:
  - na ulaz napajanja naše ploče stavljamo veće kondenzatore (nekoliko stotina µF),
  - u firmware-u izbjegavamo punjenje topa baš dok motori kreću.
- **Napon baterije** možemo mjeriti (JoyCar ima mjerenje napona baterije kroz slot) i slati log "baterija slaba".
- **Ulaz napajanja na našoj ploči:**
  - **zaštita od obrnutog polariteta** (dioda ili P-MOSFET), jer se kabl lako ukopča naopako, a to bi uništilo ploču,
  - po mogućnosti **osigurač** (top i motori vuku velike struje),
  - napon uzimamo **iza prekidača JoyCar-a** (ili stavljamo svoj prekidač). Inače bi naša ploča i top ostali pod naponom i kad se JoyCar ugasi.

### Bezbjednost topa (obavezno na šemi)
- **Otpornik za pražnjenje kondenzatora, stalno spojen.** Kad se vozilo ugasi, PIC više ne radi i ne može isprazniti kondenzator. Samo stalno spojen otpornik ga sigurno isprazni. Aktivno pražnjenje (preko PIC-a) može biti dodatak, ali ne i jedina zaštita.
- **Pull-down otpornici na signalima "puni" i "pucaj".** Dok se PIC pali, resetuje ili programira, njegove nožice "plutaju". Bez pull-down otpornika top bi mogao sam početi da se puni ili čak opaliti.
- **Signal "pucaj" sa PIC-a je 3.3 V i male struje.** Element za okidanje (MOSFET ili tiristor) mora se tim signalom sigurno uključiti. Ako ne može, između ide drajver (tranzistor). Biramo ga kad saznamo šta dolazi uz top.
- **Dio pod visokim naponom** je na ploči fizički odvojen od ostatka, sa većim razmakom između vodova, i jasno označen.
- **Velike struje topa** (pražnjenje kroz zavojnicu) vode se posebnim, širokim vodovima, da ne prolaze ispod PIC-a i ESP-a i ne ometaju ih.

**Plan B (ako ne smijemo dovesti kabl sa JoyCar baterija):**
- PIC, ESP i IR senzor napajamo sa 3.3 V iz slota (ako JoyCar izdrži struju).
- Top dobija **posebne baterije** i svoj boost.
- Za HC-SR04 koristimo HC-SR04P (radi na 3.3 V) ili JoyCar-ov priključak za ultrazvučni senzor.

---

## 4. Stanja vozila

Vozilo je uvijek u tačno jednom stanju i prelazi u drugo kad se nešto desi.

```mermaid
stateDiagram-v2
    [*] --> STOP
    STOP --> TRAZENJE: START iz aplikacije
    TRAZENJE --> OKRETANJE: IR senzor našao metu
    OKRETANJE --> PRILAZENJE: poravnato, meta van dometa
    OKRETANJE --> PAUZA: poravnato, meta u dometu
    PRILAZENJE --> PAUZA: meta ušla u domet
    PRILAZENJE --> OKRETANJE: meta skrenula u stranu
    PAUZA --> PALJBA: oba senzora potvrdila metu i top napunjen
    PAUZA --> PRILAZENJE: meta se udaljila van dometa
    PAUZA --> OKRETANJE: meta skrenula u stranu
    PALJBA --> PAUZA: ispaljeno, top se puni, servo prati metu
    OKRETANJE --> TRAZENJE: izgubio metu
    PRILAZENJE --> TRAZENJE: izgubio metu
    PAUZA --> TRAZENJE: izgubio metu
    IZBJEGAVANJE --> TRAZENJE: ivica / prepreka izbjegnuta
```

**Pravila koja važe uvijek (nisu nacrtana da dijagram ne bude zbrkan):**
- **STOP** iz aplikacije ili **prekid WiFi veze** vodi u stanje STOP iz bilo kog stanja.
- **Ivica poligona** vodi u stanje IZBJEGAVANJE iz bilo kog stanja osim STOP.
- **Prepreka** (koja nije meta) vodi u stanje IZBJEGAVANJE samo dok vozilo vozi naprijed (npr. u stanju PRILAŽENJE). Dok vozilo stoji ili se okreće u mjestu, senzori prepreka se ne uzimaju u obzir.
- **Greška** (npr. top se ne napuni u očekivanom vremenu) vodi u stanje STOP, uz log poruku.
- **Po uključenju i poslije svakog reseta** PIC prvo šalje JoyCar ploči komandu da motori stanu. JoyCar ploča pamti zadnju komandu, pa bi poslije reseta PIC-a motori inače nastavili da rade. Iz istog razloga uključujemo watchdog: ako se program zaglavi, PIC se sam resetuje i vozilo stane.

| Stanje | Šta vozilo radi |
|---|---|
| **STOP** | Stoji, top se ne puni i kondenzator se prazni. Čeka START. U ovom stanju je i odmah po uključenju, dok se ESP ne spoji na WiFi i ne stigne START. |
| **TRAŽENJE** | Vozilo stoji, servo okreće IR senzor. Ako je meta upravo izgubljena, servo prvo pravi male zamahe oko zadnjeg ugla. Ako pređe cijeli opseg bez mete, vozilo se okrene za pola kruga i traži ponovo. Kad ugleda metu, servo pređe preko nje i odredi joj sredinu. Top se puni. |
| **OKRETANJE** | Vozilo se okreće prema sredini mete. Kad je servo na sredini (0°) i gleda u sredinu mete, vozilo je poravnato. |
| **PRILAŽENJE** | Vozi prema meti dok ne uđe u domet topa. Servo i dalje prati metu. |
| **PAUZA** | Stane, sačeka kratko da se umiri i provjeri metu 2–3 puta zaredom (IR na sredini vidi sredinu mete, HC-SR04 mjeri da je u dometu). Ako top još nije napunjen, ostaje ovdje i prati metu. |
| **PALJBA** | Ispali projektil i pošalje log poruku. |
| **IZBJEGAVANJE** | Stane, povuče se od ivice ili prepreke, okrene se u stranu i odveze kratko naprijed, da se ne vrati na isto mjesto. Ima prednost nad svim ostalim. |

U svakom stanju vozilo šalje log poruke aplikaciji (npr. "meta pronađena", "ispaljeno", "baterija slaba").

**Napomena:** ako se ispostavi da se projektil u cijev vraća ručno, poslije stanja PALJBA dodajemo stanje ČEKANJE (vozilo stoji dok neko ne vrati projektil).

---

## Šta još ne znamo

- Smijemo li napon JoyCar baterija dovesti kablom direktno na našu ploču, ili top treba posebne baterije?
- Koje baterije koristimo: alkalne ili punjive? (bitno zbog 5 V za HC-SR04)
- Šta piše na JoyCar šemi za našu reviziju ploče: koje napone pravi regulator, šta ide kroz koji kontakt slota (I2C, senzori brzine, napon baterije, ultrazvučni senzor, servo), koliko struje može dati kontakt 3V i da li postoje pull-up otpornici na I2C?
- Koji servo koristimo (iz JoyCar kompleta ili drugi) i kojim naponom ga napaja JoyCar-ov priključak?
- HC-SR04 priključujemo na našu ploču (onda rješavamo 5 V) ili na JoyCar-ov konektor za ultrazvučni senzor? Možemo li dobiti HC-SR04P?
- Šta dolazi u kompletu topa, na koji napon se puni kondenzator i kako se projektil vraća u cijev?

- U kojem alatu crtamo šemu i ploču, gdje se ploča fabrikuje i koja su ograničenja (broj slojeva, najmanja širina vodova, debljina ploče i pozlaćeni ivični kontakti zbog slota)?
- Dobijamo li komponente (LDO, konektori, PIC u kom kućištu, ESP modul) od fakulteta ili ih naručujemo sami, i koliko traje nabavka?

## Šta dalje

- Kad saznamo odgovore, pravimo **tabelu pinova** (koji pin PIC-a ide na šta) i **tabelu potrošnje** (koliko struje vuče koji dio, zbog LDO-a i baterija), pa **biramo komponente**.
- Zatim crtamo **električnu šemu**, pa **štampanu ploču**. Ploča ide u fabrikaciju okvirno do kraja novembra.
