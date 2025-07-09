# `Buttons`-Klasse

Die `Buttons`-Klasse dient zur Initialisierung und Verwaltung der fünf Tasten (`Hoch`, `Runter`, `Mitte`, `Links`, `Rechts`) auf dem Board. Sie kapselt die Pin-Konfiguration und bietet eine einfache Schnittstelle, um den Zustand jeder Taste abzufragen.


## Übersicht

Diese Klasse erbt von `base_module.BaseModule` und konfiguriert bei der Initialisierung fünf digitale Eingangspins, die den physischen Tasten auf dem Board entsprechen.

## Pin-Konfiguration

Jede Taste wird mit den folgenden Parametern initialisiert, die für das Auslesen der Werte wichtig sind:

* **Modus**: `DigitalBoardPin.IN`
  → Der Pin ist als digitaler Eingang konfiguriert.

* **Pull-Widerstand**: `DigitalBoardPin.PULL_UP`
  → Ein interner Pull-up-Widerstand ist aktiviert.
  → **Wenn eine Taste *nicht* gedrückt wird**, liest der Pin einen HIGH-Pegel (`1`).
  → **Wenn eine Taste gedrückt wird**, liest der Pin einen LOW-Pegel (`0`).

## Attribute

Folgende Attribute stehen über die `Buttons`-Klasse zur Verfügung. Jedes davon ist ein `DigitalBoardPin`-Objekt:

* `up`: Die „Hoch“-Taste
* `down`: Die „Runter“-Taste
* `center`: Die „Mitte“-Taste
* `left`: Die „Links“-Taste
* `right`: Die „Rechts“-Taste

---

## Verwendung

Den Zustand einer Taste kannst du mit `.value()` auf dem jeweiligen Attribut abfragen.
Da `PULL_UP` verwendet wird:

* `.value()` gibt `1` zurück, wenn **nicht gedrückt**
* `.value()` gibt `0` zurück, wenn **gedrückt**

Für eine intuitivere Abfrage bietet sich `not` an:

```python
not r.buttons.center.value()
```

## Beispiel

Das folgende Beispiel überprüft kontinuierlich den Zustand der „Mitte“-Taste:

```python
from Robi42Lib.robi42 import Robi42
from time import sleep

r = Robi42()

while True:
    center_is_pressed = not r.buttons.center.value()

    if center_is_pressed:
        print("Knopf ist gedrückt")
    else:
        print("Knopf ist nicht gedrückt")

    sleep(0.1)
```
