# Odluke i odgovori

Ovdje bilježimo sve što je odlučeno ili potvrđeno (od asistenta, profesora ili u timu), da ne tražimo po stranicama šta se promijenilo.

| Datum | Pitanje | Odgovor / odluka | Ko je rekao |
|---|---|---|---|
| 09.11. | Kako se naša ploča spaja na JoyCar? | Ubada se u slot na JoyCar ploči (isti kao za micro:bit) | asistent |
| 09.11. | Aplikacija za PC ili Android? | Jedna od njih, ne obje (biramo) | asistent |
| 09.11. | Kako se aplikacija spaja na vozilo? | Preko postojeće WiFi mreže | asistent |
| 09.11. | Kako se meta razlikuje od prepreka? | Meta je jedini objekat na svojoj visini | asistent |
| 10.11. | Imamo li IR senzor? | Da: IR distance click (MikroE, Sharp GP2Y0A60SZ0F) | profesor |
| 10.11. | Gdje ide IR senzor? | U plastičnom kućištu na servo motoru, koji ga okreće | profesor |
| 10.11. | Mora li detekcija mete biti preko ToF senzora? | Ne, izbor senzora je na nama (IR, HC-SR04 ili oba) | asistent |
| 10.11. | Koje senzore za metu koristimo? | Oba: IR na servu za traženje i ugao, HC-SR04 fiksno uz cijev za potvrdu i tačnu udaljenost. Uloga HC-SR04 promijenjena 18.11. | tim |
| 10.11. | Kako se vozilo ponaša kad izgubi WiFi vezu? | Prelazi u STOP | tim |
| 10.11. | Kako mjerimo okretanje vozila pri traženju (tada pola kruga, sada četvrt)? | Po vremenu (podešava se testiranjem). Senzori brzine su bili rezerva, ali ih nemamo (vidi 18.11.) | tim |
| 10.11. | Koja je revizija JoyCar ploče? | Pretpostavka: starija (≤ 1.2), treba potvrditi na donjoj strani ploče. Pošto nemamo senzore, za nas je sada skoro nebitno | tim (pretpostavka) |
| 10.11. | Zvučnik JoyCar-a | Ne koristimo, njegov kontakt u slotu ostaje nespojen | tim |
| 14.11. | Ima li JoyCar priključke za servo i ultrazvučni senzor? | Da: dva za servo (kontakti slota P1 i P13) i jedan za ultrazvučni (TRIG na P8, ECHO na P12). Za P12 vidi 18.11. | Joy-IT dokumentacija |
| 14.11. | Kako rade JoyCar senzori prepreka? | Javljaju samo ima/nema prepreke. Naš JoyCar ih nema (vidi 18.11.) | Joy-IT dokumentacija |
| 14.11. | Gdje su senzori brzine kod novije revizije JoyCar-a (1.3+)? | Direktno kroz slot, kontakti P14 i P15 (kod starije preko IO expandera). Naš JoyCar ih nema (vidi 18.11.) | Joy-IT dokumentacija |
| 14.11. | Podržava li mikroC PRO for dsPIC naš PIC24FJ64GA702? | Da, od verzije 7.1.0 | MikroE (lista podržanih čipova) |
| 14.11. | U šta ciljamo kad IR senzor nađe metu? | U sredinu mete: servo nađe obje ivice, sredina je na pola između njih | prijedlog (potvrditi u timu) |
| 14.11. | Koju varijantu okretanja prema meti radimo prvo? | Jednostavniju (servo na 0°, vozilo se okreće). Praćenje dodajemo kasnije | prijedlog (potvrditi u timu) |
| 14.11. | Kad prepreka pokreće izbjegavanje? | Samo dok vozilo vozi naprijed. Prepreku sada javlja HC-SR04 (vidi 18.11.) | prijedlog (potvrditi u timu) |
| 14.11. | Šta radimo sa kontaktom 3V na slotu? | Ne spajamo ga sa izlazom našeg LDO-a (koristimo ili jedno ili drugo). Vidi i 18.11. | prijedlog (potvrditi u timu) |
| 15.11. | Šta JoyCar vodi na koje kontakte slota? | P19 i P20 I2C, P1 i P13 servo, P8 i P12 ultrazvučni, P2 napon baterije, P0 LED svjetla, P16 zvučnik, P14 i P15 senzori brzine (rev. 1.3+). Tabela je na stranici Arhitektura sistema | zvanična Joy-IT biblioteka (potvrditi na šemi) |
| 15.11. | Na kojoj strani ivice micro:bit-a su signali? | Samo na prednjoj (strana sa LED). Na zadnjoj je spojeno samo pet velikih kontakata | micro:bit dokumentacija |
| 15.11. | Ima li micro:bit pull-up otpornike na I2C? | Da, 4.7 kΩ na samom micro:bit-u. JoyCar ploča ih zato možda nema | micro:bit dokumentacija |
| 18.11. | Koje senzore ima naš JoyCar? | Nijedan (ni prepreka, ni linije, ni brzine). Imamo samo IR senzor na servu i HC-SR04 | tim (provjereno na autiću) |
| 18.11. | Čemu sada služi HC-SR04? | Izbjegavanju sudara i provjeri prije paljbe. Montira se nisko na prednji dio vozila, ne uz cijev | prijedlog (potvrditi u timu) |
| 18.11. | Kako razlikujemo protivnika od prepreke ispred nas? | Ako HC-SR04 i IR senzor (servo na sredini) vide nešto na otprilike istoj udaljenosti, to je protivnik: stanemo. Inače je prepreka: izbjegavanje | prijedlog (potvrditi u timu) |
| 18.11. | Šta ako mete nema ni poslije pretrage cijelog kruga? | Vozilo se kratko odveze naprijed (stanje PREMJEŠTANJE) i traži ispočetka | prijedlog (potvrditi u timu) |
| 18.11. | Ima li kontakt za 5 V na ivici micro:bit-a (u slotu)? | Ne. Od napona su na ivici samo 3V i GND. 5 V postoji samo na redu pinova JoyCar ploče | micro:bit dokumentacija, Joy-IT dijagram ploče |
| 18.11. | Odakle naša ploča dobija napajanje? | Kablom sa 4 žice sa reda pinova JoyCar ploče: 3v3 (PIC, ESP, IR), 5V (HC-SR04), V_BAT (top), GND. Bez regulatora na našoj ploči. Kontakt 3V u slotu se ne koristi (mjesto za 0 Ω, ne lemi se). Od 21.11. HC-SR04 napaja JoyCar, a 5 V je samo za rezervne priključke | tim + prijedlog (napone provjeriti) |
| 18.11. | Gdje priključujemo servo? | Na JoyCar-ov priključak SERVO 1 (signal kroz P1). Na njemu očekujemo napon baterija, oko 6.4 V. Na našoj ploči je i rezervni priključak za servo na 5 V | prijedlog (napon provjeriti) |
| 18.11. | Gdje priključujemo HC-SR04? | Na konektor na našoj ploči (5 V, TRIG, ECHO, GND), jer kontakt P12 u slotu možda nije spojen sa ECHO na JoyCar-ovom priključku US. Ovako radi u oba slučaja | prijedlog, promijenjeno 21.11. |
| 18.11. | Koliki je opseg serva SG90? | Datasheet kaže oko 180°, ali u praksi očekujemo oko 90° (impulsi 0.5 do 2.5 ms), sredina na 1.5 ms. Zato planiramo okretanje vozila za oko četvrt kruga | prijedlog (izmjeriti na našem servu) |
| 18.11. | Koja nožica PIC-a ide na koji signal? | Raspored je na stranici Tabela pinova | prijedlog, dogovoreno 21.11. |
| 18.11. | Ima li JoyCar pull-up otpornike na I2C? | Očekujemo da ima (SDA i SCL u mirovanju na 3.3 V). Na našoj ploči samo mjesta, ne lemimo dok ne izmjerimo | prijedlog (izmjeriti) |
| 20.11. | Na koju WiFi mrežu se spajamo? | Mreža fakulteta. Otvorena je (bez lozinke). Provjeriti izolaciju klijenata i stranicu za prijavu; rezerva je hotspot telefona | tim |
| 20.11. | Radi li IR senzor na 3.3 V? | Da. Kratkospojnici PWR SEL su na 3V3. Bez prepreke izlaz je oko 0.19 V, sa preprekom raste. EN može ostati nespojen | test na EasyPIC Fusion v7 |
| 20.11. | Može li PIC sa 3.3 V okinuti HC-SR04? | Da, impuls od 10 µs na TRIG sa 3.3 V radi. Knjiga na oko 11 cm izmjerena stabilno (±0.3 cm) | test na EasyPIC Fusion v7 |
| 20.11. | Radi li naš ESP-01? | Prvi modul se ne javlja ni porukom pri paljenju. Probati drugi modul i USB adapter | test na EasyPIC Fusion v7 |
| 21.11. | Gdje priključujemo HC-SR04? | Na JoyCar-ov priključak US. TRIG i ECHO idu kroz P8 i P12 (preko 0 Ω i 1 kΩ). Između pina E i P12 je čip na JoyCar ploči, zato zvučni test nije pokazao vezu. Rezervni konektor za HC-SR04 ostaje na našoj ploči | tim (ECHO na P12 provjeriti mjerenjem) |
| 21.11. | Na koje nožice idu TRIG i ECHO? | TRIG na RB6, ECHO na RB7, obje preko 1 kΩ, obje podnose 5 V. Na ECHO nema djelitelja | tim |
| 21.11. | Treba li taster START/STOP na ploči? | Ne. START/STOP ide iz aplikacije, a RA1 je rezerva | tim |
| 21.11. | Treba li EN IR senzora spojiti na PIC? | Ne. Pull-up na pločici drži senzor uključenim, a gašenje nam ne treba. RB2 je rezerva, prema EN samo mjesto za 0 Ω | tim |
| 21.11. | Šta je sa slobodnim nožicama? | RB2, RA1 i RA4 idu na konektor za proširenje (sa 3.3 V, 5 V, GND, SDA, SCL). RA0 je rezervni signal za top | tim (savjet asistenta: ostaviti rezervne pinove) |
| 21.11. | Na koje nožice idu LED i "pucaj"? | LED na RA3, "pucaj" na RA2. Na RA3 ništa za top, jer RA3 može izbacivati takt dok konfiguracija čipa nije podešena | tim |
| 21.11. | Koji programski konektor? | Na ploči oba: za mikroProg (2×5) i za PICkit (1×6), na iste veze. Lemi se onaj koji treba | tim |
| 21.11. | Šta ako JoyCar-ov 3.3 V ne izdrži ESP i IR senzor? | Na ploči je rezervno mjesto za naš regulator 3.3 V (ne lemi se dok ne zatreba) | tim |
| 21.11. | Gdje je otpornik za pražnjenje kondenzatora topa? | Na samom kondenzatoru (na topu). Napon kondenzatora ima svoj konektor | tim |
| 24.11. | Koliko kondenzatora uz PIC? | Po dva od 100 nF na pinove napajanja | asistent |
| 24.11. | Kako se ESP-01 stavlja na ploču? | U ženski konektor, da se može izvaditi | asistent |
| 24.11. | Kakva je ploča i ko je pravi? | Dvoslojna, standardna debljina (1,6 mm), JLCPCB. U KiCad-u pravila malo strožija od proizvođačevih. Najviše 10 × 10 cm | asistent |
| 24.11. | Koje komponente i otisci? | Komponente sa Mouser-a. SMD otpornici i kondenzatori 0805 (ne manji), za konektore standardni pin header | asistent |
| 24.11. | Kojim programatorom programiramo ploču? | PICkit. Konektor za mikroProg je izbačen sa šeme | asistent |
| 28.11. | Ko lemi ploču? | Tim sam, ručno. Ploča se naručuje gola | asistent |
| 28.11. | Treba li LED za status na RA3? | Ne. Izbačena je, a RA3 ide na konektor za proširenje kao još jedna rezerva | tim |
| 28.11. | Površinska obrada ploče? | HASL (najjeftinije). ENIG bi bio bolji za kontakte u slotu, ali je skuplji | tim |
| 30.11. | Kad je gotov prvi PCB? | PCB v0.1 završen, DRC bez grešaka | tim |
| 05.12. | Kako se napaja top? | Top je stigao gotov, sa svojom pločom i svojim baterijama. JP1 na našoj ploči ostaje otvoren, F1 se ne lemi | tim |
| 05.12. | Do kojeg napona se puni kondenzator topa? | Izmjereno oko 51 V. Djelitelj na našoj ploči (200 kΩ / 10 kΩ) mjeri do oko 69 V | tim (mjerenje) |
| 06.12. | Odakle 3,3 V za ploču? | Sa JoyCar-a, preko R30 (0 Ω). Rezervni LDO (U3, R31) se ne lemi | tim |
| 06.12. | Ko naručuje ploču i komponente? | Profesor: ploču na JLCPCB-u, komponente na Mouser-u. Mi šaljemo Gerbere i BOM. BOM sa najjeftinijim odgovarajućim dijelovima i par rezervnih komada | profesor, asistent |
| 10.12. | Šta je poslano na narudžbu? | Gerberi i BOM za ploču v0.2, poslani profesoru | tim |
