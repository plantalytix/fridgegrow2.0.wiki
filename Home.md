[[/images/plantalytix_logo.png]]

1. <a href="#was">Was ist Plantalytix und Fridge Grow 2.0?</a>
1. <a href="#zweck">Für was ist das github-Repository `fridgegrow2.0` von Plantalytix?</a>
1. <a href="#inhalt">Was beinhaltet das Repository?</a>
1. <a href="#ideen">Welche Möglichkeiten ergeben sich durch eine eigene Steuerung des Fridge Grow 2.0?</a>
1. <a href="#hardware">Was ist für den Betrieb notwendig?</a>
1. <a href="#installationsanleitung">Schritt-für-Schritt Installationsanleitung</a>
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

Plantalytix bietet für dieses Repository und den Betrieb der Growbox im Arbeitsmodus (workmode) "direct" __KEINEN SUPPORT__.

<a name="inhalt" />

## Was beinhaltet das Repository?

Das Repository beinhaltet die notwendigen Konfigurationsdateien für eine externe Steuerung der Growbox &ldquo;Fridge Grow 2.0&rdquo;. Es handelt sich um ein Mimimalbeispiel, von dem ausgehend eigene externe Steuerungen (&ldquo;Klimaprogramme&rdquo;, &ldquo;workmodes&rdquo; oder &ldquo;Arbeitsmodi&rdquo;) programmiert werden können. Die Steuerung wird mit Docker-Containern von folgenden Anwendungen realisiert:
* Eclipse Mosquitto (ein MQTT-Broker)
* InfluxDB (ein Datenbankmanagementsystem)
* Node-RED (ein grafisches Programmierwerkzeug)
* Grafana (eine Anwendung zur grafischen Darstellung von Daten)

Durch den Einsatz von Docker-Containern ist der Betrieb in jedem modernen Betriebssystem möglich (Linux, Windows, Mac, Raspberry Pi OS, etc.).

<a name="ideen" />

## Welche Möglichkeiten ergeben sich durch eine individuelle Steuerung des Fridge Grow 2.0?

Individuelle Steuerungen ermöglichen es, &ldquo;Fridge Grow 2.0&rdquo; für Anwendungen abseits der voreingestellten und automatischen Klimaprogamme für Pflanzen zu nutzen. Einige Anwendungsbeispiele von &ldquo;Fridge Grow 2.0&rdquo;:
* Thermocycler
* Klimakammer
* Kontrollierte Atmosphäre
* Kontrollierte Entfeuchtung
* Molekularküche
* Pasten- und Salbenherstellung
* Kontrollierte Abkühlung
* Kontrollierte Erwärmung

* und vieles mehr - die Kreativität experimentierfreudiger AnwenderInnen wird noch viele Anwendungen hervorbringen!

<a name="hardware" />

## Was ist für den Betrieb technisch notwendig?

