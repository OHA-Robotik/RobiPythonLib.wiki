Die `IrSensors`-Klasse liest die drei Infrarotsensoren auf dem Board aus: links, mitte und rechts. Sie ist für Anfänger einfach zu benutzen und bietet direkten Zugriff auf Roh- und Normwerte.

## Aufbau

Beim Erstellen der Klasse werden drei Pins als analoge Eingänge konfiguriert. Jeder dieser Pins ist mit einem IR-Sensor verbunden.

Intern nutzt die Klasse eine Hilfsklasse `_IrSensor`, die zwei Funktionen bietet:

* `read_raw()`: liest den ungefilterten Sensorwert (0–1023)
* `read_value()`: gibt einen normierten Wert zurück (zwischen 0.0 und 1.0)

Die Normierung sorgt dafür, dass Sensorwerte unter 100 als 0.0 und über 924 als 1.0 behandelt werden. Dazwischen wird linear skaliert.

## Attribute

* `left`: linker IR-Sensor
* `middle`: mittlerer IR-Sensor
* `right`: rechter IR-Sensor

Jeder dieser Sensoren hat die Methoden `.read_raw()` und `.read_value()`.

## Methoden

**read\_raw\_values()**
Gibt ein Tupel mit den Rohwerten der drei Sensoren zurück.

**read\_values()**
Gibt ein Tupel mit den normierten Werten zurück.

## Beispiel

```python
from Robi42Lib.robi42 import Robi42
from time import sleep

r = Robi42()

while True:
    left, middle, right = r.ir_sensors.read_values()
    print(f"L: {left:.2f}  M: {middle:.2f}  R: {right:.2f}")
    sleep(0.1)
```