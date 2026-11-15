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
- **Platforma:** JoyCar autić, koji već ima svoju ploču sa drajverima motora i svoje senzore (prepreke, linija, brzina). Našom pločom mu samo šaljemo komande preko I2C. JoyCar ploča ima i gotove priključke za dva servo motora i za ultrazvučni senzor.

---

## 1. Autonomno vozilo na JoyCar platformi sa upravljačkom pločom i elektromagnetskim topom

**Šta se traži:**
Pravimo svoju upravljačku ploču koja će biti "mozak" JoyCar autića, a na njoj je i elektronika za elektromagnetski top.

**Kako mislimo to uraditi:**
- Na ploči je PIC24, koji upravlja svime.
- Naša ploča se **ubada u slot na JoyCar ploči** (isti slot u koji ide micro:bit), pa ivica naše ploče mora imati oblik i kontakte kao micro:bit.
- Kod micro:bit-a signali su samo na prednjoj strani ivice (strana sa LED diodama). Na zadnjoj strani spojeno je samo pet velikih kontakata (0, 1, 2, 3V, GND). Zato kontakti na našoj ploči moraju biti na pravoj strani i istim redom. Ako ih okrenemo, svi signali bi bili u ogledalu.
- Motori i ostala elektronika autića su na posebnoj JoyCar ploči. Naš PIC joj šalje komande preko I2C.
- Kroz slot ne ide samo I2C. Idu i drugi signali JoyCar-a: servo (kontakti P1 i P13), ultrazvučni senzor (P8 i P12), mjerenje napona baterije, zvučnik, LED svjetla, a kod novije revizije i senzori brzine. Neke od njih možemo iskoristiti, a na ostale moramo paziti da ih naša ploča ne ometa. (P1, P8... su imena kontakata slota, ista kao na micro:bit-u.) Cijeli spisak je u tabeli "Kontakti slota" na stranici [[Arhitektura sistema]].
- **Servo i HC-SR04 možemo priključiti na dva načina:** na JoyCar-ove priključke (tada ih napaja JoyCar ploča, a signali idu kroz slot) ili na priključke na našoj ploči (tada im mi pravimo napajanje). Biramo kad vidimo JoyCar šemu (issue za JoyCar).
- Na ploči je i kolo za top: puni se kondenzator, a kad treba pucati, kondenzator se isprazni kroz zavojnicu i ona izbaci projektil.
- PIC odlučuje kad se top puni, a kad puca, i mjeri napon na kondenzatoru da zna kad je top napunjen.

**Šta još ne znamo:**
- Top se naručuje. Šta tačno dolazi u kompletu: samo cijev sa zavojnicom ili i elektronika za punjenje (kondenzator, pločica)? Da li dolazi i projektil?
- Na koliki napon se puni kondenzator za top?
- Koja je verzija naše JoyCar ploče i šta tačno ide kroz koji kontakt slota?
- Kako je micro:bit okrenut u JoyCar slotu (na koju stranu gleda strana sa LED diodama)? Po tome znamo na kojoj strani naše ploče idu kontakti.

---

## 2. Pozicioniranje vozila i gađanje pokretne mete na suparničkom vozilu

**Šta se traži:**
Naše vozilo treba samo da pronađe protivničko vozilo, okrene se prema meti na njemu i pogodi je. Meta se kreće.

**Kako mislimo to uraditi:**
- Meta je jedini objekat na svojoj visini, a ostale prepreke su niže. Zato IR senzor (na servu) montiramo na visinu mete: sve što on vidi je meta.
- **Traženje:** vozilo stoji, a servo okreće IR senzor lijevo-desno, kao radar. Ako servo pređe cijeli opseg i ne nađe metu, vozilo se okrene za pola kruga i servo traži ponovo.
- **Sredina mete:** IR senzor ima uzak snop, pa metu prvo ugleda na njenoj ivici. Zato servo nastavi preko mete i zapamti ugao na kojem se meta pojavila i ugao na kojem je nestala. Sredina mete je na pola između ta dva ugla. Ciljamo u sredinu, a ne u ivicu.
- **Okretanje prema meti:** kad znamo ugao sredine mete, vozilo se okreće prema njoj, a servo se istovremeno vraća za isti ugao u suprotnu stranu, pa meta ostaje u snopu. Kad servo dođe na sredinu (0°), vozilo gleda pravo u metu, a samim tim i top. Dva načina da se ovo izvede (prvi je teži, drugi lakši):
  1. **Praćenje:** dok se vozilo okreće, servo stalno ispravlja ugao da meta ostane u snopu. Vozilo se okreće dok servo ne dođe na 0°. Prednost: ako se meta u međuvremenu pomjeri, servo je i dalje prati. Pouzdanije je za pokretnu metu, ali je kod složeniji: senzor ima samo jedan snop, pa kad izgubi metu ne zna na koju stranu je otišla. Zato servo mora stalno praviti male zamahe preko ivica mete.
  2. **Jednostavnija varijanta:** kad senzor nađe metu (npr. desno), servo se vrati na 0°, a vozilo se okreće udesno dok senzor, sad fiksan na 0°, ponovo ne ugleda metu. Prednost: jednostavno. Mana: ako se meta za to vrijeme pomjeri, vozilo je može "preletjeti" i mora je tražiti ponovo.
  - **Počinjemo od jednostavnije varijante (2).** Praćenje (1) dodajemo kad osnovno radi.
