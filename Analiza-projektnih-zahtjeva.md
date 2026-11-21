# Analiza projektnih zahtjeva

Ovdje razrađujemo 4 zahtjeva iz projektnog zadatka: šta se traži, kako mislimo to uraditi i šta još ne znamo. Stranicu dopunjavamo kako saznajemo više. Sve dogovoreno se bilježi i na stranici [[Odluke i odgovori]].

## Komponente koje imamo

- **Mikrokontroler:** PIC24FJ64GA702
- **WiFi modul:** ESP8266
- **Napajanje:** 4×1.5 V AA baterije
- **Senzori (samo ova dva):**
  - **IR distance click** (MikroE, Sharp GP2Y0A60SZ0F): mjeri udaljenost 10–150 cm po datasheet-u, a metu očekujemo da pouzdano vidi do oko 80 cm (izmjeriti). Analogni izlaz. Nalazi se u plastičnom kućištu na **servo motoru**, koji ga okreće. Služi za traženje mete i nišanjenje.
  - **HC-SR04** (ultrazvučni): mjeri udaljenost na osnovu vremena putovanja zvuka. Fiksan je i gleda naprijed. Služi za izbjegavanje sudara i za provjeru prije paljbe.
- **Servo motor:** okreće IR senzor lijevo-desno
- **Elektromagnetski top:** naručuje se (šta tačno dolazi u kompletu, još ne znamo)
- **Platforma:** JoyCar autić sa svojom pločom na kojoj su drajveri motora. Našom pločom mu samo šaljemo komande preko I2C. JoyCar ploča ima i gotove priključke za dva servo motora i za ultrazvučni senzor.
- **Naš JoyCar nema nijedan svoj senzor** (ni senzore prepreka, ni senzore linije, ni senzore brzine). Sve što vozilo "vidi", vidi preko naša dva senzora: IR senzora na servu i HC-SR04.

---

## 1. Autonomno vozilo na JoyCar platformi sa upravljačkom pločom i elektromagnetskim topom

**Šta se traži:**
Pravimo svoju upravljačku ploču koja će biti "mozak" JoyCar autića, a na njoj je i elektronika za elektromagnetski top.

**Kako mislimo to uraditi:**
- Na ploči je PIC24, koji upravlja svime.
- Naša ploča se **ubada u slot na JoyCar ploči** (isti slot u koji ide micro:bit), pa ivica naše ploče mora imati oblik i kontakte kao micro:bit.
- Kod micro:bit-a signali su samo na prednjoj strani ivice (strana sa LED diodama). Na zadnjoj strani spojeno je samo pet velikih kontakata (0, 1, 2, 3V, GND). Zato kontakti na našoj ploči moraju biti na pravoj strani i istim redom. Ako ih okrenemo, svi signali bi bili u ogledalu.
- Motori i ostala elektronika autića su na posebnoj JoyCar ploči. Naš PIC joj šalje komande preko I2C.
- Kroz slot ne ide samo I2C. Idu i drugi signali JoyCar-a: servo (kontakti P1 i P13), ultrazvučni senzor (P8 i P12), mjerenje napona baterije, LED svjetla. Neke od njih možemo iskoristiti, a na ostale moramo paziti da ih naša ploča ne ometa. (P1, P8... su imena kontakata slota, ista kao na micro:bit-u.) Cijeli spisak je u tabeli "Kontakti slota" na stranici [[Arhitektura sistema]].
- **Od napona kroz slot dolazi samo 3.3 V** (kontakt 3V) i masa. Kontakta za 5 V na ivici micro:bit-a nema. 3.3 V, 5 V i napon baterija (V_BAT) postoje na redu pinova JoyCar ploče. **Zato napajanje dovodimo kablom sa 4 žice sa tog reda pinova (3v3, 5V, V_BAT, GND)**, bez regulatora na našoj ploči. Detalji su u [[Arhitektura sistema]], dio Napajanje.
- **Servo** priključujemo na JoyCar-ov priključak SERVO 1 (signal kroz kontakt P1). Napaja ga JoyCar.
- **HC-SR04** priključujemo na JoyCar-ov priključak US. JoyCar ga napaja, a TRIG i ECHO idu kroz kontakte P8 i P12 u slotu do PIC-a, bez dodatnih žica. Između pina E i kontakta P12 je na JoyCar ploči čip, pa zvučni test ne pokazuje vezu; da ECHO stiže na P12 provjeravamo mjerenjem. Na našoj ploči je za svaki slučaj i rezervni konektor za HC-SR04 (5 V, TRIG, ECHO, GND).
- Na ploči je i kolo za top: puni se kondenzator, a kad treba pucati, kondenzator se isprazni kroz zavojnicu i ona izbaci projektil.
- PIC odlučuje kad se top puni, a kad puca, i mjeri napon na kondenzatoru da zna kad je top napunjen.

