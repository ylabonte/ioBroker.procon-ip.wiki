# ioBroker States
Im Grunde erweitert der ProCon.IP Adapter die bestehende ioBroker Installation um Datenpunkte - sogenannte _States_ - der ProCon.IP Poolsteuerung. Diese States können `read-only` sein, also nur Werte zum Auslesen liefern oder aber `read/write` und damit schaltbar sein. Die States sind hierarchisch gruppiert. Um einen Eindruck zu vermitteln, wie das aussieht, hier ein paar Screenshots.

## Read/Write States in ioBroker

### Schaltbare Relais
![Schaltbare Relais][relays]

## Read-Only States in ioBroker

### CPU-Temperatur der Poolsteuerung und Kanisterfüllstand
![CPU-Temperatur und Kanister-Füllstände][cputemp-canister]

### Messwerte der Chlor- und pH-Elektroden
![Elektroden-Messungen][electrodes]

### 1-Wire Temperatursensoren
![1-Wire Temperatursensoren][temperatures]


[cputemp-canister]: images/screenshot-canister-cputemp.jpg
[electrodes]: images/screenshot-electrodes.jpg
[relays]: images/screenshot-relays.jpg
[temperatures]: images/screenshot-temperatures.jpg