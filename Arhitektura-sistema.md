# Arhitektura sistema

Ovdje opisujemo od kojih dijelova (blokova) se sistem sastoji, kako ti dijelovi međusobno komuniciraju, kako ide napajanje i kako se vozilo ponaša. Ovo je prva verzija i dopunjavaćemo je.

---

## 1. Blokovi

| Blok | Gdje se nalazi | Posao |
|---|---|---|
| **PIC24FJ64GA702** | Naša ploča | "Mozak": odlučuje šta vozilo radi |
| **ESP8266** | Naša ploča | WiFi veza sa aplikacijom |
| **HC-SR04 (ToF senzor)** | Na visini mete, spojen na našu ploču | Detekcija mete i mjerenje udaljenosti do nje |
| **IR senzor (opciono)** | Na visini mete, spojen na našu ploču | Pomoć u detekciji mete |
| **Elektromagnetski top** | Naša ploča + cijev sa zavojnicom | Puni se i ispaljuje projektil |
| **JoyCar ploča** | Na autiću (već postoji) | Pokreće motore i čita senzore JoyCar-a |
| **Senzori JoyCar-a** (prepreke, linija, brzina) | Na autiću (već postoje) | Izbjegavanje sudara, ivica poligona |
| **Napajanje** | Baterije 4× AA | Daje struju svim dijelovima |
| **Aplikacija** | PC ili Android | START, STOP, prikaz log poruka |

## Blok dijagram

```mermaid
flowchart LR
    APP["Aplikacija (PC/Android)"] <-->|WiFi| ESP[ESP8266]
    ESP <-->|UART| PIC[PIC24FJ64GA702]
    HC["HC-SR04 (meta)"] <-->|"GPIO: TRIG, ECHO"| PIC
    IR["IR senzor (opciono)"] -.->|"zavisi od senzora"| PIC
    PIC -->|"GPIO: puni, pucaj"| TOP[Elektromagnetski top]
    TOP -->|"ADC: napon kondenzatora"| PIC
    PIC <-->|"I2C kroz slot"| JOY[JoyCar ploča]
    JOY --> MOT[Motori]
    JSEN["Senzori JoyCar-a (prepreke, linija, brzina)"] --> JOY
```

---

## 2. Veze između blokova

| Od → Do | Preko čega | Šta se šalje |
|---|---|---|
| Aplikacija ↔ ESP8266 | WiFi (postojeća mreža) | START, STOP, log poruke |
| ESP8266 ↔ PIC | UART | Iste poruke, prosljeđene PIC-u |
| PIC → JoyCar ploča | I2C (kroz slot) | Komande za motore |
| JoyCar ploča → PIC | I2C (kroz slot) | Stanje senzora JoyCar-a (prepreke, linija, brzina) |
| PIC ↔ HC-SR04 | GPIO (TRIG, ECHO) | PIC pošalje impuls na TRIG, senzor vrati impuls na ECHO čija dužina odgovara udaljenosti |
| IR senzor → PIC | Zavisi od senzora (ADC ili I2C) | Udaljenost ili "vidi/ne vidi" |
| PIC → top | GPIO | "puni" i "pucaj" |
| Top → PIC | ADC | Napon na kondenzatoru (da znamo kad je napunjen) |

### Koliko pinova PIC-u otprilike treba

| Namjena | Broj pinova |
|---|---|
| I2C prema JoyCar-u | 2 |
| UART prema ESP8266 | 2 |
| HC-SR04 (TRIG, ECHO) | 2 |
| IR senzor (opciono) | 1 |
| Top (puni, pucaj, napon) | 3 |
| Programiranje (ICSP) | 3 |
| LED za debug | 1 |
| **Ukupno** | **oko 14** |

PIC24FJ64GA702 ima 28 nožica, pa pinova ima dovoljno.

---

## 3. Napajanje

Kroz slot (micro:bit ivicu) stiže samo 3.3 V, i to iz malog JoyCar regulatora koji je pravljen za micro:bit. Zato je ideja da napon baterija (~6 V) dovedemo **posebnim kablom** na našu ploču i iz njega napravimo sve napone koji nam trebaju. Slot koristimo samo za I2C i zajedničku masu.