**Šta još ne znamo:**
- Top se naručuje. Šta tačno dolazi u kompletu: samo cijev sa zavojnicom ili i elektronika za punjenje (kondenzator, pločica)? Da li dolazi i projektil?
- Na koliki napon se puni kondenzator za top?
- Koja je revizija naše JoyCar ploče? (Šta ide kroz koji kontakt slota i na kojoj su strani kontakti, znamo: vidi Arhitektura, tabela "Kontakti slota".)
- Koliko struje mogu dati 3v3 i 5V sa reda pinova JoyCar-a? Očekujemo 3.3 V, 5 V i oko 6.4 V. Izmjeriti napone, i da li 3.3 V ostaje stabilan dok rade ESP i motori.

---

## 2. Pozicioniranje vozila i gađanje pokretne mete na suparničkom vozilu

**Šta se traži:**
Naše vozilo treba samo da pronađe protivničko vozilo, okrene se prema meti na njemu i pogodi je. Meta se kreće.

**Kako mislimo to uraditi:**
- Meta je jedini objekat na svojoj visini, a ostale prepreke su niže. Zato IR senzor (na servu) montiramo na visinu mete: sve što on vidi je meta. Izuzetak je zid ili ograda poligona, ako postoji (vidi dio 3).
- **Traženje:** vozilo stoji, a servo okreće IR senzor lijevo-desno, kao radar. Servo SG90 iz JoyCar kompleta okreće se samo oko 90° (oko 45° lijevo i desno; očekivano, provjeriti na našem servu). Zato servo pokriva samo četvrtinu kruga oko vozila. Ako servo pređe cijeli opseg i ne nađe metu, vozilo se okrene za malo manje od četvrt kruga i servo traži ponovo, dok se ne pretraži cijeli krug (oko 4 okreta). Ako mete nema ni tada, ona je dalje nego što IR senzor pouzdano vidi (očekujemo oko 80 cm), pa se vozilo kratko odveze naprijed na novo mjesto i traži ispočetka. Dok vozi, HC-SR04 pazi na sudar (dio 3).
- **Sredina mete:** IR senzor ima uzak snop, pa metu prvo ugleda na njenoj ivici. Zato servo nastavi preko mete i zapamti ugao na kojem se meta pojavila i ugao na kojem je nestala. Sredina mete je na pola između ta dva ugla. Ciljamo u sredinu, a ne u ivicu.
- **Okretanje prema meti:** kad znamo ugao sredine mete, vozilo se okreće prema njoj, a servo se istovremeno vraća za isti ugao u suprotnu stranu, pa meta ostaje u snopu. Kad servo dođe na sredinu (0°), vozilo gleda pravo u metu, a samim tim i top. Dva načina da se ovo izvede (prvi je teži, drugi lakši):
  1. **Praćenje:** dok se vozilo okreće, servo stalno ispravlja ugao da meta ostane u snopu. Vozilo se okreće dok servo ne dođe na 0°. Prednost: ako se meta u međuvremenu pomjeri, servo je i dalje prati. Pouzdanije je za pokretnu metu, ali je kod složeniji: senzor ima samo jedan snop, pa kad izgubi metu ne zna na koju stranu je otišla. Zato servo mora stalno praviti male zamahe preko ivica mete.
  2. **Jednostavnija varijanta:** kad senzor nađe metu (npr. desno), servo se vrati na 0°, a vozilo se okreće udesno dok senzor, sad fiksan na 0°, ponovo ne ugleda metu. Prednost: jednostavno. Mana: ako se meta za to vrijeme pomjeri, vozilo je može "preletjeti" i mora je tražiti ponovo.
  - **Počinjemo od jednostavnije varijante (2).** Praćenje (1) dodajemo kad osnovno radi.
- **Fino poravnanje:** kad vozilo stane, servo malim zamahom ponovo nađe obje ivice i sredinu mete. Ako sredina nije na 0° (uz malu toleranciju), vozilo se još malo okrene.
- **Prilaženje:** ako je meta dalje od dometa topa, vozilo prilazi samo dok meta ne uđe u domet. Dok vozi, HC-SR04 pazi na sudar (dio 3).
- **Potvrda i paljba:** pucamo samo kad su ispunjeni svi uslovi:
  - IR senzor (servo na sredini) vidi sredinu mete 2–3 puta zaredom,
  - IR senzor mjeri da je meta u dometu topa,
  - top je napunjen,
  - HC-SR04 ne pokazuje ništa bitno bliže od mete, tj. između nas i mete nema prepreke. HC-SR04 je nisko na prednjem dijelu vozila (dio 3), pa vidi tijelo protivničkog vozila otprilike na istoj udaljenosti kao metu. Koliko je "bitno bliže" podešavamo testiranjem.

  Pravac daje samo IR senzor. HC-SR04 ima širok snop, pa ne određuje pravac, samo udaljenost.
