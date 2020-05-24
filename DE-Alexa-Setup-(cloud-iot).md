# Alexa-Setup (über _cloud_ oder _IoT_ Adapter)

Im Gegensatz zur Siri-Anbindung (über den _yahka_ Adapter), hat der Adapter für Alexa (über den [_cloud_](https://github.com/ioBroker/ioBroker.cloud) oder [_IoT_](https://github.com/ioBroker/ioBroker.iot) Adapter) die Möglichkeit, entsprechende Attribute zu setzen, damit die Geräte möglichst von allein erkannt werden und einfach funktionieren. Heißt: Sobald der _cloud_ oder _IoT_ Adapter aktiv ist, tauchen die Relais und Temperatursensoren von allein im entsprechenden Tab des Adapters auf (beim _cloud_ Adapter unter "Smart Geräte", beim _IoT_ Adapter unter "Alexa-Geräte"). Für das Zusammenspiel mit dem ProCon.IP Adapter ist eigentlich nichts weiter nötig, wenn man den _cloud_ oder _IoT_ Adapter bereits eingerichtet hat.

## Auto-Setup für die Erkennung durch _cloud_ und _IoT_ Adapter
Die automatische Einrichtung des ProCon.IP Adapters für die Zusammenarbeit mit dem _cloud_ und _IoT_ Adaptern basiert auf Annahmen, die im Folgenden noch erläutert werden.

Unabhängig von der Alexa-Anbindung gilt:
* Ein Gerät (bzw. Temperatursensor oder Relais) gilt als "aktiv", wenn der im Steuergerät vergebene Name nicht "n.a." lautet.
* Für Relais gibt es potentiell jeweils zwei Schalter (_read/write_ States), die genutzt werden können:
    * Ein einfacher an/aus Schalter
    * Ein auto/manuell Schalter

Die automatische Zuordnung funktioniert dann wie folgt:
* Alle aktiven Temperatursensoren werden als _Thermostat (read-only)_ angezeigt.
* Für jedes aktive Relais wird der `auto` State als _Auto/Manuell-Schalter_ angezeigt.
* Alle aktiven Relais, die nicht für die Dosierungssteuerung konfiguriert sind und "licht", "leucht" oder "light" im Namen haben, werden als Licht mit den Optionen An/Aus angezeigt.
* Alle übrigen aktiven Relais, die nicht für die Dosierungssteuerung konfiguriert sind, werden als einfacher _An/Aus-Schalter_ angezeigt.

Zusätzlich zu der automatisch vorgenommen Konfiguration hat man natürlich auch die Möglichkeit, die entsprechenden Attribute von Hand zu bearbeiten oder auch alternative Namen anzugeben. So kann man z.B. Aliase für Temperatursensoren oder Relais vergeben, bei denen sich nicht alle Haushaltmitglieder einig sind, wie man sie benennen sollte. ;)


### Beispiel: Poolsteuerung unter _cloud_ Adapter "Smarte Geräte"
![Poolsteuerung unter cloud Adapter als Smarte Geräte][alexa-cloud-devices]

### Beispiel: Poolsteuerung über _cloud_ oder _IoT_ Adapter in Alexa Geräteliste
![Poolsteuerung über cloud oder IoT Adapter in Alexa Geräteliste][alexa-tablet-view]


## Sprachanweisungen für Alexa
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