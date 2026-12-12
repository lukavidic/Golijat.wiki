# Proizvodnja i BOM

Ploču naručuje profesor: golu ploču na JLCPCB-u, a komponente na Mouser-u. Lemimo sami.

## Gerberi

Gerbere smo napravili plaginom **Fabrication Toolkit** u KiCad-u. Izlaz je u `production/`:

| Fajl | Šta je |
|---|---|
| `golijat_v0.2_gerberi.zip` | Gerberi i fajlovi za bušenje, **ovo ide na JLCPCB** |
| `golijat_v0.2_BOM_Mouser.xlsx` | naš BOM za narudžbu komponenti |
| `_bom.csv`, `_positions.csv`, `_designators.csv`, `netlist.ipc` | plagin ih pravi sam, služe za JLCPCB sklapanje. Mi ih ne koristimo. |

U zipu je 13 fajlova: bakar, maska, pasta i silk za oba sloja, obris ploče i bušenje. Rupe su 0,5 mm (vije), 1,0 mm (konektori) i 4,0 mm (velike rupe na ivici J5).

Prije slanja smo Gerbere uporedili sa PCB-om (slojevi, broj rupa, obris).

## Postavke za JLCPCB

| Opcija | Izbor |
|---|---|
| Slojevi | 2 |
| Debljina | 1,6 mm |
| Dimenzije | 51,6 × 81 mm |
| Površinska obrada | HASL (najjeftinije) |
| Zlatni prsti / skošenje ivice | **ne** (kontakti J5 idu do ruba, skošenje bi ih odrezalo) |

Za kontakte koji se utiču u utor bolji bi bio ENIG (ravna zlatna površina), ali za studentski prototip je HASL dovoljan. Ako ploča tijesno ulazi u utor, kontakte lagano izbrusiti gumicom.

## BOM

BOM je u `production/golijat_v0.2_BOM_Mouser.xlsx`. Za svaku stavku ima proizvođača, MPN, Mouser broj, količinu na ploči i količinu za narudžbu.

| Grupa | Komponente |
|---|---|
| Mikrokontroler | PIC24FJ64GA702-I/SO |
| LDO (rezerva) | AZ1117CH-3.3 (SOT-223) |
| Kondenzatori | 100 nF i 10 µF (0805), 100 µF elektrolit |
| Otpornici | 0 Ω, 330 Ω, 470 Ω, 1 kΩ, 10 kΩ, 100 kΩ (0805) |
| Diode | BAT54S, LED crvena (0805) |
| Konektori | muška letvica 1×40, ženska 2×4 (ESP-01), kapica za JP1 |
| Osigurač (rezerva) | PTC 1812, 1,1 A |

ESP-01, HC-SR04, IR click i servo već imamo, pa nisu u BOM-u. J5 nije komponenta, nego dio ploče.

**Rezerve:** naručujemo više nego što treba. Kod otpornika i kondenzatora je to skoro besplatno (cijena za 10+ komada je ista ili niža). Imamo i rezervni PIC i LDO, ako se nešto pokvari pri lemljenju.

**DNP** (ne leme se, ali su u BOM-u jer se kupuju kao rezerva ili su u istom pakovanju): C5, C15, F1, R11, R19, R20, R21, R31, U3.

Ukupno je oko 15 € bez dostave i PDV-a. Cijene su sa Mouser-a iz decembra 2026 i mogu se promijeniti.

## Prvo uključivanje

Kad ploča stigne i zalemimo je:

1. **Prije lemljenja:** probati golu ploču u utoru JoyCar-a.
2. **Poslije lemljenja, bez napajanja:** multimetrom provjeriti da nema kratkog spoja između 3,3 V i GND, 5 V i GND, VBAT i GND.
3. **Kabl za napajanje:** prije utakanja u ploču izmjeriti napone na našem kraju kabla (pin 2 = 3,3 V, pin 3 = 5 V, pin 4 = VBAT). Zamijenjena žica uništava PIC i ESP.
4. Provjeriti da je zalemljen **samo R30**, ne i R31.
5. Ploču u utor staviti **dok je JoyCar ugašen**, pa uključiti. Treba da zasvijetli LED D2.
6. Izmjeriti 3,3 V na C1 i C2 i oko 1,8 V na VCAP (C4).
7. Programirati PICkit-om (napajanje sa PICkit-a isključeno) i pustiti test koji samo mijenja nivo jedne nožice.
8. Tek onda ESP-01, pa senzori jedan po jedan.