- **Servo i cijev u istoj liniji:** osa serva treba biti tačno iznad (ili ispod) cijevi topa. Ako je servo pomjeren u stranu, senzor i cijev ne gledaju u istu tačku, pa promašujemo za taj razmak. Sredinu serva (0°) fino podešavamo u firmware-u, testiranjem.
- **Domet topa određujemo probnim gađanjem:** projektil u letu pada, i to više što je meta dalje. Zato "domet topa" nije koliko daleko projektil dobaci, nego do koje udaljenosti još pogađa metu na njenoj visini. Probnim gađanjem podešavamo i nagib cijevi, jer cijev nije na istoj visini kao IR senzor.
- Pošto se meta kreće, ovo se stalno ponavlja.

**Ideje za poboljšanje:**
- **Traženje oko zadnjeg položaja:** kad izgubimo metu, vozilo ostaje na mjestu, a servo pravi male zamahe lijevo-desno oko ugla gdje smo je zadnji put vidjeli, svaki put malo šire. Servo je mnogo brži od cijelog auta, a meta se za kratko vrijeme ne može daleko pomjeriti.
  - **Dodatak:** ako zamasi pokriju cijeli opseg servoa, a meta se i dalje ne vidi, prelazimo na obično traženje (servo cijeli opseg, pa okret vozila za četvrt kruga).
- **Top uvijek napunjen:** odmah poslije ispaljivanja top se ponovo puni, i dok tražimo metu. Kad je uhvatimo, možemo odmah pucati (metak uvijek u cijevi).
- **Domet senzora i domet topa:** domet topa još ne znamo. Ako je kraći od dometa IR senzora (oko 80 cm):
  - Ako je meta u dometu topa, pucamo.
  - Ako je meta dalje, prilazimo samo dok ne uđe u domet, a onda pucamo.
- **Kratka pauza prije ispaljivanja:** ako se vozilo kretalo, kad meta uđe u domet ono stane i sačeka kratko, da se umiri i hitac bude precizniji. Prije ispaljivanja još jednom provjerimo metu (2–3 očitavanja zaredom). Ako se meta u međuvremenu udaljila, ponovo prilazimo. Ako je skrenula u stranu, ponovo se okrećemo prema njoj. Ako je vozilo već stajalo, pucamo odmah.
- **Poslije ispaljivanja** ne tražimo metu ispočetka, nego je servo i dalje prati dok se top ponovo puni.

**Šta još ne znamo:**
- Kolika je tačno visina mete i kolika joj je veličina?
- Kakva su pravila (arena, broj hitaca)?
- Kako izgleda poligon: ima li zidove ili ogradu, i šta se nalazi iza ivice na visini mete (ljudi, namještaj)? IR senzor vidi do oko 80 cm (po datasheet-u i do 150 cm), pa bi mogao "vidjeti" i nešto izvan poligona. Zato očitavanja dalja od veličine poligona ne smatramo metom.
- Kako je označena ivica poligona? Ovo je sada najvažnije pitanje, vidi dio 3.
- Gdje se na našem vozilu montira naša meta (protivnik gađa nas) i kolika je? Na istoj je visini kao naš IR senzor, pa ga može zaklanjati, ili je senzor može vidjeti i zamijeniti za protivnika.
- Kolika je brzina projektila, tj. koliko pada u letu? (saznajemo probnim gađanjem kad top stigne)
- Kako se projektil ponovo stavlja u cijev: ručno ili postoji okvir za više hitaca? Ako se vraća ručno, poslije hica vozilo samo čeka, pa se strategija mijenja.
- Koji servo motor koristimo i koliki mu je opseg okretanja? Za SG90 iz JoyCar kompleta očekujemo oko 90°. Provjeriti na našem servu.

---

## 3. Upravljanje vozilom, kontrola kolizije i detekcija mete pomoću ToF senzora

**Šta se traži:**
Vozilo treba da se kreće, da ne udara u prepreke i da senzorom prepozna metu. Asistent je rekao da izbor senzora za metu prepuštaju nama (ne mora biti baš ToF senzor).

