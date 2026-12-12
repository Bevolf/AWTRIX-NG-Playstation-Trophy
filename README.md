# 🏆 Playstation Trophy für AWTRIX NG (Ulanzi TC002)

Home-Assistant-Blueprint, der deine PlayStation-Trophäen auf der Ulanzi TC002 anzeigt:

```
Platin | Gold | Silber | Bronze
```

[![Blueprint importieren](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FBevolf%2FAWTRIX-NG-Playstation-Trophy%2Fblob%2Fmain%2Fplaystation_trophy.yaml)

## Funktionen

- Alle vier Trophäen-Stufen in der unteren Zeile, Aktualisierung bei jeder Änderung
- Frei wählbare obere Zeile (Text, Template oder Sensor) und Icon
- Optionale Progressbar (0–100 %, 1 oder 2 Pixel hoch)
- Ein- und Ausschalten über einen Toggle-Helper
- Farben, Schriftarten, Hintergrund und Effekte einstellbar

## Voraussetzungen

- Ulanzi TC002 mit AWTRIX NG, per MQTT und Discovery in Home Assistant eingebunden
- Home Assistant 2025.2.0 oder neuer
- Vier Trophäen-Sensoren, z. B. aus der PlayStation-Network-Integration
- Ein Toggle-Helper (`input_boolean`)

## Einrichtung

1. Blueprint über den Button oben importieren.
2. Automation aus dem Blueprint erstellen.
3. Uhr, App-Name, Toggle-Helper und Icon wählen.
4. Unter **Bottom line** deine vier Trophäen-Sensoren auswählen (die vorbelegten sind Beispiele).
5. **Display Mode** auf „Two lines“ lassen und **Bottom Line Text** leer lassen.
6. Toggle-Helper einschalten.

## Progressbar (optional)

Im Abschnitt **Progressbar** aktivieren und einen Sensor mit Werten von 0 bis 100 wählen, z. B. deinen Level-Fortschritt. Liefert der Sensor keine Zahl, wird die Bar ausgeblendet.

## Fehlersuche

- **Keine App:** Trace der Automation prüfen und kontrollieren, ob die Uhr den Sensor „MQTT prefix“ liefert.
- **Keine Trophäen:** „One large line“ zeigt nur die obere Zeile.
- **Zeile scrollt:** Icon Width verkleinern.

## Credits

Basiert auf „AWTRIX NG TC002 Create Sensor App“ von Smart Home Junkie.
Erweiterungen (Trophäen, Progressbar): Benjen Zareth.
