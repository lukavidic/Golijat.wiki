# Analiza projektnih zahtjeva

Ovdje razrađujemo 4 zahtjeva iz projektnog zadatka: šta se traži, kako mislimo to uraditi i šta još ne znamo. Stranicu dopunjavamo kako saznajemo više. Sve dogovoreno se bilježi i na stranici [[Odluke i odgovori]].

## Komponente koje imamo

- **Mikrokontroler:** PIC24FJ64GA702
- **WiFi modul:** ESP8266
- **Napajanje:** 4×1.5 V AA baterije
- **Senzori za metu:**
  - **IR distance click** (MikroE, Sharp GP2Y0A60SZ0F): mjeri udaljenost 10–150 cm, analogni izlaz. Nalazi se u plastičnom kućištu na **servo motoru**, koji ga okreće.
  - **HC-SR04** (ultrazvučni): mjeri udaljenost na osnovu vremena putovanja zvuka.
- **Servo motor:** okreće IR senzor lijevo-desno
- **Elektromagnetski top:** naručuje se (šta tačno dolazi u kompletu, još ne znamo)
- **Platforma:** JoyCar autić, koji već ima svoju ploču sa drajverima motora i svoje senzore (prepreke, linija, brzina). Našom pločom mu samo šaljemo komande preko I2C.

---

## 1. Autonomno vozilo na JoyCar platformi sa upravljačkom pločom i elektromagnetskim topom

**Šta se traži:**
Pravimo svoju upravljačku ploču koja će biti "mozak" JoyCar autića, a na njoj je i elektronika za elektromagnetski top.

**Kako mislimo to uraditi:**
- Na ploči je PIC24, koji upravlja svime.
- Naša ploča se **ubada u slot na JoyCar ploči** (isti slot u koji ide micro:bit), pa ivica naše ploče mora imati oblik i kontakte kao micro:bit.
- Motori i ostala elektronika autića su na posebnoj JoyCar ploči. Naš PIC joj šalje komande preko I2C.
- Kroz slot ne ide samo I2C. Idu i drugi signali JoyCar-a (npr. senzori brzine, mjerenje napona baterije, LED svjetla). Neke od njih možemo iskoristiti, a na ostale moramo paziti da ih naša ploča ne ometa.
- Na ploči je i kolo za top: puni se kondenzator, a kad treba pucati, kondenzator se isprazni kroz zavojnicu i ona izbaci projektil.
- PIC odlučuje kad se top puni, a kad puca, i mjeri napon na kondenzatoru da zna kad je top napunjen.

**Šta još ne znamo:**
- Top se naručuje. Šta tačno dolazi u kompletu: samo cijev sa zavojnicom ili i elektronika za punjenje (kondenzator, pločica)? Da li dolazi i projektil?
- Na koliki napon se puni kondenzator za top?
- Koja je verzija naše JoyCar ploče i šta tačno ide kroz koji kontakt slota?

---

## 2. Pozicioniranje vozila i gađanje pokretne mete na suparničkom vozilu

**Šta se traži:**
Naše vozilo treba samo da pronađe protivničko vozilo, okrene se prema meti na njemu i pogodi je. Meta se kreće.

**Kako mislimo to uraditi:**
- Meta je jedini objekat na svojoj visini, a ostale prepreke su niže. Zato IR senzor (na servu) montiramo na visinu mete: sve što on vidi je meta.
- **Traženje:** vozilo stoji, a servo okreće IR senzor lijevo-desno, kao radar. Ako servo pređe cijeli opseg i ne nađe metu, vozilo se okrene za pola kruga i servo traži ponovo.
- **Okretanje prema meti:** kad IR senzor nađe metu, servo zna pod kojim uglom je ona. Vozilo se okreće prema meti, a servo se istovremeno vraća za isti ugao u suprotnu stranu, pa meta ostaje u snopu. Kad servo dođe na sredinu (0°), vozilo gleda pravo u metu, a samim tim i top. Dva načina da se ovo izvede (prvi je teži, drugi lakši):
  1. **Praćenje:** dok se vozilo okreće, servo stalno ispravlja ugao da meta ostane u snopu. Vozilo se okreće dok servo ne dođe na 0°. Prednost: ako se meta u međuvremenu pomjeri, servo je i dalje prati. Pouzdanije je za pokretnu metu, ali je kod malo složeniji.
  2. **Jednostavnija varijanta:** čim senzor nađe metu (npr. desno), servo se odmah vrati na 0°, a vozilo se okreće udesno dok senzor, sad fiksan na 0°, ponovo ne ugleda metu. Prednost: jednostavno. Mana: ako se meta za to vrijeme pomjeri, vozilo je može "preletjeti" i mora je tražiti ponovo.
