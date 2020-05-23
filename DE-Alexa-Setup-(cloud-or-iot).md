# Alexa-Setup (über _cloud_ oder _IoT_ Adapter)

 Im Gegensatz zur Siri-Anbindung (über den _yahka_ Adapter), habe ich für Alexa (über den [_cloud_](https://github.com/ioBroker/ioBroker.cloud) oder [_IoT_](https://github.com/ioBroker/ioBroker.iot) Adapter) die Möglichkeit, in meinem Modul entsprechende Attribute zu setzen, damit die Geräte möglichst von allein einfach funktionieren. Heißt: Sobald der _cloud_/_IoT_ Adapter aktiv ist, tauchen die Relais und Temperatursensoren von allein im jeweiligen Tab auf (beim _cloud_ Adapter unter "Smart Geräte", beim _IoT_ Adapter unter "Alexa-Geräte").

Dazu gilt zunächst:
* Ein Gerät (bzw. Temperatursensor oder Relais) gilt als "aktiv", wenn der im Steuergerät vergebene Name nicht "n.a." lautet.
* Für Relais gibt es potentiell jeweils zwei Schalter:
    * Ein einfacher an/aus Schalter
    * Ein auto/manuell Schalter

Die automatische Zuordnung funktioniert dann wie folgt:
* Alle aktiven Temperatursensoren werden als Thermostat (read-only) angezeigt.
* Für jedes aktive Relais wird der `auto` State als auto/manuell Schalter angezeigt.
* Alle aktiven Relais, die nicht für die Dosierungssteuerung konfiguriert sind und "licht", "leucht" oder "light" im Namen haben, werden als Licht mit den Optionen an/aus angezeigt.
* Alle übrigen aktiven Relais, die nicht für die Dosierungssteuerung konfiguriert sind, werden als einfacher an/aus Schalter angezeigt.

Zusätzlich zu der automatisch vorgenommen Config hat man natürlich auch die Möglichkeit, die entsprechenden Attribute von Hand zu bearbeiten oder auch alternative Namen anzugeben. So kann man z.B. Aliase für Temperatursensoren oder Relais vergeben, bei denen sich nicht alle Haushaltmitglieder einig sind, wie man sie benennen sollte. ;)


Beispiel: Poolsteuerung unter _cloud_ Adapter "Smarte Geräte"
![Poolsteuerung unter cloud Adapter als Smarte Geräte][alexa-cloud-devices]

Beispiel: Poolsteuerung über _cloud_ oder _IoT_ Adapter in Alexa Geräteliste
![Poolsteuerung über cloud oder IoT Adapter in Alexa Geräteliste][alexa-tablet-view]


## Beispiele für die Verwendung mit Alexa
Hier ein paar Beispiele, wie die oben gezeigten Beispiele mit der Alexa Sprachsteuerung genutzt werden können.

### Beispiel: Relais (Licht) einschalten
> Alexa, schalte das Terassenlicht an.

### Beipsiel: Relais (Bachlauf) ausschalten
> Alexa, Bachlauf aus.

### Beispiel: Relais (Filterpumpe) auf _Auto_-Modus stellen
> Alexa, Filterpumpe auto an.

### Beispiel: Temperatur (Pool) abfragen
> Alexa, wie ist die Temperatur von Pool?


[alexa-cloud-devices]: images/alexa-cloud-devices.png
[alexa-tablet-view]: images/alexa-tablet-view.jpg