```mermaid
flowchart TD
    BAT["Baterije 4× AA (~6 V), kablom na našu ploču"] --> REG3["LDO 3.3 V"]
    BAT --> REG5["LDO 5 V"]
    BAT --> BOOST["Kolo za punjenje topa (podiže napon)"]
    REG3 --> PIC[PIC24]
    REG3 --> ESP[ESP8266]
    REG5 --> HC[HC-SR04]
    BOOST --> CAP["Kondenzator topa (visok napon)"]
```

**Na šta pazimo:**
- Masa (GND) naše ploče i JoyCar ploče mora biti zajednička (kroz slot), inače I2C neće raditi.
- **LDO za 3.3 V** treba izdržati bar oko 500 mA (zbog ESP8266) i biti u kućištu koje podnosi malo toplote.
- **LDO za 5 V** treba imati što manji dropout, da radi i kad se baterije isprazne.
- **Boost za top** možda dolazi uz top. Ako pločica za punjenje dolazi u kompletu, na našoj ploči ostaju samo dva LDO-a.
- LDO za 5 V treba na ulazu bar oko 5.2–5.3 V. Kad se baterije isprazne, HC-SR04 može dobiti manje od 5 V. Ako to bude problem, rješenje je HC-SR04P (verzija koja radi na 3.3 V).
- PIC i ESP8266 rade na 3.3 V, a HC-SR04 na 5 V. ECHO signal sa HC-SR04 je 5 V, pa ga treba prilagoditi za ulaz PIC-a (ili koristiti pin koji podnosi 5 V).
- ESP8266 povremeno vuče dosta struje (kad šalje preko WiFi-ja).
- Punjenje topa vuče najviše struje. Napajanje mora biti takvo da se PIC i ESP ne resetuju dok se top puni.

---

## 4. Stanja vozila

Vozilo je uvijek u tačno jednom stanju i prelazi u drugo kad se nešto desi.

```mermaid
stateDiagram-v2
    [*] --> STOP
    STOP --> TRAZENJE: START iz aplikacije
    TRAZENJE --> PRILAZENJE: vidi metu, van dometa topa
    TRAZENJE --> PAUZA: vidi metu, u dometu topa
    PRILAZENJE --> PAUZA: meta ušla u domet
    PRILAZENJE --> TRAZENJE: izgubio metu
    PAUZA --> PALJBA: meta potvrđena i top napunjen
    PAUZA --> TRAZENJE: izgubio metu
    PALJBA --> TRAZENJE: ispaljeno, top se ponovo puni
```

**STOP komanda iz aplikacije vodi u stanje STOP iz bilo kog stanja.**

| Stanje | Šta vozilo radi |
|---|---|
| **STOP** | Stoji, top se ne puni i kondenzator se prazni. Čeka START. |
| **TRAŽENJE** | Traži metu: na početku okretanjem u krug, a kad je izgubi, malim zamasima oko zadnjeg položaja (pa u krug ako zamasi ne pomognu). Top se puni. |
| **PRILAŽENJE** | Vozi prema meti dok ne uđe u domet topa. Senzori JoyCar-a paze na prepreke i ivicu poligona. |
| **PAUZA** | Stane, sačeka kratko da se umiri i provjeri metu 2–3 puta zaredom. |
| **PALJBA** | Ispali projektil i pošalje log poruku. |

U svakom stanju vozilo šalje log poruke aplikaciji (npr. "meta pronađena", "ispaljeno").

---

## Šta još ne znamo

- Smijemo li napon baterija dovesti kablom direktno na našu ploču?
- Koji tačno kontakti na micro:bit ivici su GND, SCL i SDA (raspored za našu ivicu)?
- HC-SR04 priključujemo na našu ploču, onda sami pravimo 5 V preko LDO? 
- Da li dobijamo IR senzor, koji i kako se povezuje (analogni izlaz ili I2C)?
- Šta dolazi u kompletu topa i na koji napon se puni kondenzator?

## Šta dalje

- Kad saznamo odgovore, pravimo **tabelu pinova** (koji pin PIC-a ide na šta).
- Zatim crtamo **električnu šemu**.