- **Prilaženje:** ako je meta dalje od dometa topa, vozilo prilazi samo dok meta ne uđe u domet.
- **Potvrda i paljba:** HC-SR04 je fiksno montiran uz cijev topa i gleda pravo naprijed. Pucamo samo kad su ispunjena tri uslova: IR senzor (na sredini) vidi metu, HC-SR04 potvrdi da je meta ispred i u dometu, i top je napunjen.
- Pošto se meta kreće, ovo se stalno ponavlja.

**Ideje za poboljšanje:**
- **Traženje oko zadnjeg položaja:** kad izgubimo metu, vozilo ostaje na mjestu, a servo pravi male zamahe lijevo-desno oko ugla gdje smo je zadnji put vidjeli, svaki put malo šire. Servo je mnogo brži od cijelog auta, a meta se za kratko vrijeme ne može daleko pomjeriti.
  - **Dodatak:** ako zamasi pokriju cijeli opseg servoa, a meta se i dalje ne vidi, prelazimo na obično traženje (servo cijeli opseg, pa okret vozila za pola kruga).
- **Top uvijek napunjen:** odmah poslije ispaljivanja top se ponovo puni, i dok tražimo metu. Kad je uhvatimo, možemo odmah pucati (metak uvijek u cijevi).
- **Domet senzora i domet topa:** senzori vide dalje nego što top može dobaciti.
  - Ako je meta u dometu topa, pucamo.
  - Ako je meta dalje, prilazimo samo dok ne uđe u domet, a onda pucamo.
- **Kratka pauza prije ispaljivanja:** ako se vozilo kretalo, kad meta uđe u domet ono stane i sačeka kratko, da se umiri i hitac bude precizniji. Prije ispaljivanja još jednom provjerimo metu (2–3 očitavanja zaredom). Ako se meta u međuvremenu udaljila, ponovo prilazimo. Ako je skrenula u stranu, ponovo se okrećemo prema njoj. Ako je vozilo već stajalo, pucamo odmah.
- **Poslije ispaljivanja** ne tražimo metu ispočetka, nego je servo i dalje prati dok se top ponovo puni.

**Šta još ne znamo:**
- Kolika je tačno visina mete i kolika joj je veličina?
- Kakva su pravila (arena, broj hitaca)?
- Kako izgleda poligon: ima li zidove ili ogradu, i šta se nalazi iza ivice na visini mete (ljudi, namještaj)? IR senzor vidi do 150 cm, pa bi mogao "vidjeti" i nešto izvan poligona. Zato očitavanja dalja od veličine poligona ne smatramo metom.
- Kako se projektil ponovo stavlja u cijev: ručno ili postoji okvir za više hitaca? Ako se vraća ručno, poslije hica vozilo samo čeka, pa se strategija mijenja.
- Koji servo motor koristimo (iz JoyCar kompleta ili drugi) i koliki mu je opseg okretanja?

---

## 3. Upravljanje vozilom, kontrola kolizije i detekcija mete pomoću ToF senzora

**Šta se traži:**
Vozilo treba da se kreće, da ne udara u prepreke i da senzorom prepozna metu. Asistent je rekao da izbor senzora za metu prepuštaju nama (ne mora biti baš ToF senzor).

**Kako mislimo to uraditi:**
- Vozilo se kreće samo, bez upravljanja iz aplikacije. Naš PIC sam odlučuje kako će se vozilo kretati (naprijed, nazad, lijevo, desno, stani) i te komande šalje JoyCar ploči preko I2C, a ona pokreće motore.
- Senzori su podijeljeni u dvije grupe:
  - **Senzori JoyCar-a** (IR senzori prepreka, senzori linije, senzori brzine): služe za kretanje, izbjegavanje sudara i da vozilo ne padne sa poligona. Čitamo ih preko JoyCar ploče (I2C).
  - **Senzori za metu:**
    - **IR senzor na servu** (na visini mete): traži metu, daje ugao pod kojim je meta i približnu udaljenost do nje. Ima uzak snop, pa dobro određuje pravac.
    - **HC-SR04** (fiksan, uz cijev topa): potvrđuje da je meta tačno ispred cijevi i daje tačniju udaljenost. Linearan je i ne zavisi od boje i materijala mete, za razliku od IR senzora.
- **Ivica poligona uvijek ima prednost:** kad senzori linije vide ivicu, vozilo odmah staje i povlači se, šta god da je radilo.
- **Prepreke i protivničko vozilo:** protivničko vozilo je za senzore prepreka isto što i prepreka. Da vozilo ne bi skrenulo baš kad treba da puca:
  - prag za zaustavljanje pred preprekom mora biti manji od dometa topa, tako da vozilo puca prije nego što senzori prepreka reaguju,
  - dok je meta potvrđena ispred, prednji senzori prepreka služe samo da vozilo ne udari u nju (stane, ne skreće).