**Kako mislimo to uraditi:**
- Vozilo se kreće samo, bez upravljanja iz aplikacije. Naš PIC sam odlučuje kako će se vozilo kretati (naprijed, nazad, lijevo, desno, stani) i te komande šalje JoyCar ploči preko I2C, a ona pokreće motore.
- **Imamo samo dva senzora, pa svaki radi više poslova:**
  - **IR senzor na servu** (na visini mete): traži metu, daje ugao pod kojim je meta i udaljenost do nje. Ima uzak snop, pa dobro određuje pravac. Prepreke su niže od mete, pa ih ne vidi.
  - **HC-SR04** (fiksan, nisko na prednjem dijelu vozila, gleda naprijed): mjeri udaljenost do onoga što je ispred vozila. Služi za izbjegavanje sudara i kao provjera prije paljbe. Ima širok snop (oko 30°), pa vidi i niske prepreke i protivničko vozilo, ali ne određuje pravac. Mekani materijali slabije odbijaju zvuk.
- **Šta nemamo i šta to znači:**
  - nemamo senzore linije, pa ne vidimo liniju na podu ni ivicu stola (vidi "Šta još ne znamo"),
  - nemamo senzore sa strane i pozadi, pa unazad vozimo samo kratko i po vremenu,
  - nemamo senzore brzine, pa okretanje mjerimo po vremenu (vidi ispod).
- **Pravila za sudar (preko HC-SR04):**
  - Za sudar HC-SR04 gledamo samo dok vozilo vozi naprijed. Dok vozilo stoji ili se okreće u mjestu, ne može ni u šta udariti.
  - Ako HC-SR04 pokaže nešto bliže od granice (npr. 20 cm, podešava se testiranjem), gledamo šta je to:
    - **protivničko vozilo:** IR senzor (servo na sredini) u isto vrijeme vidi metu na otprilike istoj udaljenosti. Vozilo stane i ne skreće. Ako je meta u dometu topa, puca.
    - **prepreka:** sve ostalo. Vozilo stane, kratko se povuče unazad, okreće se u mjestu dok HC-SR04 ne pokaže slobodan put, kratko odveze naprijed i tek onda traži metu. Tako se ne vraća pravo na istu prepreku.
- **Zidovi i IR senzor:** ako poligon ima zid ili ogradu na visini mete, IR senzor je vidi. Zid razlikujemo od mete po širini: meta je uska, pa servo nađe obje njene ivice, a zid se proteže preko velikog dijela zamaha. Objekat mnogo širi od mete nije meta. Zato nam treba veličina mete.
- **Ako kasnije ipak dobijemo senzore linije ili prepreka,** oni se ubadaju u JoyCar ploču i čitaju preko I2C (adresa 0x38), kroz iste kontakte slota. Na našoj ploči zbog toga ne treba ništa mijenjati.

**Šta još ne znamo:**
- **Kako je označena ivica poligona? (najvažnije pitanje za asistenta)** Bez senzora linije ivicu vidimo samo ako je to zid ili ograda koju HC-SR04 vidi. Ako je ivica linija na podu ili ivica stola, vozilo je ne može vidjeti. Tada ili tražimo senzore linije (ubadaju se u JoyCar ploču, naša ploča se ne mijenja), ili vozilo vozi samo kratko, blizu mjesta gdje je postavljeno.
- HC-SR04 radi na 5 V, a PIC na 3.3 V. Senzor napaja JoyCar preko priključka US. Očekujemo da ECHO na kontaktu P12 stiže kao oko 3.3 V, a da linija TRIG miruje na oko 5 V (provjeriti mjerenjem). Zato i TRIG i ECHO dovodimo na nožice PIC-a koje podnose 5 V (RB6 i RB7), preko otpornika od 1 kΩ, bez djelitelja napona. Napon od 5 V podnose samo nožice RB5, RB6, RB7, RB8, RB10 i RB11 (datasheet PIC-a, str. 126).
- IR senzor ispod 10 cm: datasheet ne garantuje tačnost. Očekujemo da napon raste sve do oko 3 cm, pa bliska meta ne bi izgledala kao daleka (provjeriti). Na daljinu je slab: očekujemo da metu pouzdano otkriva do oko 80 cm, a da je na 1 m signal skoro kao za prazan prostor.
- Izlaz IR senzora nije linearan: napon opada sa udaljenošću po krivoj (otprilike kao 1/udaljenost). Na malim udaljenostima mjerenje je precizno, a na velikim grublje. Zato senzor kalibrišemo u firmware fazi:
  - predmet od materijala i boje kao prava meta postavljamo na poznate udaljenosti (npr. 10, 15, 20, 30 ... 100 cm, i prazan prostor),
  - na svakoj udaljenosti PIC očita ADC vrijednost više puta, uzme prosjek i pošalje ga na računar (preko debug UART konektora),
  - dobijamo tabelu "udaljenost → ADC vrijednost", koju upisujemo u firmware,
  - u radu, PIC za izmjerenu ADC vrijednost nađe dvije susjedne tačke iz tabele i između njih izračuna udaljenost (linearna interpolacija).
