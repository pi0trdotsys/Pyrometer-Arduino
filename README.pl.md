<div align="center">

# Pyrometer Arduino

**Bezdotykowy termometr na podczerwień, który zbudujesz z Arduino Uno, czujnika MLX90614 i wyświetlacza LCD.**

[🇬🇧 English](README.md) · 🇵🇱 Polski

[![CI](https://github.com/pi0trdotsys/Pyrometer-Arduino/actions/workflows/ci.yml/badge.svg)](https://github.com/pi0trdotsys/Pyrometer-Arduino/actions/workflows/ci.yml)
![Arduino Uno](https://img.shields.io/badge/Arduino-Uno-00878F?logo=arduino&logoColor=white)
[![Licencja](https://img.shields.io/github/license/pi0trdotsys/Pyrometer-Arduino)](LICENSE)

[Raport z projektu (PDF)](report/main.pdf) · [Zgłoś problem](https://github.com/pi0trdotsys/Pyrometer-Arduino/issues)

</div>

Skieruj urządzenie na przedmiot i odczytaj temperaturę jego powierzchni, bez dotykania. Czujnik MLX90614 mierzy promieniowanie podczerwone, Arduino poprawia wynik dla danego materiału (jego emisyjności), a wyświetlacz LCD go pokazuje. Projekt zaczął się na płytce stykowej, a skończył jako gotowe urządzenie na własnej płytce drukowanej. W 2024 roku zbudował je trzyosobowy zespół na zajęcia z metrologii optycznej na studiach.

## Zdjęcia

| Gotowe urządzenie | Wytrawiona płytka | Porównanie z pirometrem przemysłowym |
|:---:|:---:|:---:|
| <img src="report/images/front_opis.jpg" width="260" alt="Gotowy pirometr widziany z góry, na wyświetlaczu 22,95 °C i emisyjność 1,00"> | <img src="img/pyr1.jpg" width="196" alt="Ręcznie wytrawiona płytka z miedzianymi ścieżkami, przed montażem części"> | <img src="report/images/test.jpg" width="300" alt="Dłoń trzymająca pirometr Sonel DIT-200 obok pirometru z Arduino podczas testu"> |
| 1: czujnik, 2: Arduino Uno, 3: LCD, 4: klawiatura | Zaprojektowana w KiCad 8.0 i wytrawiona ręcznie | Po lewej Sonel DIT-200 |

## Funkcje

- **Pomiar bez dotykania:** czujnik odczytuje temperaturę powierzchni z jej promieniowania podczerwonego, więc nie trzeba dotykać gorących ani ruchomych przedmiotów.
- **Regulowana emisyjność:** od 0,00 do 1,00 co 0,01, bo powierzchnie matowe, błyszczące, ciemne i jasne promieniują inaczej.
- **Trzy jednostki:** jeden przycisk przełącza stopnie Celsjusza, Fahrenheita i kelwiny.
- **Wynik w dwóch miejscach:** na wyświetlaczu LCD 16x2 i na porcie szeregowym, więc komputer może zapisywać pomiary.
- **Czytelny komunikat o błędzie:** gdy czujnik nie odpowiada przy starcie, na LCD pojawia się `MLX error!`.
- **Własna płytka drukowana:** wszystkie części są na jednej płytce 208 x 146 mm, między dwiema płytami z poliwęglanu.
- **Łatwo go zmienić:** cały program to jeden szkic Arduino.

## Jak zacząć

### Co jest potrzebne

- Arduino Uno (albo zgodna płytka, na przykład Nano)
- czujnik temperatury na podczerwień MLX90614
- wyświetlacz LCD 16x2 z modułem I2C (opcjonalnie, bo wyniki trafiają też na port szeregowy)
- 4-przyciskowa klawiatura membranowa albo cztery osobne przyciski
- płytka stykowa i przewody

### Połączenie części

| Arduino Uno | Podłącz do |
|---|---|
| 5V i GND | zasilania czujnika i LCD |
| SDA i SCL | SDA i SCL czujnika oraz LCD |
| D2 | przycisku „emisyjność +” |
| D3 | przycisku „emisyjność −” |
| D4 | przycisku „reset emisyjności” |
| D5 | przycisku „°C / °F / K” |

Każdy przycisk łączy swój pin z GND. Rezystory nie są potrzebne, bo program włącza wewnętrzne rezystory podciągające. Przewody w taśmie klawiatury nie są w tej samej kolejności co klawisze, więc jeśli któryś klawisz robi coś innego, niż powinien, zamień przewody na pinach D2–D5. Rysunki: [wyprowadzenia Arduino Uno](pinout%26howtoconnect/arduino_uno.png), [wyprowadzenia klawiatury](pinout%26howtoconnect/pinout_keyboard.jpg), [podłączenie klawiatury](pinout%26howtoconnect/keyboard_how_to_connect.png).

### Wgranie programu

W Arduino IDE zainstaluj biblioteki **Adafruit MLX90614 Library** i **LiquidCrystal I2C**, otwórz `final_version/final_version.ino` i wgraj go na płytkę. To samo zrobisz przez `arduino-cli` (wpisz swój port):

```bash
git clone https://github.com/pi0trdotsys/Pyrometer-Arduino.git
cd Pyrometer-Arduino
arduino-cli core install arduino:avr
arduino-cli lib install "Adafruit MLX90614 Library" "LiquidCrystal I2C"
arduino-cli compile --fqbn arduino:avr:uno final_version
arduino-cli upload --fqbn arduino:avr:uno --port /dev/ttyACM0 final_version
```

Program szuka LCD pod adresem I2C `0x27`. Jeśli wyświetlacz jest pusty, pokręć potencjometrem kontrastu na jego module I2C, a potem sprawdź adres szkicem `find_i2C_address.ino`, który wypisuje wszystkie urządzenia na magistrali.

## Obsługa

1. Zasil urządzenie z USB. Od razu zaczyna mierzyć, około dwa razy na sekundę.
2. Skieruj czujnik na przedmiot. Przedmiot powinien wypełniać całe pole widzenia czujnika, inaczej mierzysz też tło.
3. Ustaw emisyjność powierzchni przyciskami „+” i „−”. Przytrzymaj przycisk, żeby dalej zmieniać wartość, bo program sprawdza przyciski raz na pomiar. „Reset” wraca do 1,00.
4. Żeby zapisywać wyniki na komputerze, otwórz monitor portu szeregowego z prędkością 9600 bodów.

Przykładowe emisyjności z raportu: czarny lakier matowy 0,97, cegła 0,85, aluminium 0,07.

## Dokładność

W raporcie urządzenie porównano z termometrem stykowym i przemysłowym pirometrem Sonel DIT-200. Mierzono płytę grzejną pomalowaną na czarny mat, w 26 punktach od 35 do 160 °C. Wynik różnił się od termometru stykowego najwyżej o 2,8 °C. Sonel pokazywał wyższe wartości, nawet o 11 °C.

<img src="report/images/wykres.png" width="520" alt="Wykres 26 pomiarów od 35 do 160 °C: linie pirometru z Arduino i termometru stykowego prawie się pokrywają, linia Sonela DIT-200 biegnie nieco wyżej">

Czarna linia: to urządzenie, czerwona: termometr stykowy, niebieska: Sonel DIT-200. Sam czujnik obejmuje zakres od −70 do 380 °C, ale urządzenia nie sprawdzano poza zakresem z wykresu.

## Schemat

<img src="report/images/cad.png" width="700" alt="Schemat z KiCad: czujnik i LCD mają wspólną magistralę I2C i zasilanie 5 V, a klawiatura jest podłączona do pinów D2–D5">

U1 to czujnik, U2 wyświetlacz, U4 piny Arduino, U5 klawiatura, a U6 zasilanie. [Układ ścieżek](report/images/layout.png) i pełny opis płytki są w [raporcie](report/main.pdf).

## Technologie

- Arduino Uno, C++ (szkice `.ino`)
- czujnik MLX90614 z biblioteką Adafruit MLX90614
- LCD 16x2 przez I2C z biblioteką LiquidCrystal_I2C
- KiCad 8.0 do płytki, LaTeX do raportu

## Dla deweloperów

| Ścieżka | Co zawiera |
|---|---|
| `final_version/` | końcowy szkic |
| `test/` | wcześniejsze szkice do czujnika, LCD i obu naraz |
| `find_i2C_address.ino` | skaner adresów I2C |
| `pinout&howtoconnect/` | wyprowadzenia Arduino Uno i podłączenie klawiatury |
| `datasheets/` | noty katalogowe MLX90614 i instrukcja pirometru ze sklepu |
| `report/` | źródła raportu w LaTeX i gotowy [PDF](report/main.pdf) |

Przy każdym pull requeście GitHub Actions kompiluje `final_version` i `test/mlx_test` dla Arduino Uno. Szkic `test/pyrometer` to niedokończona wersja, która się nie kompiluje.

## Status projektu

Ukończony projekt studencki, zmienia się rzadko. Znane ograniczenia: na porcie szeregowym temperatura otoczenia jest zawsze w °C, nawet gdy obok widnieje F albo K. Plików KiCad nie ma w repozytorium, są tylko obrazy schematu i ścieżek.

## Licencja

MIT, zobacz [LICENSE](LICENSE). Dokumenty w `datasheets/` należą do ich wydawców. Autorzy projektu są wymienieni w raporcie.
