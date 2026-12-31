# WeatherAvatar

Eine kleine Wetteranzeige mit einem ESP32: Auf dem Display dreht sich ein 3D-Avatar von mir im Pixel-Stil, der immer passend zum aktuellen Wetter angezogen ist. Darüber stehen Temperatur, Wetterlage, Regen und Wind.

![So zeichnet der Sketch die verschiedenen Wetterlagen (Simulation)](weather_avatar_screens.png)

> **Erstellt mit KI:** Die 3D-Modelle, Texturen, GIF-Animationen, der Arduino-Sketch und diese README wurden von **Claude** (KI-Assistent von Anthropic) erstellt. Details stehen unter [Wer hat was gemacht?](#wer-hat-was-gemacht)

## Inhalt

- [Funktionen](#funktionen)
- [Wie das Projekt entstanden ist](#wie-das-projekt-entstanden-ist)
- [Die Outfits](#die-outfits)
- [Hardware](#hardware)
- [Installation](#installation)
- [Einstellungen](#einstellungen)
- [So funktioniert es](#so-funktioniert-es)
- [Projektstruktur](#projektstruktur)
- [Avatare ändern oder ergänzen](#avatare-ändern-oder-ergänzen)
- [Fehlerbehebung](#fehlerbehebung)
- [Stand und Ideen](#stand-und-ideen)
- [Wer hat was gemacht?](#wer-hat-was-gemacht)
- [Verwendete Dienste und Bibliotheken](#verwendete-dienste-und-bibliotheken)

## Funktionen

- Live-Wetter für einen festen Standort, alle 10 Minuten aktualisiert
- Vier Outfits, die automatisch nach Temperatur und Wetterlage gewählt werden
- Flüssige Drehung mit 24 Bildern pro Umdrehung
- Wettersymbole für Sonne, Wolken, Regen, Schnee, Nebel und Gewitter
- Kein API-Schlüssel und keine SD-Karte nötig
- Demo-Modus, der alle Outfits nacheinander zeigt, auch ohne WLAN

## Wie das Projekt entstanden ist

1. **Idee:** Ein 3D-Avatar von mir im Pixel-Stil soll auf einem ESP32 laufen und je nach Wetter andere Kleidung tragen.
2. **3D-Modell:** Als Vorlage dienten Fotos von mir und ein Referenzbild für den Stil. Claude hat daraus ein Python-Skript geschrieben, das den Avatar in Blender 5.3.1 aufbaut, und es per Computersteuerung direkt in Blender auf meinem PC ausgeführt.
3. **Outfits:** Danach kamen weitere Kleidungsstücke dazu, teils nach Fotos meiner eigenen Sachen, teils frei gestaltet. Kopf, Größe und Kameraposition sind immer gleich, damit der Avatar beim Wechsel nicht springt.
4. **GIFs:** Ein ESP32 kann keine Blender-Dateien anzeigen. Deshalb hat Claude jedes Modell aus 24 Blickwinkeln gerendert und daraus GIFs in Displaygröße gemacht.
5. **ESP32:** Zuerst wurde das Board in der Arduino IDE eingerichtet und mit dem WLAN verbunden. Danach kamen Wetterdaten, Anzeige und Avatare in einem Sketch zusammen.

## Die Outfits

| Name | Wetter | Kleidung | Vorlage |
|---|---|---|---|
| `hot` | ab 30 °C, trocken | Badeshorts, Schwimmbrille, Schnorchel | frei gestaltet |
| `sunny` | 15 bis unter 30 °C, trocken, kein Nebel | Braunes Kurzarmhemd, Jorts, weiße Sneaker | Fotos von Hemd und Jorts |
| `cloudy` | alles andere, auch Regen und Gewitter ab 5 °C | Schwarze Jeansjacke, kariertes Hemd, Jeans | Fotos von Jacke und Hemd |
| `cold` | unter 5 °C oder Schnee | Schwarzer Steppmantel, braune Mütze, Handschuhe, Winterstiefel | nach Beschreibung |

### Cloudy Weather

<img width="170" height="255" alt="cloudy_avatar_only" src="https://github.com/user-attachments/assets/af757700-af49-43c3-861f-abf20dbfed50" />

### Cold Weather

<img width="170" height="255" alt="cold_avatar_only" src="https://github.com/user-attachments/assets/69900a5f-fa4b-4fb9-90b4-28bdf88c5bb0" />

### Hot Weather

<img width="170" height="255" alt="hot_avatar_only" src="https://github.com/user-attachments/assets/15d72d08-5d6f-4247-925c-bc46cbc64bcb" />

### Sunny Weather

<img width="170" height="255" alt="sunny_avatar_only" src="https://github.com/user-attachments/assets/430a3391-5551-4d7c-9314-5364727ba6df" />





## Hardware

| Teil | Angabe |
|---|---|
| Board | ESP32-Entwicklungsboard mit ESP32-WROOM-32 |
| Display | Fest verbautes TFT, 170 × 320 Pixel (vom Händler mit 1,96" angegeben) |
| Flash | 4 MB |
| USB | USB-C mit CH340-Chip |
| WLAN | nur 2,4 GHz |

### Display-Pins

| Signal | GPIO |
|---|---|
| MOSI | 23 |
| SCLK | 18 |
| CS | 15 |
| DC | 2 |
| RST | 4 |
| Beleuchtung | 32 |

Diese Pins stammen von sehr ähnlichen Boards. Bei anderen Ausführungen können sie abweichen und lassen sich oben im Sketch ändern.

## Installation

### 1. Arduino IDE vorbereiten

1. Im **Boardverwalter** das Paket **esp32 von Espressif Systems** installieren.
2. Im **Bibliotheksverwalter** diese Bibliotheken installieren, inklusive aller Abhängigkeiten:
   - **Adafruit ST7735 and ST7789 Library**
   - **AnimatedGIF** von Larry Bank
   - **ArduinoJson** von Benoit Blanchon

### 2. Board einstellen

Unter **Werkzeuge**:

| Einstellung | Wert |
|---|---|
| Board | ESP32 Dev Module |
| Flash Size | 4MB (32Mb) |
| Partition Scheme | **Huge APP (3MB No OTA/1MB SPIFFS)** |
| Port | der COM-Port des Boards |

Das Partition Scheme ist wichtig. Die Avatare stecken im Programm, das dadurch rund 2 MB groß ist. Mit der Standardeinstellung (1,3 MB) lässt es sich nicht hochladen.

### 3. Hochladen

1. `WeatherAvatar/WeatherAvatar.ino` öffnen. Der Ordner `src` muss daneben liegen.
2. WLAN-Daten und Standort eintragen, siehe [Einstellungen](#einstellungen).
3. Auf **Hochladen** klicken.
4. Zum Prüfen den **Seriellen Monitor** mit **115200 Baud** öffnen.

## Einstellungen

Alles Wichtige steht am Anfang von `WeatherAvatar.ino`:

```cpp
const char* WIFI_NAME     = "YOUR_WIFI_NAME";
const char* WIFI_PASSWORD = "YOUR_WIFI_PASSWORD";

const char* LATITUDE  = "48.21";    // Beispiel: Wien, mit Punkt statt Komma
const char* LONGITUDE = "16.37";

const float HOT_FROM   = 30;        // ab hier Badeoutfit
const float SUNNY_FROM = 15;        // ab hier Sommeroutfit, wenn es trocken ist
const float COLD_BELOW = 5;         // darunter Winteroutfit

const bool DEMO_MODE = false;       // true = alle Outfits nacheinander zeigen
```

> **Vor dem Veröffentlichen:** WLAN-Name, Passwort und die eigenen Koordinaten aus dem Sketch entfernen. Sie stehen dort im Klartext, und die Koordinaten können den Wohnort verraten.

## So funktioniert es

```
Open-Meteo  --->  ESP32  --->  Outfit auswählen  --->  Display
 (Wetter)         (WLAN)      (Temperatur, Code)       (Wetter + GIF)
```

1. Der ESP32 verbindet sich mit dem WLAN. Währenddessen dreht sich der Avatar schon.
2. Er fragt bei Open-Meteo Temperatur, Niederschlag, Wind und Wettercode ab. Die Antwort kommt als JSON.
3. `chooseOutfit()` wählt daraus das Outfit.
4. Die oberen 65 Pixel zeigen das Wetter, darunter läuft das GIF. Es überschreibt den Wetterbereich nie.
5. Schlägt eine Abfrage fehl, bleiben die alten Werte stehen. Ein kleiner roter Punkt oben rechts zeigt das an, und nach einer Minute folgt ein neuer Versuch.

### Warum `.h`-Dateien statt GIFs?

Die Arduino IDE lädt nur das Programm hoch, keine einzelnen Dateien. Deshalb stehen die GIFs Byte für Byte als Zahlenlisten in den `.h`-Dateien. Die Bibliothek AnimatedGIF spielt sie auf dem ESP32 wie normale GIFs ab.

### Technische Daten der Animationen

| Eigenschaft | Wert |
|---|---|
| Größe | 170 × 255 Pixel |
| Bilder | 24, also 15° pro Bild |
| Geschwindigkeit | 10 Bilder pro Sekunde |
| Hintergrund | RGB 24, 24, 33 (`0x18C4` in RGB565) |
| Speicher | rund 180 bis 225 KB pro Outfit, zusammen etwa 820 KB |

## Projektstruktur

```
.
├── README.md
├── weather_avatar_screens.png      Vorschau der Anzeige (Simulation)
├── WeatherAvatar/                  Arduino-Projekt
│   ├── WeatherAvatar.ino           Hauptprogramm
│   └── src/
│       ├── avatars.h               bindet die vier Avatare ein
│       ├── cloudy.h                GIF-Daten
│       ├── sunny.h
│       ├── hot.h
│       └── cold.h
└── Avatar/                         3D-Modelle und Animationen
    ├── build_avatar.py             baut alle Outfits in Blender auf
    ├── avatar_cloudy.blend
    ├── avatar_sunny.blend
    ├── avatar_hot.blend
    ├── avatar_cold.blend
    ├── cloudy.gif                  ganzer Bildschirm, 170 × 320
    ├── cloudy_avatar_only.gif      nur der Avatar, 170 × 255
    └── ...                         ebenso für sunny, hot und cold
```

## Avatare ändern oder ergänzen

### Modell in Blender bearbeiten

Die `.blend`-Dateien lassen sich direkt öffnen und bearbeiten. Kopf, Haare und Kleidungsstücke sind einzelne Objekte. Die Pixel-Textur ist in jeder Datei enthalten. Falls das Modell grau aussieht, **Z** gedrückt halten und **Material Preview** oder **Rendered** wählen.

### Modell per Skript neu aufbauen

1. Eine **leere** Blender-Datei öffnen, denn das Skript löscht alle Objekte der Szene.
2. Im Tab **Scripting** `build_avatar.py` öffnen.
3. Oben das gewünschte Outfit eintragen, zum Beispiel `'sunny'` statt `'cloudy'`:
   ```python
   OUTFIT = globals().get('OUTFIT', 'sunny')
   ```
4. **Run Script** klicken.

### GIF in eine `.h`-Datei umwandeln

```python
name = "sunny"
data = open(f"{name}_avatar_only.gif", "rb").read()
with open(f"{name}.h", "w") as f:
    f.write(f"#pragma once\n#include <Arduino.h>\nconst uint8_t {name}_gif[] PROGMEM = {{\n")
    f.write(",".join(str(b) for b in data))
    f.write("\n};\n")
```

Die neue Datei gehört in `WeatherAvatar/src/`. Ein zusätzliches Outfit muss außerdem in `avatars.h`, in der Liste `Outfit`, in `OUTFIT_NAMES`, in `showOutfit()` und in `chooseOutfit()` eingetragen werden.

## Fehlerbehebung

| Problem | Lösung |
|---|---|
| `Sketch too big` | Partition Scheme auf **Huge APP (3MB No OTA/1MB SPIFFS)** stellen |
| Kein COM-Port sichtbar | Anderes USB-C-Kabel testen, sonst den CH340-Treiber installieren |
| Upload bleibt bei `Connecting...` hängen | **BOOT**-Taste gedrückt halten, bis der Upload startet |
| `No WiFi` auf dem Display | Name und Passwort prüfen, das WLAN muss 2,4 GHz unterstützen |
| `No weather` auf dem Display | Koordinaten mit Punkt schreiben und die Internetverbindung prüfen |
| Display dunkel oder voller Bildrauschen | Display-Pins im Sketch anpassen |
| Temperatur passt nicht zum Standort | `&elevation=` mit der eigenen Höhe in Metern an die Abfrage-Adresse anhängen |

## Stand und Ideen

**Bisher geprüft**
- Die WLAN-Verbindung funktioniert auf dem echten Board.
- Der Sketch lässt sich ohne Codefehler übersetzen.
- Anzeige, Outfitwahl und Animation wurden mit einem simulierten Display getestet.

**Noch offen**
- [ ] Display-Pins und Animation auf dem echten Board bestätigen

**Mögliche Erweiterungen**
- [ ] Eigenes Regenoutfit
- [ ] Uhrzeit oder Vorhersage anzeigen
- [ ] Nachtmodus mit gedimmter Beleuchtung

## Wer hat was gemacht?

| Aufgabe | Von |
|---|---|
| Idee, Konzept und Entscheidungen | Projektinhaber |
| Fotos als Vorlage und Auswahl der Outfits | Projektinhaber |
| Hardware, Einrichtung und Tests am Board | Projektinhaber |
| 3D-Modelle und Blender-Skript | Claude |
| Pixel-Texturen | Claude |
| Rendern der Animationen und GIFs | Claude |
| Arduino-Sketch mit WLAN, Wetter und Anzeige | Claude |
| Diese README | Claude |

Claude ist ein KI-Assistent von [Anthropic](https://www.anthropic.com). Verwendet wurde das Modell Claude Opus 5.6.

## Verwendete Dienste und Bibliotheken

- **Wetterdaten:** [Open-Meteo.com](https://open-meteo.com/), kostenlos für nicht-kommerzielle Nutzung, Daten unter CC BY 4.0
- **3D-Software:** [Blender](https://www.blender.org/)
- **GIF-Wiedergabe:** [AnimatedGIF](https://github.com/bitbank2/AnimatedGIF) von Larry Bank
- **Display:** [Adafruit GFX](https://github.com/adafruit/Adafruit-GFX-Library) und [Adafruit ST7735/ST7789](https://github.com/adafruit/Adafruit-ST7735-Library)
- **JSON:** [ArduinoJson](https://github.com/bblanchon/ArduinoJson) von Benoit Blanchon
- **ESP32-Unterstützung:** [arduino-esp32](https://github.com/espressif/arduino-esp32) von Espressif