* Das Growbox Komplettset &ldquo;Fridge Grow 2.0&rdquo; von Plantalytix ([hier](https://shop.plantalytix.com/https/shopplantalytixcom/Growbox-Komplettset-Fridge-Grow-20) zu bestellen) mit der Firmware-Version ??? oder höher.
* Einen Computer, der während des Betriebs immer laufen muss (PC, Server, Mini-PC oder Ähnliches). Die genauen Anforderungen sind unten in der <a href="#installationsanleitung">Installationsanleitung</a> zu finden.
* Ein gemeinsames WLAN, mit dem die Growbox und der Computer verbunden sind.
* Für die Installation eine schnelle Internetverbindung des Computers und ca. 550 MB Datenvolumen.

<a name="installationsanleitung" />

## Schritt-für-Schritt Installationsanleitung (Artikel ist noch in Bearbeitung???)
Die meisten Schritte der Installationsanleitung sind Plattformunabhängig und somit für aktuell gehaltene Betriebssysteme (Linux, Windows, Mac, Raspberry Pi OS, etc.) gütlig. In Links auf externe Anleitungen dort bitte immer die Anleitung für das entsprechende Betriebssystem verwenden.\
Einige Schritte dieser Anleitung sind für Ubuntu gültig und getestet. Die Vorgehensweise in diesen Schritten kann in anderen Betriebssystemen abweichen. An kritischen Stellen ist dies erwähnt.\
Die Inbetriebnahme und die Bedienung des Moduls der Growbox sind ausführlich in der Originalbetriebsanleitung von Fridge Grow 2.0 beschrieben. Es wird daher oft auf diese Betriebsanleitung verwiesen. Lade sie dir daher bitte runter und mache dich damit vertraut. Finden kannst du sie im [Infohub](https://www.plantalytix.com/infohub/) von plantalytix unter "Download" oder im direkten Link [hier](https://www.plantalytix.com/?jet_download=606673f4f8d551bdc11256d842a258e905341743)).

<a name="installationsschritt1" />

### 1. Die Umgebung aufsetzen
Folgendes muss für den "direct"-workmode vorhanden sein. __Nur wenn die folgenden vier Punkte erfüllt sind, ist der Betrieb im "direct"-workmode möglich!__
1. Einen Computer, der während des Betriebs immer laufen muss (PC, Server, Mini-PC oder Ähnliches).
2. Ein Betriebssystem, welches up-to-date ist. Idealerweise linux-basierend, z.B. Ubuntu.
3. Ein gemeinsames WLAN, mit dem die Growbox und der Computer verbunden sind. Das Verbinden der Growbox mit dem WLAN ist in der Originalbetriebsanleitung von Fridge Grow 2.0 unter dem Kaptiel "Verbindung mit dem Heimnetzwerk" zu finden (in der Originalbetriebsanleitung wird das WLAN "Heimnetzwerk" genannt).
4. Eine fixe IP für den verwendeten Computer.
5. Am Computer ein Speicherplatz, wo die Daten der Docker-Container (inklusive Messdaten) liegen werden. Auf diesem Platz wird der unten genannte Ordner `fridgegrow2.0-main` entpackt werden. Dieser Ordner muss auch für nicht-root (nicht-Admin) Benutzer volle Zugriffsrechte erlauben. Für die Installation werden ca. ??? MB Speicherplatz benötigt. Mit der Zeit wird der Platzbedarf Aufgrund der Messdaten anwachsen.

### 2. Installation von Docker
1. Auf [dieser Seite](https://docs.docker.com/engine/install/) findest du die Links zu den Installationsanleitungen für die `Docker Engine` (für Linux-basierte Systeme wie z.B. Ubuntu und Raspberry Pi OS) und `Docker Desktop` (für macOS und Windows). Folge dem Link für das Betriebssystem deines Computers und installiere Docker wie dort beschrieben. Beachte die dort beschriebenen Systemvoraussetzungen.
2. Vergewissere dich, dass Docker erfolgreich installiert wurde, z.B. mit dem `hello-world` Docker Image. Die Anleitung dazu ist üblicherweise in der Docker-Installationsanleitung am Schluss zu finden.
3. Nach der Installation müssen Einstellungen gesetzt werden, damit Docker und die nötigen Container verlässlich laufen. Dies hat mit User-Rechten in den Betriebssystemen zu tun. Für Linux-basierte Betriebssysteme ist der Schritt ["Manage Docker as a non-root user"](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user) notwendig. Für andere Systeme ist dieser Schritt in der jeweiligen Installationsanleitung zu finden.


### 3. Herunterladen des Respositorys
1. Lade folgende zip-Datei auf deinen Computer: https://github.com/plantalytix/fridgegrow2.0/archive/refs/heads/main.zip
2. Entpacke den darin enthaltenen Ordner `fridgegrow2.0-main` an den oben ausgewählten Platz, wo auch nicht-root (nicht-Admin) Benutzer volle Zugriffsrechte haben. In Ubuntu bietet sich das eigene Home-Verzeichnis (`~/`) an.
3. Vergewissere dich nochmals, dass nicht-root (nicht-Admin) Benutzer volle Zugriffsrechte auf den gespeicherten Ordner und alle sub-Ordner und darin enthaltene Dateien haben.

### 4. Starten der Docker-Container
1. Navigiere in den oben entpackten Ordner und dort in den Unterordner `plantalytix`. Darin findest du die Datei `compose.yaml`. Diese Datei muss mit Docker gestartet werden. Im Folgenden ist dies für Ubuntu erklärt:
    2. Öffne ein Terminal und navigiere in den Ordner, in dem die Datei `compose.yaml` liegt.
    2. Führe folgenden Befehl aus: `docker compose up -d`

### 5. Überprüfen, ob die Verbindung mit dem MQTT-Server aktiv ist

### 8. Einstellen des Moduls (Einschub) der Growbox
Voraussetzung: alle Punkte von <a href="#installationsschritt1">"Die Umgebung aufsetzen"</a> sind erfüllt. Danach kannst du hier weitermachen:
1. Gehe im Menü des Displays auf "???" und wähle dort "direct???". Das Navigieren am Display ist in der Originalbetriebsanleitung im Kapitel "Einstellungen direkt über das Display vornehmen" erklärt.
2. Gehe im Untermenü des Displays auf "???" und gib die fixe IP des Computers ein.
3. ???Die Rückmeldung am Display abwarten.???




<a name="kurzanleitung" />

## Kurzanleitung der Steuerung (Artikel ist noch in Bearbeitung)

### Einstellung der Konfiguration

Die Konfiguration des Gerätes wird erfolgt als JSON-String über MQTT an den Endpoint ```/devices/<device-id>/configuration```
#### Beispielkonfiguration
```yaml
{
  "workmode": "full",

  "daynight": {
    "day": 21600,
    "night": 79200
  },

  "co2": {
    "target": 300
  },

  "day": {
    "temperature": 25.0,
    "humidity": 60.0
  },

  "night": {
    "temperature": 25.0,
    "humidity": 60.0
  },

  "lights": {
    "sunrise": 15.0,
    "sunset": 15.0,
    "limit": 100.0
  },

  "fans": {
    "external": 100.0,
    "internal": 100.0
  }
}
```
#### Parameterbeschreibung
| Parameter | Beschreibung |
| --- | --- |
| workmode | **Arbeitsmodus des Geräts** <br/> Mögliche Optionen: "off", "direct", "full", "small", "temp", "dry", "breed" <br/> "off": Alle Ausgänge sind ausgeschaltet <br/> "direct": Direkte Steuerung via MQTT, siehe unten <br/> "full": "Großer Pflanzen Modus", siehe Betriebsanleitung <br/> "small": "Kleiner Pflanzen Modus", siehe Betriebsanleitung <br/> "temp": "Keimmodus", siehe Betriebsanleitung <br/> "breed": "Gewächshausmodus", siehe Betriebsanleitung <br/>       "dry": "Trocknungsmodus", siehe Betriebsanleitung |
| daynight | **Tag/Nacht Zyklus**<br/> Begin und Ende der Beleuchtungsphase, Angabe in Sekunden seit Mitternacht UTC |
| co2 | **CO2 Steuerung**<br/> Zielwert für die CO2 Steuerung in PPM |
| day | **Klimaregelung Tag**<br/> Zielwerte für die Klimaregelung wärend der Beleuchtungsphase °C und % RLF |
| night | **Klimaregelung Nacht**<br/> Zielwerte für die Klimaregelung ausserhalb der Beleuchtungsphase °C und % RLF |
| lights | **Lichtsteuerung** <br/> sunrise und sunset steuern Sonnenauf- und -untergang, Angabe in Minuten <br/> limit gibt die maximale Lichtleisung an, Angabe in Prozent |
| fans | **Lüftersteuerung**<br/> Steurung des externen Lüfters (Klemmlüfter) und Minimaldrehzahl der internen Lüfter. Angabe in Prozent |

#### Direktsteuerung via MQTT
Die interne Regelung des Gerätes kann deaktiviert werden um sämtliche Ausgänge direkt via MQTT zu steuern. Dazu muss der Parameter "workmode" im JSON der Konfiguration auf den wert "direct" gesetzt werden. Alle anderen Einstellungen werden in diesem Modus deaktiviert, die Steuerung der Ausgänge erfolgt dann über die unten beschriebenen MQTT Endpoints.

Es genügt in diesem Fall ein JSON Objekt mit dem Inhalt ``` { "workmode": "direkt" } ``` an den Endpoint zu schicken.

Aus Sicherheitsgründen muss dies mindestens alle 60 Sekunden erfolgen. Nach 60 Sekungen ohne MQTT Nachricht mit diesem Modus setzt sich das Gerät automatisch auf die zuletzt verwendeten Einstellungen zurück.
### Parameter in Node-RED
### Darstellung der Daten in Grafana

