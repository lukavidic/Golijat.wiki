# Analiza projektnih zahtjeva

Ovdje razrađujemo 4 zahtjeva iz projektnog zadatka: šta se traži, kako mislimo to uraditi i šta još ne znamo. Ovo je prva verzija i dopunjavaćemo je kako budemo saznavali više.

## Komponente koje imamo

- **Mikrokontroler:** PIC24FJ64GA702
- **WiFi modul:** ESP8266
- **Napajanje:** 4×1.5 AA baterije
- **Senzor za metu:** HC-SR04 (ultrazvučni ToF senzor) + eventualno jedan IR senzor
- **Platforma:** JoyCar autić, koji već ima svoju ploču sa drajverima motora i svoje senzore (prepreke, linija, brzina). Našom pločom mu samo šaljemo komande preko I2C.

---

## 1. Autonomno vozilo na JoyCar platformi sa upravljačkom pločom i elektromagnetskim topom

**Šta se traži:**
Pravimo svoju upravljačku ploču koja će biti "mozak" JoyCar autića, a na njoj je i elektronika za elektromagnetski top.

**Kako mislimo to uraditi:**
- Na ploči je PIC24, koji upravlja svime.
- Naša ploča se **ubada u slot na JoyCar ploči** (isti slot u koji ide micro:bit), pa ivica naše ploče mora imati oblik i kontakte kao micro:bit.
- Motori i ostala elektronika autića su na posebnoj JoyCar ploči. Naš PIC joj šalje komande preko I2C.
- Na ploči je i kolo za top: puni se kondenzator, a kad treba pucati, kondenzator se isprazni kroz zavojnicu i ona izbaci projektil.
- PIC odlučuje kad se top puni, a kad puca.

**Šta još ne znamo:**
- Top se naručuje. Šta tačno dolazi u kompletu: samo cijev sa zavojnicom ili i elektronika za punjenje (kondenzator, pločica)? Da li dolazi i projektil?
- Na koliki napon se puni kondenzator za top?

---

## 2. Pozicioniranje vozila i gađanje pokretne mete na suparničkom vozilu

**Šta se traži:**
Naše vozilo treba samo da pronađe protivničko vozilo, okrene se prema meti na njemu i pogodi je. Meta se kreće.

**Kako mislimo to uraditi:**
- Meta je jedini objekat na svojoj visini, a ostale prepreke su niže. Zato senzor za metu montiramo na visinu mete: sve što on vidi je meta.
- Vozilo se okreće u mjestu dok senzor za metu ne uhvati metu.
- Kad je nađe, okrene se prema njoj i približi na udaljenost sa koje top može pogoditi.
- Puca samo kad je top napunjen i meta je ispred.
- Pošto se meta kreće, ovo se stalno ponavlja.

**Ideje za poboljšanje:**
- **Traženje na osnovu zadnjeg položaja:** kad izgubimo metu, ne pravimo cijeli krug. Umjesto toga tražimo je malim manevrima cijelog auta lijevo-desno oko mjesta gdje smo je zadnji put vidjeli, svaki put malo šire. Pošto se meta ne može daleko pomjeriti za kratko vrijeme, ovako je brže ponovo nađemo.
  - **Dodatak:** ako se manevri prošire do preko 90° na svaku stranu, a meta se i dalje ne vidi, nema smisla ići u nedogled sa manevrima pa vozilo ponovo okreće u krug(360°) dok je ne nađe.
  - Na početku, dok vozilo još nijednom nije vidjelo metu, odmah se okreće u krug.
- **Top uvijek napunjen:** odmah poslije ispaljivanja top se ponovo puni, i dok tražimo metu. Kad je uhvatimo, možemo odmah pucati.(metak uvijek u cijevi)
- **Domet senzora i domet topa:** senzor vidi dalje nego što top može dobaciti.
  - Ako je meta u dometu topa, pucamo.
  - Ako je meta dalje, prilazimo samo dok ne uđe u domet, a onda pucamo.
- **Kratka pauza prije ispaljivanja:** ako se vozilo kretalo, kad meta uđe u domet ono stane i sačeka kratko, da se umiri i hitac bude precizniji. Prije ispaljivanja još jednom provjerimo da je meta i dalje ispred i u dometu (2–3 očitavanja zaredom). Ako jeste, pucamo. Ako nije, vraćamo se na traženje. Ako je vozilo već stajalo, pucamo odmah.

**Šta još ne znamo:**
- Kolika je tačno visina mete i kolika joj je veličina?
- Kakva su pravila (arena, broj hitaca)?

---

## 3. Upravljanje vozilom, kontrola kolizije i detekcija mete pomoću ToF senzora

**Šta se traži:**
Vozilo treba da se kreće, da ne udara u prepreke i da senzorom prepozna metu.

**Kako mislimo to uraditi:**
- Vozilo se kreće samo, bez upravljanja iz aplikacije. Naš PIC sam odlučuje kako će se vozilo kretati (naprijed, nazad, lijevo, desno, stani) i te komande šalje JoyCar ploči preko I2C, a ona pokreće motore.
- Senzori su podijeljeni u dvije grupe:
  - **Senzori JoyCar-a** (IR senzori prepreka, senzori linije, senzori brzine): služe za kretanje, izbjegavanje sudara i da vozilo ne padne sa poligona. Čitamo ih preko JoyCar ploče (I2C).
  - **HC-SR04 (naš ToF senzor):** montiran na visini mete, služi za detekciju mete i mjerenje udaljenosti do nje. Ako dobijemo i IR senzor, on pomaže u detekciji mete.
- Ako je prepreka preblizu ili je vozilo na ivici poligona, vozilo staje ili skreće.

**Šta još ne znamo:**
- Da li dobijamo IR senzor i koji?
- HC-SR04 radi na 5 V, a PIC na 3.3 V, pa to treba uskladiti.
- HC-SR04 "gleda" u širokom konusu (oko 30°). Testom treba provjeriti da na većoj udaljenosti ne hvata i niže objekte.

---

## 4. WiFi komunikacija sa PC/mobilnom aplikacijom

**Šta se traži:**
Aplikacija na računaru ili telefonu treba da pokrene (START) i zaustavi (STOP) vozilo i da prikazuje poruke koje vozilo šalje (log).

**Kako mislimo to uraditi:**
- Pravimo jednu aplikaciju: za PC **ili** za Android (ne obje). Biramo.
- ESP8266 je spojen na PIC i spaja se na postojeću WiFi mrežu, kao i uređaj sa aplikacijom.
- Aplikacija šalje START ili STOP, a vozilo šalje poruke tipa "meta pronađena" ili "top napunjen".
- STOP odmah zaustavlja vozilo i prekida punjenje topa (zbog bezbjednosti).
- Prvo se dogovorimo kako izgledaju poruke. Onda se aplikacija može praviti odvojeno od ostatka.

**Šta još ne znamo:**
- Kako tačno izgledaju poruke između aplikacije i vozila (dogovaramo u timu)?

---

## Šta dalje

- Pitanja iz odjeljaka "Šta još ne znamo" pitamo asistenta.
- Sljedeća stranica je **Arhitektura sistema** (blok šema: šta je s čim povezano).