**Šta još ne znamo:**
- HC-SR04 radi na 5 V, a PIC na 3.3 V. Treba uskladiti i napajanje i ECHO signal (vidi Arhitekturu, dio Napajanje).
- IR senzor ispod 10 cm daje pogrešna očitavanja (bliski predmet izgleda kao dalek). Treba ga montirati tako da meta ne dođe tako blizu, ili to obraditi u kodu.
- Izlaz IR senzora nije linearan: napon opada sa udaljenošću po krivoj (otprilike kao 1/udaljenost). Na malim udaljenostima mjerenje je precizno, a na velikim grublje. Zato senzor kalibrišemo u firmware fazi:
  - predmet od materijala i boje kao prava meta postavljamo na poznate udaljenosti (npr. 10, 15, 20, 30 ... 150 cm),
  - na svakoj udaljenosti PIC očita ADC vrijednost više puta, uzme prosjek i pošalje ga na računar (preko debug UART konektora),
  - dobijamo tabelu "udaljenost → ADC vrijednost", koju upisujemo u firmware,
  - u radu, PIC za izmjerenu ADC vrijednost nađe dvije susjedne tačke iz tabele i između njih izračuna udaljenost (linearna interpolacija).
- HC-SR04 ima širok snop (datasheet obično navodi 15°, pa je cijeli konus oko 30°). Testom treba provjeriti da ne hvata i niže objekte.
- Ako i protivnik koristi HC-SR04, njegov ultrazvuk (ista frekvencija, 40 kHz) može pokvariti naša mjerenja. Zato se ne oslanjamo na jedno očitavanje, nego tražimo da se IR i HC-SR04 slažu i da je meta viđena više puta zaredom.
- Servo i motori prave smetnje na napajanju, pa i IR očitavanja mogu "skakati". Uzimamo prosjek više mjerenja.
- **Okretanje vozila za pola kruga:** servo okreće IR senzor samo u prednjoj polovini (oko 180°), pa ne vidi šta je iza vozila. Ako servo pređe cijeli opseg i ne nađe metu, vozilo se okrene za otprilike pola kruga da servo pretraži i drugu polovinu.
  - **Ovo okretanje ne mora biti precizno.** Svejedno je da li se vozilo okrene za 170° ili 200°, jer servo poslije toga ionako pretraži širok opseg, pa se pretrage preklapaju i meta se nađe.
  - **Zato ga radimo po vremenu:** motori se pokrenu u suprotnim smjerovima (vozilo se vrti u mjestu) određenom brzinom, i to traje unaprijed određeno vrijeme (npr. 1s). Tačno vrijeme podesimo testiranjem na poligonu.
  - **Mana:** brzina okretanja zavisi od napona baterija i podloge, pa se sa slabijim baterijama vozilo okrene manje (sporije). Ako zatreba, vrijeme se može automatski produžiti kad je napon baterije niži.
  - **Rezerva, ako zatreba veća preciznost:** senzori brzine na točkovima (disk sa 20 rupa, 20 impulsa = jedan krug točka). PIC broji impulse i iz njih zna koliko se vozilo okrenulo.
  - **Važno:** precizno okretanje prema meti ne ide po vremenu, nego preko servoa (vozilo se okreće dok servo ne dođe na 0°). Po vremenu ide samo ovo grubo okretanje kad meta nije u prednjoj polovini.

---

## 4. WiFi komunikacija sa PC/mobilnom aplikacijom

**Šta se traži:**
Aplikacija na računaru ili telefonu treba da pokrene (START) i zaustavi (STOP) vozilo i da prikazuje poruke koje vozilo šalje (log).

**Kako mislimo to uraditi:**
- Pravimo jednu aplikaciju: za PC **ili** za Android (ne obje). Biramo.
- ESP8266 je spojen na PIC i spaja se na postojeću WiFi mrežu, kao i uređaj sa aplikacijom.
- Aplikacija šalje START ili STOP, a vozilo šalje poruke tipa "meta pronađena", "top napunjen", "ispaljeno", "baterija slaba".
- STOP odmah zaustavlja vozilo i prekida punjenje topa (zbog bezbjednosti).
- **Ako se WiFi veza prekine**, vozilo prelazi u STOP (zbog bezbjednosti). Da bi vozilo uopšte primijetilo prekid, aplikacija povremeno šalje kratku poruku "tu sam" (npr. svake sekunde). Ako vozilo nekoliko sekundi ne dobije ništa, smatra da je veza prekinuta.
- Prvo se dogovorimo kako izgledaju poruke (posebna wiki stranica "Protokol poruka"). Onda se aplikacija može praviti odvojeno od ostatka.

**Šta još ne znamo:**
- Kako tačno izgledaju poruke između aplikacije i vozila (dogovaramo u timu)?

---

## Šta dalje

- Pitanja iz odjeljaka "Šta još ne znamo" pitamo asistenta ili rješavamo kroz issue-e za dokumentaciju.
- Detalji povezivanja su na stranici [[Arhitektura sistema]].
