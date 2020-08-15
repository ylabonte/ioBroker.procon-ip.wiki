## Installation über das _latest_ Repository

**Der Adapter ist inzwischen über das _latest_ Repository von ioBroker verfügbar.** 🥳

Ihr könnt das _latest_ Repository bei euch aktivieren, in dem ihr
* in der Oberfläche des admin Adapters oben auf "System" (das ist das kleine Maulschlüssel-Icon) klickt. 
* Dort landet ihr dann automatisch im Tab "Haupteinstellungen", wo ihr bei _Aktiver Verwahrungsort_ im Dropdown einfach "latest" auswählen könnt.
* Anschließend das Speichern nicht vergessen und ggf. die Adapterliste neu laden.

fertig.

Wer den Adapter nicht zuvor über Github installiert hatte, sieht ihn dann nun in der Liste der Adapter. Wer den Adapter vorher schon in seiner Liste hatte, hat nun die Möglichkeit gewonnen, den Adapter zukünftig hierüber zu aktualisieren.


**Achtung! Die Umstellung betrifft nicht nur den ProCon.IP Adapter!** Ihr solltet also für euch bewusst entscheiden, ob ihr auch die anderen Adapter aus dem _latest_ Repository installieren bzw. aktualisieren wollt oder lieber nicht. Falls nicht, würde ich euch empfehlen, nach der Installation/Aktualisierung des einzelnen Adapters auf dem selben Weg wieder auf das _stable_ bzw. "default" Repository zurückzustellen.  
Tendenziell sind die über das _stable_ Repository veröffentlichten Adapterversionen als "stabil" erprobt. Dafür dauert es bei einigen Adaptern recht lange, bis Aktualisierungen (eben auch solche mit neuen Features) angeboten werden. Bei den Adapterversionen, die über das _latest_ Repository verfügbar sind, handelt es sich um neuer und daher eben auch nicht so lange getestete/erprobte Versionen, die potenziell auch eher Fehler enthalten können. Dafür gibt es hier einige Adapter, wie auch den ProCon.IP, die über das _stable_ Repository gar nicht verfügbar sind.


## Installation aus beliebiger Quelle

Solange der Adapter nicht in den offiziellen ioBroker Repos verfügbar ist, muss er über die github.com URL (https://github.com/ylabonte/ioBroker.procon-ip/) oder direkt auf der Konsole mittels npm installiert werden. Wer den zweiten Weg gehen möchte, sollte sich soweit auskennen, dass er im Zweifelsfall mit google selber ans Ziel kommt. Für alle anderen gibt es dann noch den Weg über den Admin Adapter:

1. Zur Installation kann man einfach in der Oberfläche des admin Adapters auf den Menüpunkt „Adapter“ gehen.
2. Über das github Icon ("Installation aus eigener URL") oben in der Leiste öffnet man dann einen Dialog.
    ![Installations-Dialog öffnen][install-step2]
3. In dem Dialog wählt man dann den zweiten Tab ("BELIEBIG") aus und
4. fügt die folgende URL in das Textfeld ("URL oder Dateipfad") ein:  
    https://github.com/ylabonte/ioBroker.procon-ip/  
    ![Dialog-Tab wechseln und URL einfügen][install-step4]

[install-step2]: images/install-step2.jpg
[install-step4]: images/install-step4.jpg