- **Fino poravnanje:** kad vozilo stane, servo malim zamahom ponovo nađe obje ivice i sredinu mete. Ako sredina nije na 0° (uz malu toleranciju), vozilo se još malo okrene.
- **Prilaženje:** ako je meta dalje od dometa topa, vozilo prilazi samo dok meta ne uđe u domet.
- **Potvrda i paljba:** HC-SR04 je fiksno montiran uz cijev topa i gleda pravo naprijed. Pucamo samo kad su ispunjena tri uslova: IR senzor (servo na sredini) vidi sredinu mete, HC-SR04 izmjeri da je nešto ispred na udaljenosti koja je u dometu topa (i slaže se sa IR senzorom), i top je napunjen. HC-SR04 ima širok snop, pa ne može potvrditi pravac, samo udaljenost. Pravac daje IR senzor.
- **Servo i cijev u istoj liniji:** osa serva treba biti tačno iznad (ili ispod) cijevi topa. Ako je servo pomjeren u stranu, senzor i cijev ne gledaju u istu tačku, pa promašujemo za taj razmak. Sredinu serva (0°) fino podešavamo u firmware-u, testiranjem.
- **Domet topa određujemo probnim gađanjem:** projektil u letu pada, i to više što je meta dalje. Zato "domet topa" nije koliko daleko projektil dobaci, nego do koje udaljenosti još pogađa metu na njenoj visini. Probnim gađanjem podešavamo i nagib cijevi, jer cijev nije na istoj visini kao IR senzor.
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
- Kako je označena ivica poligona (linija na podu, ivica stola)? Senzori linije je vide samo ako se razlikuje od podloge.
- Gdje se na našem vozilu montira naša meta (protivnik gađa nas) i kolika je? Na istoj je visini kao naš IR senzor, pa ga može zaklanjati, ili je senzor može vidjeti i zamijeniti za protivnika.
- Kolika je brzina projektila, tj. koliko pada u letu? (saznajemo probnim gađanjem kad top stigne)
- Kako se projektil ponovo stavlja u cijev: ručno ili postoji okvir za više hitaca? Ako se vraća ručno, poslije hica vozilo samo čeka, pa se strategija mijenja.
- Koji servo motor koristimo (iz JoyCar kompleta ili drugi) i koliki mu je opseg okretanja?

---

## 3. Upravljanje vozilom, kontrola kolizije i detekcija mete pomoću ToF senzora

**Šta se traži:**
Vozilo treba da se kreće, da ne udara u prepreke i da senzorom prepozna metu. Asistent je rekao da izbor senzora za metu prepuštaju nama (ne mora biti baš ToF senzor).

**Kako mislimo to uraditi:**
- Vozilo se kreće samo, bez upravljanja iz aplikacije. Naš PIC sam odlučuje kako će se vozilo kretati (naprijed, nazad, lijevo, desno, stani) i te komande šalje JoyCar ploči preko I2C, a ona pokreće motore.
- Senzori su podijeljeni u dvije grupe:
  - **Senzori JoyCar-a** (IR senzori prepreka, senzori linije, senzori brzine): služe za kretanje, izbjegavanje sudara i da vozilo ne padne sa poligona. Čitamo ih preko JoyCar ploče (I2C). Senzori prepreka i linije ne mjere udaljenost: javljaju samo "ima" ili "nema". Na kojoj udaljenosti senzor prepreka reaguje podešava se potenciometrom na samom senzoru. Nalaze se na prednjem dijelu vozila, pa pri vožnji unazad ne pomažu.
  - **Senzori za metu:**
    - **IR senzor na servu** (na visini mete): traži metu, daje ugao pod kojim je meta i približnu udaljenost do nje. Ima uzak snop, pa dobro određuje pravac.
    - **HC-SR04** (fiksan, uz cijev topa): mjeri udaljenost do onoga što je ispred cijevi. Udaljenost daje tačnije od IR senzora: linearan je i ne zavisi od boje mete. Ima širok snop, pa ne određuje pravac (to radi IR senzor). Mekani materijali slabije odbijaju zvuk.
