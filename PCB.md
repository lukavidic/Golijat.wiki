# PCB

PCB je u fajlu `golijat.kicad_pcb`. Ploča je dvoslojna, 51,6 × 81 mm, debljine 1,6 mm. Sve komponente su na gornjoj strani. Na gornjem silku su oznake komponenti (R1, C1 ...), a na donjem nazivi pinova konektora i imena tima.

<img src="slike/pcb-gore.png" alt="PCB gornji sloj" width="380"> <img src="slike/pcb-dole.png" alt="PCB donji sloj" width="380">

GND poligon je na slikama isključen radi preglednosti.

## Raspored

Raspored smo prvo određivali po tome šta mora biti gdje, pa tek onda po ostalom:

- **Ivica J5 dole:** širina i položaj kontakata su isti kao kod micro:bit-a, da ploča uđe u utor JoyCar-a. Ploču smo odštampali 1:1 na papiru i izmjerili (51,6 × 81 mm), da provjerimo mjere prije narudžbe.
- **ESP-01 gore:** modul i antena vire van ploče, da bakar ispod antene ne smeta WiFi-ju.
- **PIC u sredini**, a kondenzatori 100 nF i VCAP što bliže nožicama.
- **Konektori po ivicama:** lijevo programiranje, napajanje, servo i proširenje, a desno top i senzori, da kablovi ne idu preko ploče.
- **Elektroliti** (100 µF) su na liniji 3,3 V: C6 lijevo uz ulaz napajanja (J1), C11 gore, u blizini ESP-a, a C13 dole lijevo. C13 je oko 35 mm od IR konektora J8, pa ne radi uz sam senzor, nego kao opšti kondenzator na 3,3 V.

## Pravila (Board Setup)

Asistent je rekao da u KiCad-u postavimo pravila malo strožija od onoga što JLCPCB može napraviti. Tako i ako nešto malo odstupa, ploča je i dalje u granicama proizvođača.

| Pravilo | Naše | JLCPCB minimum |
|---|---|---|
| razmak bakar–bakar | 0,2 mm | 0,10 mm |
| najtanja staza | 0,25 mm | 0,10 mm |
| via (promjer / rupa) | 1,0 / 0,5 mm | 0,25 / 0,15 mm |
| prsten oko rupe (annular) | 0,2 mm | 0,18 mm |
| bakar–rupa | 0,3 mm | 0,2 mm |
| rupa–rupa | 0,5 mm | 0,45 mm |
| bakar–ivica ploče | 0,5 mm | 0,2 mm |
| visina teksta na silku | 1,0 mm | 1,0 mm |
| debljina linije na silku | 0,15 mm | 0,15 mm |

## Staze

Staze su podijeljene u klase po struji:

| Klasa | Širina | Signali |
|---|---|---|
| Default | 0,25 mm | svi signali |
| Power | 0,5 mm | GND, +3,3V, +5V, VBAT (GND se većinom vodi poligonom, pa su njegove staze tanje) |
| VBAT_TOP | 1,5 mm | VBAT_TOP, VBAT_F (napajanje topa preko JP1) |

Između padova PIC-a nismo provlačili staze. Između pinova konektora staza smije proći samo po sredini.

## Masa

- GND poligon je na **oba sloja**, sa thermal reliefima na padovima da se lakše leme.
- Na ploči je **106 vija**: 70 su GND vije za spajanje poligona na dva sloja (uz svaki GND pad kondenzatora i PIC-a), a 36 su signalne.
- Na traci kontakata J5 nema poligona. Tu je napravljena oblast u kojoj je poligon zabranjen (rule area `J5_bez_bakra`), da se poligon pri ponovnom punjenju ne bi vratio preko kontakata.

## Ivica J5

Footprint za ivicu smo napravili sami (`Golijat_microbit_edge_jednostrano` u `libs/`), po micro:bit dokumentaciji. Kontakti su samo na gornjoj strani, osim prstenova oko pet velikih rupa od 4 mm, koji su i dole.

Kontakti idu do samog ruba ploče. Zato pri narudžbi **ne biramo zlatne prste ni skošenje ivice**: skošenje bi odrezalo dio kontakata.

## Silk

Na donjoj strani su oznake svakog pina na konektorima (GND, +3,3V, +5V, TRIG, ECHO ...), da se kablovi lakše spajaju. Tekst je 1,0 mm, linija 0,15 mm, što je JLCPCB-ov minimum. Na silku su i imena članova tima.

Nisu sve napomene stale na ploču (npr. „lemiti samo R30 ili R31“). One su u šemi i na stranici [[Konektori i kratkospojnici]].

## DRC

DRC je pokrenut 12.12.2026 sa pravilima iz tabele iznad. Rezultat je čist, a i Schematic Parity (poređenje sa šemom) je bez razlika.

```
** Drc report for golijat.kicad_pcb **
** Created on 2026-12-12T19:42:15 **
** Report includes: Errors, Warnings, Exclusions **

** Found 0 DRC violations **

** Found 0 unconnected pads **

** Found 0 Footprint errors **

** Ignored checks **
    - Footprint has no courtyard defined
    - Track endpoint not centered on via
    - Tuning profile track geometries
    - Footprint doesn't match symbol's footprint filters
    - Footprint component type doesn't match footprint pads
```

Provjere koje smo isključili su podrazumijevane u KiCad-u i ne tiču se proizvodnje (npr. `courtyard`, jer footprinti iz biblioteke nemaju definisan). Provjere razmaka, prstena, rupa, ivice i silka su uključene.

## Šta smo usput naučili

- KiCad-ov `PinSocket_2x04` ima pinove u ogledalu u odnosu na `PinHeader_2x04`. Za ESP-01 smo zato ostavili PinHeader footprint, a lemimo ženski konektor.
- U staroj kopiji projekta su ostala pogrešna pravila (razmak 0, tekst 0,8 mm). DRC je bio čist samo zato što su pravila bila preblaga. Uvijek provjeriti Board Setup prije DRC-a.
- U tekst na silku se lako ubaci prazan red (Enter), pa se natpis pomjeri. To se vidi tek u Gerberima.
