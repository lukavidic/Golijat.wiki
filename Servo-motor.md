# Servo motor

## Opis

Koristimo standardni mikro servo motor na kojem je montiran IR distance senzor. Pomoću njega okrećemo senzor lijevo i desno kako bismo mogli skenirati prostor i prepreke ispred vozila bez pomjeranja cijelog robota. Za pouzdan spoj na šasiji vozila koristimo 3-pinski **JST-XH** konektor otporan na vibracije.

| Parametar | Vrijednost |
| :--- | :--- |
| Aktuator | Standardni PWM servo motor (0° – 180°) |
| Napajanje | 5 V |
| Upravljanje | PWM signal (50 Hz / perioda 20 ms) |
| Opseg koji koristimo | 0° – 180° (sredina na 90°) |
| Konektor | 3-pinski JST-XH |

## Kako radi

Servo motor u sebi ima mali DC motor, zupčanike, potenciometar za mjerenje trenutnog ugla i kontrolnu elektroniku. Položaj osovine zadajemo širinom pozitivnog impulsa (duty cycle) u okviru periode od **20 ms** (frekvencija **50 Hz**):

* impuls širine ~1 ms → ugao **0°** (krajnje lijevo)
* impuls širine ~1.5 ms → ugao **90°** (sredina / pravo naprijed)
* impuls širine ~2 ms → ugao **180°** (krajnje desno)

Kontroler unutar serva stalno poredi zadati impuls sa položajem potenciometra i pomjera osovinu dok ne dostigne traženi ugao.

## Povezivanje

Servo motor ima tri pina: napajanje (5 V), masu (GND) i upravljački PWM signal koji ide na *Output Compare* (`OC1`) pin mikrokontrolera.

| Pin JST-XH | Signal | EasyPIC Fusion v7 (dsPIC33) | Naša ploča (PIC24FJ64GA702) |
| :--- | :--- | :--- | :--- |
| 1 | GND | GND | GND |
| 2 | VCC | 5 V | 5 V |
| 3 | PWM | RD0 / OC1 | RPx (remappable OC1) |

Napajanje serva uzimamo sa **5 V** linije, dok je masa (`GND`) zajednička sa mikrokontrolerom kako bi PWM referentni nivo bio stabilan.

## Kalibracija i opseg

Kalibraciju krajnjih položaja radili smo na EasyPIC Fusion v7 ploči kako osovina ne bi udarala u mehanički graničnik na 0° i 180° (što izaziva zujanje i nepotrebno grijanje motora).

| Ugao | Širina impulsa | Položaj senzora |
| :--- | :--- | :--- |
| 0° | ~1.0 ms | Krajnje lijevo |
| 45° | ~1.25 ms | Polulijevo |
| 90° | ~1.5 ms | Pravo naprijed (nulti položaj) |
| 135° | ~1.75 ms | Poludesno |
| 180° | ~2.0 ms | Krajnje desno |

* Ako se zada ugao manji od 0° ili veći od 180°, biblioteka automatski ograničava vrijednost na dozvoljeni opseg `[0, 180]`.
* Nakon zadavanja novog ugla potrebno je sačekati oko 200–300 ms da osovina fizički stigne u položaj prije očitavanja IR senzora.

## Biblioteka

Fajlovi: `firmware/lib/servo.h` i `firmware/lib/servo.c`

| Funkcija | Šta radi |
| :--- | :--- |
| `void Servo_Init(void)` | podesi Timer2/3 i OC1 modul za PWM od 50 Hz i postavi servo na 90° |
| `void Servo_SetAngle(unsigned int angle)` | postavlja ugao serva u opsegu 0° – 180° |

Konstante koje se mogu mijenjati za finu kalibraciju krajnjih tačaka:

| Konstanta | Opis |
| :--- | :--- |
| `SERVO_MIN_TICKS` | broj taktova tajmera za ugao 0° (~1 ms) |
| `SERVO_MAX_TICKS` | broj taktova tajmera za ugao 180° (~2 ms) |

Primjer kako se koristi:

```c
#include "servo.h"

void main() {
    Servo_Init();              // postavlja servo na 90 stepeni
    Delay_ms(500);

    while (1) {
        Servo_SetAngle(0);     // pogled lijevo
        Delay_ms(500);
        Servo_SetAngle(90);    // pogled pravo
        Delay_ms(500);
        Servo_SetAngle(180);   // pogled desno
        Delay_ms(500);
    }
}
```
## Jedinični test

Fajlovi: `firmware/test/servo/test_servo_main.c` i `test_servo_main.mcpds` (mikroC PRO for dsPIC)

Postavka:

* EasyPIC Fusion v7, `dsPIC33FJ256GP710A`, 8 MHz
* Servo motor povezan preko 3-pinskog JST-XH konektora (`GND`, `5V`, `RD0 / OC1`)
* Tasteri na `PORTC` (`RC1`, `RC2`, `RC3`) podešeni na `PULL-UP` (`BUTTON PRESS LEVEL = GND`, aktivna nula `== 0`)
* LED diode na `PORTA` (`RA0`, `RA1`, `RA2`) za vizuelnu potvrdu aktivnog ugla

| Taster | Ugao serva | LED indikacija |
| :--- | :--- | :--- |
| `RC1` | 0° | `RA0` |
| `RC2` | 90° | `RA1` |
| `RC3` | 180° | `RA2` |

Test je prošao: pritiskom na svaki od tri tastera servo brzo i precizno zauzima zadati ugao (0°, 90°, 180°), bez podrhtavanja u krajnjim položajima, a LED diode na `PORTA` tačno prate trenutno stanje.

## Za našu ploču (PIC24FJ64GA702)

Logika i upravljanje uglovima ostaju isti; pošto PIC24FJ64GA702 koristi *Peripheral Pin Select* (PPS), potrebno je samo mapirati izlaz `OC1` na odabrani `RPx` pin:

| Stavka | EasyPIC (dsPIC33) | Naša ploča (PIC24) |
| :--- | :--- | :--- |
| PWM pin | `RD0` (fiksni `OC1`) | odabrani `RPx` pin (preko PPS registra) |
| Digitalni mod | `AD1PCFGL = 0xFFFF` | `ANSB` / `ANSA` bit postavljen na `0` |
| Izlazni pin | `TRISDbits.TRISD0 = 0` | `TRISBbits.TRISBx = 0` |