- Na kojoj visini montirati HC-SR04: dovoljno nisko da vidi i najnižu prepreku, a da ne hvata pod. Snop mu je širok (datasheet navodi 15°, pa je cijeli konus oko 30°). Ako hvata pod, malo ga nagnemo nagore. Provjeravamo testom.
- Ako i protivnik koristi HC-SR04, njegov ultrazvuk (ista frekvencija, 40 kHz) može pokvariti naša mjerenja. Isto važi za IR senzor: protivnikov je okrenut prema nama. Zato se ne oslanjamo na jedno očitavanje, nego tražimo da se IR i HC-SR04 slažu i da je meta viđena više puta zaredom.
- Servo i motori prave smetnje na napajanju, pa i IR očitavanja mogu "skakati". Uzimamo prosjek više mjerenja.
- **Okretanje vozila za četvrt kruga:** servo okreće IR senzor samo oko 90° ispred vozila, pa ne vidi šta je sa strane i iza. Ako servo pređe cijeli opseg i ne nađe metu, vozilo se okrene za malo manje od četvrt kruga (npr. 70–80°) da servo pretraži sljedeći dio. Tako se cijeli krug pretraži u oko 4 okreta.
  - **Ovo okretanje ne mora biti precizno.** Okrećemo se malo manje od opsega serva, pa se susjedne pretrage preklapaju i meta ne može "proći kroz rupu" između njih.
  - **Zato ga radimo po vremenu:** motori se pokrenu u suprotnim smjerovima (vozilo se vrti u mjestu) određenom brzinom, i to traje unaprijed određeno vrijeme (npr. 1s). Tačno vrijeme podesimo testiranjem na poligonu.
  - **Mana:** brzina okretanja zavisi od napona baterija i podloge, pa se sa slabijim baterijama vozilo okrene manje (sporije). Ako zatreba, vrijeme se može automatski produžiti kad je napon baterije niži.
  - **Važno:** precizno okretanje prema meti ne ide po vremenu, nego preko IR senzora na servu (vozilo se okreće dok senzor, sa servom na 0°, ne gleda u metu). Po vremenu ide samo ovo grubo okretanje kad meta nije u opsegu serva.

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
- **Ako nešto ne radi kako treba** (npr. top se ne napuni u očekivanom vremenu), vozilo prelazi u STOP i šalje log poruku sa greškom.
- Prvo se dogovorimo kako izgledaju poruke (posebna wiki stranica "Protokol poruka"). Onda se aplikacija može praviti odvojeno od ostatka.

**Šta još ne znamo:**
- Kako tačno izgledaju poruke između aplikacije i vozila (dogovaramo u timu)?
- **WiFi mreža:** planiramo mrežu fakulteta. Ona je otvorena (bez lozinke), pa se modul spaja sa `AT+CWJAP="ime_mreze",""`. Na takvoj mreži treba provjeriti tri rizika:
  - **izolacija klijenata:** neke mreže ne puštaju uređaje da razgovaraju jedan sa drugim. Tada telefon ili računar sa aplikacijom uopšte ne može doći do vozila (i obrnuto), iako su oba na istoj mreži. **Ovo je najvažnije provjeriti**, jer bi srušilo cijelu WiFi komunikaciju,
  - **stranica za prijavu** (captive portal): ako mreža prije rada traži prijavu u pregledaču, ESP to ne može uraditi,
  - **IP adresa vozila se mijenja** (dodjeljuje je mreža), pa aplikacija mora moći unijeti novu adresu.
  - Ako mreža fakulteta ne prođe, rezerva je hotspot telefona ili mali ruter koji nosimo sa sobom (samo 2.4 GHz). To potvrditi sa asistentom.
- Kako aplikacija sazna adresu (IP) vozila na mreži i ko se kome javlja (ko je server)? Dogovaramo uz protokol poruka.

---

## Šta dalje

- Pitanja iz odjeljaka "Šta još ne znamo" pitamo asistenta ili rješavamo kroz issue-e za dokumentaciju.
- Detalji povezivanja su na stranici [[Arhitektura sistema]].
