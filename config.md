# Konfiguration

1. [Plantalytix Fridgegrow 2.0](#plantalytix-fridgegrow-20)
2. [Plantalytix AIR](#plantalytix-air)
3. [Plantalytix LIGHT](#plantalytix-light)
4. [Plantalytix Smart Socket](#plantalytix-smart-socket)

## Plantalytix Fridgegrow 2.0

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
| workmode | **Arbeitsmodus des Geräts** <br/> Mögliche Optionen: "off", "direct", "full", "small", "temp", "dry", "breed" <br/> "off": Alle Ausgänge sind ausgeschaltet <br/> "full": "Großer Pflanzen Modus", siehe Betriebsanleitung <br/> "small": "Kleiner Pflanzen Modus", siehe Betriebsanleitung <br/> "temp": "Keimmodus", siehe Betriebsanleitung <br/> "breed": "Gewächshausmodus", siehe Betriebsanleitung <br/>       "dry": "Trocknungsmodus", siehe Betriebsanleitung |
| daynight | **Tag/Nacht Zyklus**<br/> Begin und Ende der Beleuchtungsphase, Angabe in Sekunden seit Mitternacht UTC |
| co2 | **CO2 Steuerung**<br/> Zielwert für die CO2 Steuerung in PPM |
| day | **Klimaregelung Tag**<br/> Zielwerte für die Klimaregelung wärend der Beleuchtungsphase °C und % RLF |
| night | **Klimaregelung Nacht**<br/> Zielwerte für die Klimaregelung ausserhalb der Beleuchtungsphase °C und % RLF |
| lights | **Lichtsteuerung** <br/> sunrise und sunset steuern Sonnenauf- und -untergang, Angabe in Minuten <br/> limit gibt die maximale Lichtleisung an, Angabe in Prozent |
| fans | **Lüftersteuerung**<br/> Steurung des externen Lüfters (Klemmlüfter) und Minimaldrehzahl der internen Lüfter. Angabe in Prozent |

## Plantalytix AIR

#### Beispielkonfiguration
```yaml
{
  "mode": 0,

  "day": {
    "temperature": 25.0,
    "humidity": 60,
    "fixed_speed": 100,
    "max_speed": 100
  },

  "night": {
    "temperature": 25.0,
    "humidity": 60,
    "fixed_speed": 100,
    "max_speed": 100
  },

  "min_speed": 0
}
```
#### Parameterbeschreibung
| Parameter | Beschreibung |
| --- | --- |
| mode | **Arbeitsmodus des Geräts** <br/> Mögliche Optionen: 0, 1, 2, 3 <br/> 0: "Fixe Geschwindigkeit", siehe Betriebsanleitung <br/> 1: "Temperaturregelung", siehe Betriebsanleitung <br/> 2: "Feuchtigkeitsregelung", siehe Betriebsanleitung <br/> 3: "Temperatur und Feuchtigkeitsregelung", siehe Betriebsanleitung  |
| day.temperature | **Zieltemperatur Tag**<br/> Zieltemperatur wärend der Beleuchtung für Modus 1 und 3 |
| day.humidity | **Zielfeuchte Tag**<br/> Zielfeuchtigkeit wärend der Beleuchtung für Modus 2 und 3 |
| day.fixed_speed | **Fixe Geschwindigkeit Tag**<br/> Geschwindigkeit wärend der Beleuchtung für Modus 0 |
| day.max_speed | **Maximalgeschwindigkeit Tag**<br/> Maximale Geschwindigkeit wärend der Beleuchtung für Modus 1, 2 und 3 |
| night.temperature | **Zieltemperatur Nacht**<br/> Zieltemperatur ausserhalb der Beleuchtung für Modus 1 und 3 |
| night.humidity | **Zielfeuchte Nacht**<br/> Zielfeuchtigkeit ausserhalb der Beleuchtung für Modus 2 und 3 |
| night.fixed_speed | **Fixe Geschwindigkeit Nacht**<br/> Geschwindigkeit ausserhalb der Beleuchtung für Modus 0 |
| night.max_speed | **Maximalgeschwindigkeit Nacht**<br/> Maximale Geschwindigkeit ausserhalb der Beleuchtung für Modus 1, 2 und 3 |
| min_speed | **Minimalgeschwindigkeit**<br/> Minimale Geschwindigkeit des Lüfters für alle Modi |

Die Einstellung sämtlicher Geschwindigkeiten erfolgt als Prozentwert

## Plantalytix LIGHT

#### Beispielkonfiguration
```yaml
{
  "day": 21600,
  "night": 79200,
  "max_temperature": 25.0,
  "limit": 100,
  "sunrise": 0,
  "sunset": 0
}
```
#### Parameterbeschreibung
| Parameter | Beschreibung |
| --- | --- |
| day | **Tag/Nacht Zyklus**<br/> Begin der Beleuchtungsphase, Angabe in Sekunden seit Mitternacht UTC |
| night | **Tag/Nacht Zyklus**<br/> Ende der Beleuchtungsphase, Angabe in Sekunden seit Mitternacht UTC |
| max_temperature | **Maximaltemperatur** <br/> Maximal gemessene Temperatur ab der das Licht zu dimmen beginnt  |
| limit | **Maximale Beleuchtungsstärle**<br/> Maximale Ausgangsleistung der Lampe in Prozent |
| sunrise | **Sonnenaufgang**<br/> Dauer des Sonnenaufgangs in Minuten |
| sunset | **Sonnenuntergang**<br/> Dauer des Sonnenuntergangs in Minuten |


## Plantalytix Smart Socket

```yaml
{
  "workmode": "heater",

  "usedaynight": false,

  "daynight": {
    "day": 21600,
    "night": 79200
  },

  "timer": {
    "timeframes": [
      {
        "ontime": 21600,
        "duration": 60
      },
      {
        "ontime": 21600,
        "duration": 60
      },
    ]
  },

  "heater": {
    "day": {
      "on": 25.0,
      "off": 30.0
    },
    "night": {
      "on": 25.0,
      "off": 30.0
    }
  },

  "cooler" {
    "day": {
      "on": 30.0,
      "off": 25.0
    },
    "night": {
      "on": 30.0,
      "off": 25.0
    }
  },

  "humidify" {
    "day": {
      "on": 50.0,
      "off": 60.0
    },
    "night": {
      "on": 50.0,
      "off": 60.0
    }
  },

  "dehumidify" {
    "day": {
      "on": 60.0,
      "off": 50.0
    },
    "night": {
      "on": 60.0,
      "off": 50.0
    }
  },

  "co2" {
    "day": {
      "on": 800,
      "off": 1000
    },
    "night": {
      "on": 800,
      "off": 1000
    }
  }
}
```
#### Parameterbeschreibung
| Parameter | Beschreibung |
| --- | --- |
| workmode | **Arbeitsmodus des Geräts** <br/> Mögliche Optionen: "off", "timer", "heater", "cooler", "humidify", "dehumidify", "co2" <br/> "off": Alle Ausgänge sind ausgeschaltet <br/> "timer": Zeitsteuerung <br/> "heater": Heizungssteuerung <br/> "cooler": Steuerung einer Kühlunh <br/> "humidify": Steuerung eines Luftbefeuchters <br/>       "dehumidify": Steuerung eines Luftentfeuchters <br/> "co2": CO2 Begasung |
| usedaynight | **Tag/Nacht Zyklus verwenden**<br/> Aktivieren oder deaktivieren des Tag/Nacht Zykluses für die Steuerwerte |
| daynight | **Tag/Nacht Zyklus**<br/> Begin und Ende des Tages, Angabe in Sekunden seit Mitternacht UTC |
| timer | **Zeitsteuerung**<br/> Im parameter ```timeframes``` wird ein Array mit Einschaltperioden angegeben. Die ```ontime``` gibt den Einschaltzeitpunkt in Sekunden seit Mitternacht UTC an, ```duration``` die Einschaltdauer in Sekunden |
| heater.day.on | **Heizungssteuerung** <br/> Einschaltpunkt für die Heizung wären der Tagesperiode (°C)|
| heater.day.off | **Heizungssteuerung** <br/> Ausschaltpunk für die Heizung wären der Tagesperiode (°C) |
| heater.night.on | **Heizungssteuerung** <br/> Einschaltpunkt für die Heizung wären der Nachtperiode (°C) |
| heater.night.off | **Heizungssteuerung** <br/> Ausschaltpunk für die Heizung wären der Nachtperiode (°C) |
| cooler.day.on | **Kühlungssteuerung** <br/> Einschaltpunkt für die Kühlung wären der Tagesperiode (°C) |
| cooler.day.off | **Kühlungssteuerung** <br/> Ausschaltpunk für die Kühlung wären der Tagesperiode (°C) |
| cooler.night.on | **Kühlungssteuerung** <br/> Einschaltpunkt für die Kühlung wären der Nachtperiode (°C) |
| cooler.night.off | **Kühlungssteuerung** <br/> Ausschaltpunk für die Kühlung wären der Nachtperiode (°C) |
| humidify.day.on | **Befeuchtungssteuerung** <br/> Einschaltpunkt für die Befeuchtung wären der Tagesperiode (% RLF) |
| humidify.day.off | **Befeuchtungssteuerung** <br/> Ausschaltpunk für die Befeuchtung wären der Tagesperiode (% RLF) |
| humidify.night.on | **Befeuchtungssteuerung** <br/> Einschaltpunkt für die Befeuchtung wären der Nachtperiode (% RLF) |
| humidify.night.off | **Befeuchtungssteuerung** <br/> Ausschaltpunk für die Befeuchtung wären der Nachtperiode (% RLF) |
| dehumidify.day.on | **Entfeuchtungssteuerung** <br/> Einschaltpunkt für die Entfeuchtung wären der Tagesperiode (% RLF) |
| dehumidify.day.off | **Entfeuchtungssteuerung** <br/> Ausschaltpunk für die Entfeuchtung wären der Tagesperiode (% RLF) |
| dehumidify.night.on | **Entfeuchtungssteuerung** <br/> Einschaltpunkt für die Entfeuchtung wären der Nachtperiode (% RLF) |
| dehumidify.night.off | **Entfeuchtungssteuerung** <br/> Ausschaltpunk für die Entfeuchtung wären der Nachtperiode (% RLF) |
| co2.day.on | **CO2 Begasung** <br/> Einschaltpunkt für das CO2 Ventil wären der Tagesperiode (PPM) |
| co2.day.off | **CO2 Begasung** <br/> Ausschaltpunk für das CO2 Ventil wären der Tagesperiode (PPM) |
| co2.night.on | **CO2 Begasung** <br/> Einschaltpunkt für das CO2 Ventil wären der Nachtperiode (PPM) |
| co2.night.off | **CO2 Begasung** <br/> Ausschaltpunk für das CO2 Ventil wären der Nachtperiode (PPM) |

**ANMERKUNG:** Ist der Tag/Nacht Zyklus deaktiviert, werden immer die Steuerparameter für die NACHT verwendet!