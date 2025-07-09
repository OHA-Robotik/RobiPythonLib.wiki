## Attribute

Durch die Buttons Klasse stehen die folgenden Attribute zur Verfügung, die jeweils ein `DigitalBoardPin`-Objekt darstellen:

  - `up`: Die "Hoch"-Taste.
  - `down`: Die "Runter"-Taste.
  - `center`: Die "Mitte"-Taste.
  - `left`: Die "Links"-Taste.
  - `right`: Die "Rechts"-Taste.

## Verwendung

Du kannst den Zustand jeder Taste durch Aufrufen der `.value()`-Methode auf dem entsprechenden Attribut abfragen.

### Beispiel

Das folgende Beispiel zeigt, wie man kontinuierlich den Zustand der "Mitte"-Taste überprüft. Wenn die Taste gedrückt wird, wird "Knopf ist gedrückt" ausgegeben, ansonsten "Knopf ist nicht gedrückt".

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