- **Ivica poligona uvijek ima prednost:** kad senzori linije vide ivicu, vozilo odmah staje i povlači se, šta god da je radilo.
- **Prepreke i protivničko vozilo:** protivničko vozilo je za senzore prepreka isto što i prepreka. Da vozilo ne bi skrenulo baš kad treba da puca:
  - udaljenost na kojoj senzori prepreka reaguju mora biti manja od dometa topa, tako da vozilo puca prije nego što oni reaguju (podešava se potenciometrom na senzoru, ne u kodu),
  - dok je meta potvrđena ispred, prednji senzori prepreka služe samo da vozilo ne udari u nju (stane, ne skreće),
  - prepreka pokreće izbjegavanje samo dok vozilo vozi naprijed. Dok vozilo stoji ili se okreće u mjestu, ne može ni u šta udariti, a senzori bi reagovali baš kad protivnik dođe pred nas,
  - unazad vozimo samo kratko (povlačenje od ivice ili prepreke), jer senzori gledaju naprijed,
  - poslije povlačenja vozilo se okrene u stranu (od senzora koji je reagovao), odveze kratko naprijed i tek onda traži metu, da se ne bi vratilo pravo na istu prepreku.

**Šta još ne znamo:**
- HC-SR04 radi na 5 V, a PIC na 3.3 V. Treba uskladiti i napajanje i ECHO signal (vidi Arhitekturu, dio Napajanje). Ako ga priključimo na JoyCar-ov priključak, to možda već rješava JoyCar ploča (provjeravamo na šemi).
- IR senzor ispod 10 cm daje pogrešna očitavanja (bliski predmet izgleda kao dalek). Treba ga montirati tako da meta ne dođe tako blizu, ili to obraditi u kodu.
- Izlaz IR senzora nije linearan: napon opada sa udaljenošću po krivoj (otprilike kao 1/udaljenost). Na malim udaljenostima mjerenje je precizno, a na velikim grublje. Zato senzor kalibrišemo u firmware fazi:
  - predmet od materijala i boje kao prava meta postavljamo na poznate udaljenosti (npr. 10, 15, 20, 30 ... 150 cm),
  - na svakoj udaljenosti PIC očita ADC vrijednost više puta, uzme prosjek i pošalje ga na računar (preko debug UART konektora),
  - dobijamo tabelu "udaljenost → ADC vrijednost", koju upisujemo u firmware,
  - u radu, PIC za izmjerenu ADC vrijednost nađe dvije susjedne tačke iz tabele i između njih izračuna udaljenost (linearna interpolacija).
- HC-SR04 ima širok snop (datasheet obično navodi 15°, pa je cijeli konus oko 30°). Testom treba provjeriti da ne hvata i niže objekte.
- Ako i protivnik koristi HC-SR04, njegov ultrazvuk (ista frekvencija, 40 kHz) može pokvariti naša mjerenja. Isto važi za IR senzor: protivnikov je okrenut prema nama. Zato se ne oslanjamo na jedno očitavanje, nego tražimo da se IR i HC-SR04 slažu i da je meta viđena više puta zaredom.
- Servo i motori prave smetnje na napajanju, pa i IR očitavanja mogu "skakati". Uzimamo prosjek više mjerenja.
- **Okretanje vozila za pola kruga:** servo okreće IR senzor samo u prednjoj polovini (oko 180°), pa ne vidi šta je iza vozila. Ako servo pređe cijeli opseg i ne nađe metu, vozilo se okrene za otprilike pola kruga da servo pretraži i drugu polovinu.
  - **Ovo okretanje ne mora biti precizno.** Svejedno je da li se vozilo okrene za 170° ili 200°, jer servo poslije toga ionako pretraži širok opseg, pa se pretrage preklapaju i meta se nađe.
  - **Zato ga radimo po vremenu:** motori se pokrenu u suprotnim smjerovima (vozilo se vrti u mjestu) određenom brzinom, i to traje unaprijed određeno vrijeme (npr. 1s). Tačno vrijeme podesimo testiranjem na poligonu.
  - **Mana:** brzina okretanja zavisi od napona baterija i podloge, pa se sa slabijim baterijama vozilo okrene manje (sporije). Ako zatreba, vrijeme se može automatski produžiti kad je napon baterije niži.
  - **Rezerva, ako zatreba veća preciznost:** senzori brzine na točkovima (disk sa 20 rupa, 20 impulsa = jedan krug točka). PIC broji impulse i iz njih zna koliko se vozilo okrenulo. Kod starije revizije JoyCar-a čitaju se preko I2C-a, pa ih PIC mora čitati dovoljno često da ne propusti impuls.
  - **Važno:** precizno okretanje prema meti ne ide po vremenu, nego preko IR senzora na servu (vozilo se okreće dok senzor, sa servom na 0°, ne gleda u metu). Po vremenu ide samo ovo grubo okretanje kad meta nije u prednjoj polovini.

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
- Na koju WiFi mrežu se spajamo? Naziv i lozinka mreže upisuju se u firmware. Treba obična mreža sa lozinkom. Mreže na koje se prijavljuje korisničkim imenom (npr. eduroam) mogu biti problem za ESP8266.
- Kako aplikacija sazna adresu (IP) vozila na mreži i ko se kome javlja (ko je server)? Dogovaramo uz protokol poruka.

---

## Šta dalje

- Pitanja iz odjeljaka "Šta još ne znamo" pitamo asistenta ili rješavamo kroz issue-e za dokumentaciju.
- Detalji povezivanja su na stranici [[Arhitektura sistema]].
