[← Terug naar hoofdpagina](../README.md)

# Bill of materials

Voor het functionele prototype in semester 2 werken we het geëvolueerde concept van **The Social Bench** uit als een weerbestendig, 3D-geprint beertje met geïntegreerde verlichting en gesproken *conversation starters*. De elektronica is bewust eenvoudig, modulair en schermvrij gehouden, zodat de focus blijft liggen op de sociale interactie en betrouwbaarheid in de buitenlucht.

## Componentenoverzicht

Onderstaande tabel geeft een overzicht van alle benodigde hardware- en behuizingsonderdelen, inclusief richtprijzen (incl. btw) en aankooplinks.

| Component | Aantal | Functie & toelichting | Richtprijs / stuk | Subtotaal | Aankooplink |
| :--- | :---: | :--- | :---: | :---: | :--- |
| **Arduino Uno R3 (compatibel)** | 1 | Microcontroller voor het uitlezen van de knoppen en het aansturen van de LED-strip en audiomodule | € 9,50 | € 9,50 | [TinyTronics](https://www.tinytronics.nl/en/development-boards/microcontroller-boards/arduino-compatible/uno-r3-compatible-met-atmega16u2) |
| **DFRobot DFPlayer Mini (MP3-module)** | 1 | Speelt vooraf ingesproken *conversation starters* (MP3/WAV) af met ingebouwde 3W-versterker | € 8,00 | € 8,00 | [TinyTronics](https://www.tinytronics.nl/nl/audio/audio-bronnen/dfrobot-dfplayer-mini-mp3-module) |
| **microSD-kaart (max. 32 GB, FAT32)** | 1 | Opslagmedium voor de audiobestanden (DFPlayer Mini ondersteunt officieel tot 32 GB) | € 7,00 | € 7,00 | *Lokaal / algemeen verkrijgbaar* |
| **Kleine Speaker (4Ω, 3W)** | 1 | Luidspreker om de gespreksstarters verstaanbaar af te spelen; rechtstreeks aansluitbaar op de DFPlayer Mini | € 2,00 | € 2,00 | [TinyTronics](https://www.tinytronics.nl/nl/audio/speakers/speakers/kleine-speaker-4%CF%89-3w) |
| **Metalen drukknop 16 mm (momentary / reset)** | 3 | Robuuste, spatwaterdichte drukknoppen voor de bediening (lichtstatus en/of kiezen van gesprekscategorie) | € 3,50 | € 10,50 | [TinyTronics](https://www.tinytronics.nl/nl/schakelaars/manuele-schakelaars/drukknoppen-en-schakelaars/metalen-drukknop-16mm-reset-met-3-6v-gele-led) |
| **WS2812B Digitale RGB LED-strip (1 m, 60 LED's, 5V)** | 1 | Adresseerbare 5V LED-strip om de bereidheid tot een gesprek duidelijk zichtbaar te maken | € 11,50 | € 11,50 | [TinyTronics](https://www.tinytronics.nl/en/lighting/led-strips/led-strips/worldsemi-ws2812b-digital-5050-rgb-led-strip-60-leds-1m) |
| **USB-Powerbank (5V, 10.000 mAh)** | 1 | Draagbare, herlaadbare 5V-voeding voor de Arduino, LED-strip en audiomodule in de buitenlucht | € 25,00 | € 25,00 | [Coolblue](https://www.coolblue.be/nl/powerbanks/10000-mah-accucapaciteit) |
| **PETG 3D-printerfilament (1,75 mm, 1 kg)** | 1 | Behuizing van het beertje; gekozen boven PLA omdat PETG water-, koude- en weersbestendig is | € 29,95 | € 29,95 | [123-3D](https://www.123-3d.nl/eSun-PETG-filament-1-75-mm-Natural-1-kg-PETG175N1-i4273.html) |
| **Breadboard (830 punten)** | 1 | Snel en flexibel testen van de schakeling tijdens de eerste iteraties | € 3,00 | € 3,00 | [TinyTronics](https://www.tinytronics.nl/en/tools-and-mounting/prototyping-supplies/breadboards/breadboard-830-points) |
| **Prototyping-kleinmateriaal** | 1 set | DuPont jumper wires, soldeerdraad, krimpkous en 1 kΩ-weerstand (voor de TX/RX-lijn van de DFPlayer) | € 5,00 | € 5,00 | *Standaard labo-materiaal* |
| **Geschatte totaalprijs** | | | | **± € 111,45** | |

## Wat heb je nodig om dit na te bouwen?

Om het prototype zelfstandig te kunnen reproduceren (naar analogie met een *Instructables*-handleiding), zijn naast de bovenstaande componenten de volgende gereedschappen, software en bestanden vereist:

### Gereedschap & machines
* **FDM 3D-printer** (geschikt voor PETG, met een verwarmd printbed tot ± 70–80 °C en nozzle tot 230–250 °C).
* **Soldeerbout, soldeertin en striptang** om de knoppen, speaker en LED-strip stevig en trillingsvrij aan te sluiten voor de definitieve behuizing.
* **Basisgereedschap:** schroevendraaierset, lijmpistool of waterbestendige kit (om naden en kabeldoorvoeren regenbestendig af te dichten) en een microSD-kaartlezer.

### Software & bestanden
* **Arduino IDE** (gratis) met de bibliotheken `DFRobotDFPlayerMini` (voor de audiomodule) en `FastLED` of `Adafruit NeoPixel` (voor de WS2812B LED-strip).
* **CAD- en slicersoftware** (bv. Fusion 360 / SolidWorks en PrusaSlicer / Bambu Studio) om het 3D-model van het beertje te slicen.
* **Audiobestanden:** de ingesproken *conversation starters* in MP3-formaat, genummerd geplaatst op de FAT32-geformatteerde microSD-kaart.
* **Projectbestanden (vanaf SEM2):** de 3D-printbestanden (`.stl`) in de map `cad/` en de Arduino-code (`.ino`) in de map `src/` van deze repository.

[← Design Requirements](design_requirements.md) · [Kritische Reflectie →](reflectie.md)