# IR distance click

## Opis

Koristimo IR distance click modul od MikroElektronike (MIKROE-1991), na kojem je Sharp senzor **GP2Y0A60SZ0F**. Pomoću njega mjerimo udaljenost do prepreka i mete na manjim udaljenostima. Senzor je postavljen na servo motor, tako da njime možemo skenirati prostor ispred vozila.

| | |
|---|---|
| Senzor | Sharp GP2Y0A60SZ0F |
| Napajanje (kod nas) | 3.3 V |
| Izlaz | analogni napon |
| Opseg koji koristimo | 10 – 120 cm |
| Veza sa MCU | ADC (jedan analogni pin) |

## Kako radi

Senzor radi na principu triangulacije. IR dioda šalje uzak snop svjetlosti, on se odbije od prepreke i vrati na detektor. U zavisnosti od toga koliko je prepreka daleko, odbijena svjetlost pada na drugo mjesto na detektoru, a senzor to pretvara u napon.

- prepreka bliže → veći napon
- prepreka dalje → manji napon

Ova veza nije linearna, pa udaljenost ne možemo dobiti samo množenjem ADC vrijednosti nekim brojem. Zato smo senzor kalibrisali i udaljenost računamo preko tabele.

## Povezivanje

Senzor ima jedan izlaz (OUT) koji ide na analogni pin mikrokontrolera, plus napajanje i masu. EN pin ne spajamo jer ga pull-up otpornik na modulu drži uključenim.

| Pin modula | EasyPIC Fusion v7 (mikroBUS 1) | Naša ploča (PIC24FJ64GA702) |
|---|---|---|
| OUT | RB8 / AN8 | RB15 / AN9 |
| 3V3 | 3.3 V | 3.3 V |
| GND | GND | GND |
| EN | ne spaja se | ne spaja se |

Na modulu PWR SEL mora biti na **3.3 V**. Ako bi senzor napajali sa 5 V, izlaz bi mogao preći 3.3 V na ADC pinu, a i kalibracija važi samo za napon na kojem je rađena.

IR dioda vuče velike strujne impulse, pa smo na liniju 3,3 V na ploči stavili kondenzatore 100 µF i 100 nF (C13 i C14). Nisu odmah uz konektor J8, nego na drugoj strani ploče.

## Kalibracija

Kalibraciju smo radili na EasyPIC Fusion v7 ploči. Bijeli karton smo stavljali na poznate udaljenosti (mjereno metrom od prednje strane senzora) i za svaku udaljenost zapisali tri uzastopne ADC vrijednosti (ADC je 10-bitni, svaka vrijednost je prosjek 64 mjerenja).

| Udaljenost (cm) | ADC | Napomena |
|---|---|---|
| 5 | 699 | ne koristimo |
| 10 | 639 | |
| 15 | 415 | |
| 20 | 315 | |
| 30 | 221 | |
| 40 | 165 | |
| 50 | 141 | |
| 60 | 127 | |
| 80 | 106 | |
| 100 | 85 | |
| 120 | 76 | |
| 150 | 57 | van opsega |
| bez mete | 0 | |

Kad je izmjerena vrijednost između dvije tačke iz tabele, udaljenost računamo linearno između njih. Npr. ADC 268 je između 315 (20 cm) i 221 (30 cm), pa ispada oko 25 cm.

## Tačnost i ograničenja

| Opseg | Šta smo dobili |
|---|---|
| ispod 10 cm | ne mjeri dobro, napon počinje da pada pa blizu izgleda kao daleko |
| 10 – 100 cm | tačno, greška par centimetara |
| 100 – 120 cm | okvirno, greška može biti i do 15 cm |
| preko 120 cm | ne razlikuje udaljenosti, tu koristimo HC-SR04 |

- Na većim udaljenostima rezultat dosta zavisi od mete (materijal, kako stoji), jer se ADC vrijednosti razlikuju samo za par jedinica.
- Kad meta miruje, vrijednost skače ±1–3, a usrednjavanje to dodatno smiri.
- Senzor ne radi dobro sa staklom i ogledalom.

## Biblioteka

Fajlovi: `firmware/lib/ir_dist.h` i `firmware/lib/ir_dist.c`

| Funkcija | Šta radi |
|---|---|
| `void ir_init(void)` | podesi pin kao analogni ulaz i pokrene ADC |
| `unsigned int ir_read_adc(void)` | vrati ADC vrijednost (prosjek 16 mjerenja) |
| `unsigned int ir_read_cm(void)` | vrati udaljenost u cm (10 – 120) |

`ir_read_cm()` vraća i dvije posebne vrijednosti:

| Vrijednost | Značenje |
|---|---|
| `IR_PREBLIZU` (0) | meta je bliže od 10 cm |
| `IR_NEMA_METE` (999) | nema mete ili je dalje od 120 cm |

Konstante koje se mogu mijenjati:

| Konstanta | Vrijednost | Šta je |
|---|---|---|
| `IR_KANAL` | 8 | ADC kanal (na našoj ploči 9) |
| `IR_UZORCI` | 16 | koliko mjerenja se usrednjava |
| `IR_ADC_PREBLIZU` | 660 | preko ovoga je meta bliže od 10 cm |
| `IR_ADC_NEMA` | 65 | ispod ovoga nema mete |

Primjer kako se koristi:

```c
#include "ir_dist.h"

unsigned int d;

void main() {
  ir_init();
  while (1) {
    d = ir_read_cm();
    if (d == IR_NEMA_METE) {
      // nista ispred
    } else if (d < 30) {
      // prepreka blizu
    }
  }
}
```

## Jedinični test

Fajlovi: `firmware/test/ir/test_ir.c` i `test_ir.mcpds` (mikroC PRO for dsPIC)

Postavka:
- EasyPIC Fusion v7, dsPIC33FJ256GP710A, 8 MHz
- IR distance click u mikroBUS socketu 1
- ispis preko UART1 (RF2 = RX, RF3 = TX), USB UART B, 9600 baud
- u Library Manageru uključeno: ADC, UART, Conversions

Program svakih pola sekunde ispiše ADC vrijednost i udaljenost:

```
ADC:   268   cm:    25
ADC:   699   blize od 10 cm
ADC:     0   nema mete
```

Test je prošao: na 15, 30 i 60 cm očitavanje se poklapa sa stvarnom udaljenošću, a na 120 cm pokazuje oko 117 cm.

## Za našu ploču (PIC24FJ64GA702)

Logika i tabela ostaju iste, mijenja se samo pin:

| | EasyPIC (dsPIC33) | Naša ploča (PIC24) |
|---|---|---|
| `IR_KANAL` | 8 | 9 |
| analogni pin | `AD1PCFGLbits.PCFG8 = 0` | `ANSBbits.ANSB15 = 1` |
| ulaz | `TRISBbits.TRISB8 = 1` | `TRISBbits.TRISB15 = 1` |

Treba još provjeriti da li ADC na PIC24 radi kao 10-bitni. Ako radi kao 12-bitni, vrijednosti će biti 4 puta veće, pa ih u `ir_read_adc()` treba podijeliti sa 4.
