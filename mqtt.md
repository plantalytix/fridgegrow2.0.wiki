# MQTT Endpoints

Alle unsere Geräte schreiben unter ```/devices/<device-id>/sensors``` ihre aktuellen Messwerte und unter ```/devices/<device-id>/outputs``` den aktuellen Zustand ihrer Ausgängeauf den MQTT Server. Diese Endpoints werden jede Sekunde aktualisiert.

Die Konfiguration der Geräte erfolgt über den Endpoint ```/devices/<device-id>/configuration``` als JSON. Die jeweilig unterstüzten Einstellungen finden sich in der [Konfigurations Dokumentation](config)

Wird auf den Konfigurationsendpoint ```/devices/<device-id>/configuration``` ein JSON mit dem Inhalt ```{ "mqttcontrol": true }``` geschrieben wird das Gerät in den Direktsteuermodus versetzt. Die interne Regelung des Geräts ist dann deaktiviert und alle Ausgänge können direkt über MQTT Endpoints unter ```/devices/<device-id>/control``` angesteuert werden.

Der Direktsteuermodus hat zur Sicherheit einen Timeout. Nach 60 Sekunden wird das Gerät automatisch auf die zuletzt verwendete Konfiguration zurückgesetzt und arbeitet wieder mit der internen Regelung. Für eine permanente Direktsteuerung muss also ```{ "mqttcontrol": true }``` mindestens alle 60 Sekunden auf ```/devices/<device-id>/configuration``` geschrieben werden.

## Unterstützte Endpoints pro Gerät

  - [Plantalytix Fridgegrow 2.0](#plantalytix-fridgegrow-20)
  - [Plantalytix AIR](#plantalytix-air)
  - [Plantalytix LIGHT](#plantalytix-light)
  - [Plantalytix Smart Socket](#plantalytix-smart-socket)

### Plantalytix Fridgegrow 2.0

#### Sensoren

| Endpoint | Beschreibung |
| --- | --- |
| temperature | **Temperatur** <br/> Aktuell gemessene Temperatur, in grad Celsius |
| humdity | **Luftfeuchtigkeit** <br/> Aktuell gemessene Luftfeuchtigkeit, in Prozent relativer Luftfeuchte |
| co2 | **CO2 Gehalt** <br/> Aktuell gemessener CO2 Gehalt, in PPM |

#### Ausgänge

| Endpoint | Beschreibung |
| --- | --- |
| dehumidifier | **Entfeuchtung** <br/> Schaltzustand der Entfeuchtung, 0 oder 1 |
| heater | **Heizung** <br/> Aktuelle Leistung der Heizung, 0 - 1 |
| light | **Beleuchtung** <br/> Aktuelle Leistung der Lampe, 0 - 1 |
| co2 | **CO2 Begasung** <br/> Schaltzustand des CO2 Ventils, 0 oder 1 |
| fan-internal | **Interne Lüfter** <br/> Aktuelle Leistung der internen Lüfter, 0 - 1 |
| fan-external | **Externe Lüfter** <br/> Aktuelle Leistung der externen Lüfter (Klemmventilator), 0 - 1 |
| fan-backwall | **Rückwand Lüfter** <br/> Aktuelle Leistung der Lüfter auf der Rückwand, 0 - 1 |

#### Steuereingänge

| Endpoint | Beschreibung |
| --- | --- |
| dehumidifier | **Entfeuchtung** <br/> Ein-/Ausschalten der Entfeuchtung, 0 oder 1 |
| heater | **Heizung** <br/> Steuerung der Leistung der Heizung, 0 - 1 |
| light | **Beleuchtung** <br/> Steuerung der Leistung der Lampe, 0 - 1 |
| co2 | **CO2 Begasung** <br/> Ein-/Ausschalten des CO2 Ventils, 0 oder 1 |
| fan-internal | **Interne Lüfter** <br/> Steuerung der Leistung der internen Lüfter, 0 - 1 <br/> Steuert nur die Mindestleistung, je nach gemessener Temperatur der Heizung im Gerät wird die Leistung automatisch erhöht |
| fan-external | **Externe Lüfter** <br/> Steuerung der Leistung der externen Lüfter (Klemmventilator), 0 - 1 |
| fan-backwall | **Rückwand Lüfter** <br/> Steuerung der Leistung der Lüfter auf der Rückwand, 0 - 1 |

### Plantalytix AIR

#### Sensoren

| Endpoint | Beschreibung |
| --- | --- |
| temperature | **Temperatur** <br/> Aktuell gemessene Temperatur, in grad Celsius |
| humdity | **Luftfeuchtigkeit** <br/> Aktuell gemessene Luftfeuchtigkeit, in Prozent relativer Luftfeuchte |
| day | **Tag/Nacht Sensor** <br/> Zustand des Lichtsensors zur Messung von Tag/Nacht, 0 oder 1 |

#### Ausgänge

| Endpoint | Beschreibung |
| --- | --- |
| fan | **Lüfter** <br/> Aktuelle Leistung des Lüfters, 0 - 1 |

#### Steuereingänge

| Endpoint | Beschreibung |
| --- | --- |
| fan | **Lüfter** <br/> Steuerung der Leistung des Lüfters, 0 - 1 |

### Plantalytix LIGHT

#### Sensoren

| Endpoint | Beschreibung |
| --- | --- |
| temperature | **Temperatur** <br/> Aktuell gemessene Temperatur, in grad Celsius |
| humdity | **Luftfeuchtigkeit** <br/> Aktuell gemessene Luftfeuchtigkeit, in Prozent relativer Luftfeuchte |


#### Ausgänge

| Endpoint | Beschreibung |
| --- | --- |
| light | **Lampe** <br/> Aktuelle Leistung der Lampe, 0 - 1 |

#### Steuereingänge

| Endpoint | Beschreibung |
| --- | --- |
| light | **Lampe** <br/> Steuerung der Leistung der Lampe, 0 - 1 |


### Plantalytix Smart Socket

#### Sensoren

| Endpoint | Beschreibung |
| --- | --- |
| temperature | **Temperatur** <br/> Aktuell gemessene Temperatur, in grad Celsius |
| humdity | **Luftfeuchtigkeit** <br/> Aktuell gemessene Luftfeuchtigkeit, in Prozent relativer Luftfeuchte |
| co2 | **CO2 Gehalt** <br/> Aktuell gemessener CO2 Gehalt, in PPM |


#### Ausgänge

| Endpoint | Beschreibung |
| --- | --- |
| relais | **Steckdose** <br/> Aktueller Schaltzustand der Steckdose, 0 oder 1 |

#### Steuereingänge

| Endpoint | Beschreibung |
| --- | --- |
| relais | **Steckdose** <br/> Steuerung der Steckdose, 0 oder 1 |