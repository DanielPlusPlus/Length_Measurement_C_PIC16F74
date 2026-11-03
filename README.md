# Conveyor Object Length Measurement / Pomiar długości przedmiotu na taśmie transportowej

## EN

### Overview

This project implements a simple object length measurement system using the PIC16F74 microcontroller.
The system measures the length of an object moving along a conveyor belt at a known speed. A sensor detects when the object enters and leaves its detection area. The microcontroller measures the elapsed time and uses it to calculate the object's length.
The application was developed as a second-year university project at Kielce University of Technology.

### Assignment

Measure the length of an object moving along a conveyor belt at a known speed. The controller receives an input signal that changes from `0` to `1` when the object appears under the sensor, and then changes from `1` to `0` when the object leaves the sensor's detection area. Discuss the range of measurable lengths. Overflow protection for longer objects is recommended.

### Features

- Detects objects using a digital sensor signal.
- Measures the time an object remains under the sensor.
- Uses Timer2 and interrupts to count timer overflows.
- Calculates the object's length based on the measured time and predefined conveyor speed.
- Outputs the calculated length through the microcontroller's ports.
- Includes a basic check for values outside the supported measurement range.

### How It Works

1. The sensor detects an object and changes its output signal from `0` to `1`.
2. The microcontroller starts the measurement.
3. Timer2 generates periodic interrupts, incrementing the overflow counter.
4. When the object leaves the sensor's detection area, the signal changes from `1` to `0`.
5. The timer is stopped and the measured value is processed.
6. The calculated length and its fractional part are sent to the output ports.

### Hardware Configuration

| Component | Function |
|---|---|
| PIC16F74 | Main microcontroller |
| Digital sensor | Detects the passing object |
| RB0 (PORTB) | Sensor signal input |
| Timer2 | Time measurement |
| PORTD | Integer part of the calculated length |
| PORTC | Fractional part of the calculated value |

The source code configures the microcontroller to use a 4 MHz clock.

### Technologies

- C
- MPLAB X IDE
- MPLAB XC8 Compiler
- PIC16F74 microcontroller

### How to Run

1. Install MPLAB X IDE.
2. Install the MPLAB XC8 Compiler.
3. Open MPLAB X IDE.
4. Select `File → Open Project`.
5. Choose the repository root directory containing `Makefile` and `nbproject`.
6. Build the project for the PIC16F74 microcontroller.
7. Program the compiled firmware onto the microcontroller using a compatible programmer.

Running the project requires the PIC16F74 hardware and an appropriate sensor connection. The source code alone does not provide a complete hardware setup.

### Project Structure

```
.
├── build/                    # generated build files
├── dist/                     # compiled output files
├── nbproject/                # MPLAB X project configuration
├── src/                      # source files
├── Makefile                  # MPLAB X build entry point
└── README.md                 # this file
```

### Limitations

- The conveyor speed is defined as a constant in the source code.
- The unit of the predefined speed is not specified.
- The exact sensor model and electrical connections are not included.
- The measurement range is limited by the counter and the implemented conversion logic.
- The project does not include a complete display interface or a hardware wiring diagram.

## PL

### Opis

Projekt przedstawia prosty system pomiaru długości przedmiotów z wykorzystaniem mikrokontrolera PIC16F74.
System mierzy długość przedmiotu poruszającego się po taśmie transportowej ze znaną prędkością. Czujnik wykrywa moment pojawienia się przedmiotu oraz jego opuszczenia obszaru detekcji. Mikrokontroler mierzy czas przejścia przedmiotu pod czujnikiem, a następnie na tej podstawie oblicza jego długość.
Aplikacja została zrealizowana jako projekt na drugim roku studiów na Politechnice Świętokrzyskiej.

### Treść zadania

Zmierz długość przedmiotu, który ze znaną prędkością porusza się po taśmie. Na wejściu kontrolera jest dostępny sygnał, który zmienia się z `0` na `1`, gdy przedmiot pojawia się pod czujnikiem, po czym następuje zmiana z `1` na `0`, gdy przedmiot wyjeżdża spod czujnika. Przeprowadź dyskusję zakresu mierzonych długości. Mile widziane zabezpieczenie przed przepełnieniem dla długich przedmiotów.

### Funkcjonalności

- Wykrywanie przedmiotów za pomocą cyfrowego sygnału z czujnika.
- Pomiar czasu, przez jaki przedmiot znajduje się pod czujnikiem.
- Wykorzystanie Timer2 i przerwań do zliczania przepełnień timera.
- Obliczanie długości przedmiotu na podstawie zmierzonego czasu i zadanej prędkości taśmy.
- Przekazywanie obliczonego wyniku na porty mikrokontrolera.
- Podstawowa kontrola wartości wykraczających poza obsługiwany zakres pomiarowy.

### Zasada działania

1. Czujnik wykrywa przedmiot i zmienia sygnał wyjściowy z `0` na `1`.
2. Mikrokontroler rozpoczyna pomiar.
3. Timer2 generuje cykliczne przerwania, zwiększając licznik przepełnień.
4. Gdy przedmiot opuszcza obszar detekcji czujnika, sygnał zmienia się z `1` na `0`.
5. Timer zostaje zatrzymany, a zmierzona wartość jest przetwarzana.
6. Obliczona długość oraz jej część ułamkowa zostają przekazane na porty wyjściowe.

### Konfiguracja sprzętowa

| Element | Funkcja |
|---|---|
| PIC16F74 | Główny mikrokontroler |
| Czujnik cyfrowy | Wykrywanie przemieszczającego się przedmiotu |
| RB0 (PORTB) | Wejście sygnału z czujnika |
| Timer2 | Pomiar czasu |
| PORTD | Całkowita część obliczonej długości |
| PORTC | Część ułamkowa obliczonej wartości |

Kod źródłowy konfiguruje mikrokontroler do pracy z zegarem o częstotliwości 4 MHz.

### Technologie

- C
- MPLAB X IDE
- Kompilator MPLAB XC8
- Mikrokontroler PIC16F74

### Uruchomienie

1. Zainstaluj MPLAB X IDE.
2. Zainstaluj kompilator MPLAB XC8.
3. Uruchom MPLAB X IDE.
4. Wybierz `File → Open Project`.
5. Wskaż katalog główny repozytorium zawierający `Makefile` oraz `nbproject`.
6. Zbuduj projekt dla mikrokontrolera PIC16F74.
7. Wgraj skompilowany program do mikrokontrolera za pomocą kompatybilnego programatora.

Uruchomienie projektu wymaga fizycznego mikrokontrolera PIC16F74 oraz odpowiedniego podłączenia czujnika. Sam kod źródłowy nie zawiera kompletnej konfiguracji sprzętowej.

### Struktura projektu

```
.
├── build/                    # wygenerowane pliki kompilacji
├── dist/                     # skompilowane pliki wynikowe
├── nbproject/                # konfiguracja projektu MPLAB X
├── src/                      # pliki źródłowe
├── Makefile                  # główny plik budowania MPLAB X
└── README.md                 # ten plik
```

### Ograniczenia

- Prędkość taśmy jest zdefiniowana w kodzie jako stała.
- Jednostka zadanej prędkości nie została określona.
- Nie podano dokładnego modelu czujnika ani sposobu jego podłączenia.
- Zakres pomiarowy jest ograniczony przez licznik i zastosowaną logikę przeliczania wyniku.
- Projekt nie zawiera kompletnego interfejsu wyświetlacza ani schematu połączeń elektronicznych.
