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
| 10.11. | Koje senzore za metu koristimo? | Oba: IR na servu za traženje i ugao, HC-SR04 fiksno uz cijev za potvrdu i tačnu udaljenost | tim |
| 10.11. | Kako se vozilo ponaša kad izgubi WiFi vezu? | Prelazi u STOP | tim |
| 10.11. | Kako mjerimo okretanje vozila za pola kruga? | Po vremenu (podešava se testiranjem). Senzori brzine su rezerva. | tim |
| 10.11. | Koja je revizija JoyCar ploče? | Pretpostavka: starija (≤ 1.2), treba potvrditi na donjoj strani ploče | tim (pretpostavka) |
| 10.11. | Zvučnik JoyCar-a | Ne koristimo, njegov kontakt u slotu ostaje nespojen | tim |
| 14.11. | Ima li JoyCar priključke za servo i ultrazvučni senzor? | Da: dva za servo (kontakti slota P1 i P13) i jedan za ultrazvučni (TRIG na P8, ECHO na P12) | Joy-IT dokumentacija |
| 14.11. | Kako rade JoyCar senzori prepreka? | Javljaju samo ima/nema prepreke. Udaljenost na kojoj reaguju podešava se potenciometrom na senzoru | Joy-IT dokumentacija |
| 14.11. | Gdje su senzori brzine kod novije revizije JoyCar-a (1.3+)? | Direktno kroz slot, kontakti P14 i P15 (kod starije preko IO expandera) | Joy-IT dokumentacija |
| 14.11. | Podržava li mikroC PRO for dsPIC naš PIC24FJ64GA702? | Da, od verzije 7.1.0 | MikroE (lista podržanih čipova) |
| 14.11. | U šta ciljamo kad IR senzor nađe metu? | U sredinu mete: servo nađe obje ivice, sredina je na pola između njih | prijedlog (potvrditi u timu) |
| 14.11. | Koju varijantu okretanja prema meti radimo prvo? | Jednostavniju (servo na 0°, vozilo se okreće). Praćenje dodajemo kasnije | prijedlog (potvrditi u timu) |
| 14.11. | Kad prepreka pokreće izbjegavanje? | Samo dok vozilo vozi naprijed. Ivica poligona uvijek | prijedlog (potvrditi u timu) |
| 14.11. | Šta radimo sa kontaktom 3V na slotu? | Ne spajamo ga sa izlazom našeg LDO-a (koristimo ili jedno ili drugo) | prijedlog (potvrditi u timu) |
| 15.11. | Šta JoyCar vodi na koje kontakte slota? | P19 i P20 I2C, P1 i P13 servo, P8 i P12 ultrazvučni, P2 napon baterije, P0 LED svjetla, P16 zvučnik, P14 i P15 senzori brzine (rev. 1.3+). Tabela je na stranici Arhitektura sistema | zvanična Joy-IT biblioteka (potvrditi na šemi) |
| 15.11. | Na kojoj strani ivice micro:bit-a su signali? | Samo na prednjoj (strana sa LED). Na zadnjoj je spojeno samo pet velikih kontakata | micro:bit dokumentacija |
| 15.11. | Ima li micro:bit pull-up otpornike na I2C? | Da, 4.7 kΩ na samom micro:bit-u. JoyCar ploča ih zato možda nema | micro:bit dokumentacija |
