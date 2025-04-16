[[/images/plantalytix_logo.png]]

1. <a href="#was">Was ist Plantalytix und Fridge Grow 2.0?</a>
1. <a href="#zweck">Für was ist das github-Repository `fridgegrow2.0` von Plantalytix?</a>
1. <a href="#inhalt">Was beinhaltet das Repository?</a>
1. <a href="#ideen">Welche Möglichkeiten ergeben sich durch eine eigene Steuerung des Fridge Grow 2.0?</a>
1. <a href="#hardware">Was ist für den Betrieb notwendig?</a>
1. <a href="#installationsanleitung">Installationsanleitung</a>
1. <a href="#kurzanleitung">Kurzanleitung der Steuerung</a>


<a name="was" />

## Was ist Plantalytix und Fridge Grow 2.0?

Plantalytix bietet smarte Grow-Lösungen für deinen Home Grow. Fridge Grow 2.0 ist die vollautomatische Growbox von Plantalytix. Auf folgenden Seiten findest du mehr Infos und den Shop, wo du das Growbox-Komplettset bestellen kannst.

* [Plantalytix Homepage](https://www.plantalytix.com/)
* [Growbox &ldquo;Fridge Grow 2.0&rdquo; erklärt](https://www.plantalytix.com/growbox-komplettset/)


<a name="zweck" />

## Für was ist das github-Repository `fridgegrow2.0` von Plantalytix?

Das Repository bietet erfahrenen und technisch versierten AnwenderInnen der Growbox &ldquo;Fridge Grow 2.0&rdquo; die Möglichkeit, eigene Steuerungen abseits der vollautomatischen Klimaprogramme zu erstellen. In diesem Repository wird exemplarisch gezeigt, wie die Sensorwerte (Temperatur, relative Feuchtigkeit etc.) der Growbox ausgelesen werden können und Steuerparameter (Heizung, Entfeuchtung etc.) gesetzt werden können.

Für den regulären Gebrauch der Growbox ist dieses Repository nicht geeignet. Dafür wird die Verwendung der vollautomatischen Klimaprogramme von &ldquo;Fridge Grow 2.0&rdquo; empfohlen.

Plantalytix bietet für dieses Repository und den Betrieb der Growbox im Betriebsmodus "???externe Steuerung" __KEINEN SUPPORT__.

<a name="inhalt" />

## Was beinhaltet das Repository?

Das Repository beinhaltet die notwendigen Konfigurationsdateien für eine externe Steuerung der Growbox &ldquo;Fridge Grow 2.0&rdquo;. Es handelt sich um ein Mimimalbeispiel, von dem ausgehend eigene externe Steuerungen (&ldquo;Klimaprogramme&rdquo;) programmiert werden können. Die Steuerung wird mit Docker-Containern von folgenden Anwendungen realisiert:
* Eclipse Mosquitto (ein MQTT-Broker)
* InfluxDB (ein Datenbankmanagementsystem)
* Node-RED (ein grafisches Programmierwerkzeug)
* Grafana (eine Anwendung zur grafischen Darstellung von Daten)

<a name="ideen" />

## Welche Möglichkeiten ergeben sich durch eine individuelle Steuerung des Fridge Grow 2.0?

Individuelle Steuerungen ermöglichen es, &ldquo;Fridge Grow 2.0&rdquo; für Anwendungen abseits der voreingestellten und automatischen Klimaprogamme für Pflanzen zu nutzen. Einige Anwendungsbeispiele von &ldquo;Fridge Grow 2.0&rdquo;:
* Thermocycler
* Klimakammer
* Kontrollierte Atmosphäre
* Molekularküche
* Pasten- und Salbenherstellung
* Kontrollierte Abkühlung
* Kontrollierte Erwärmung

* und vieles mehr - die Kreativität experimentierfreudiger AnwenderInnen wird noch viele Anwendungen hervorbringen!

<a name="hardware" />

## Was ist für den Betrieb notwendig?

* Das Growbox Komplettset &ldquo;Fridge Grow 2.0&rdquo; von Plantalytix ([hier](https://shop.plantalytix.com/https/shopplantalytixcom/Growbox-Komplettset-Fridge-Grow-20) zu bestellen) mit der Firmware-Version ??? oder höher.
* Einen Computer, der während des Betriebs immer laufen muss (PC, Server, Mini-PC oder Ähnliches). Die genauen Anforderungen sind unten in der <a href="#installationsanleitung">Installationsanleitung</a> zu finden.
* Ein gemeinsames WLAN, mit dem die Growbox und der Computer verbunden sind.
* Für die Installation eine Internetverbindung und ca. ??? MB Datenvolumen.

<a name="installationsanleitung" />

## Installationsanleitung (Artikel ist noch in Bearbeitung)

### Voraussetzungen
Das brauchst du im Detail: (tbc)
### Einstellen des Moduls der Growbox
### Installation von Docker
### Herunterladen des Respositorys
### Starten der Docker-Container

<a name="kurzanleitung" />

## Kurzanleitung der Steuerung (Artikel ist noch in Bearbeitung)

### Parameter in Node-RED
### Darstellung der Daten in Grafana

