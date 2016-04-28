# Mitmach FAQ
## Setup
Hier arbeitet ein RaspberryPi mit einem raspbian als Betriebssystem und einem USB-RS485 Adapter, angeschlossen nach der Bedienungsanleitung des Steuergeräts.

Einfach die letzte Version von https://github.com/bogeyman/gallipoli/releases herunterladen, auspacken und einen Dump mit 

    python gallipoli-vX.X/python/python/rawdump.py | tee dumpABC.log

starten. Immer einen anderen Namen für dumpABC.log wählen, sonst wird die alte Datei überschrieben. Stoppen mit Ctrl-C. Die Datei zippen und per Mail schicken.

### Verkabelung 
ACHTUNG - ohne Gewähr:

RS485 ist ein serieller Bus über zwei Adern (Leitung A und B), empfohlen wird von der Bedienungsanleitung ein verdrilltes Kupferkabel aka normales Telefonkabel. Die Masse sollte immer auf dem zweiten Adernpaar mitgeführt werden.

Siehe auch [https://www.mikrocontroller.net/articles/RS-485](https://www.mikrocontroller.net/articles/RS-485)

Alle verbundenen Geräte werden als Bus d.h. hintereinander angeschlossen. Immer Leitung A auf Leitung A, und Leitung B auf Leitung B.

`RS10 <--->  Heizung <--->  PI  (Geräte)`

`A ---------- A --------- A  (Leitung)`

`B ---------- B --------- B (Leitung)`

`GND ------- GND ------- GND (Leitung)`

`12V ------- 12V (Leitung)`

Die Raumstation braucht auf dem zweiten Adernpaar einmal Masse und +12v von der Heizungssteuerung.

FÜR DEN PI: Das zweite Adernpaar des Telefonkabel werden beide an die Masse angeschlossen. Wir brauchen keine 12V

Das Netz empfiehlt Endwiderstände am Anfanggerät und am Endgerät, es kann aber auch ohne klappen. Ich habe damit noch keine Erfahrung gemacht, aber eine Anleitung findet sich im obigen Link, sind nur drei Widerstände. Falls Störungen auftauchen, sollte das der erste Schritt sein. Manche USB-RS485 Adapter haben auch einen Kippschalter mit dem der schon eingebaute Endwiderstand aktiviert werden kann.


## Ich habe Infos und/oder Dumps/Logfiles. Wohin damit?
Gerne an per mail am gamma(at)valar.de

## Wie installiere ich den daemon und was macht er genau?
Die Installation via dem debian Packetsystem klappt noch nicht, daher bleibt nur der manuelle weg:

    sudo apt-get install munin munin-node
    cd gallipoli-vX.X 
    subo bash install

Das Update auf eine neue Version kann genauso gemacht werden. 

Installiert wird der daemon, der alle bekannten Nachrichten, die von der Heizungssteuerung kommen in eine Datei `/var/log/gallipoli.log` speichert. Fehler und Syncronisationen werden unter `/var/log/gallipoli.err` abgelegt. Zusätzlich gibt es ein Munin Skript, dass die drei z.Z. bekannten Temperaturen (siehe [Protokoll](Protokoll)) darstellt. 

## Ich habe keine Raumstation RS10 - Was kann ich beitragen?
Auch ohne Raumstation RS10 ist ein Mitschnitt (Dump) der seriellen Kommunikation durchaus hilfreich und das Feedback, ob und was der gallipoli deamon loggt. Ein Mittschnitt von einer Minute sollte mehr aus ausreichen, weniger sollte es aber auch nicht sein. Die genaue Bezeichnung und die Version des Steuergerät nicht vergessen, wird kurz nach dem Einschalten des Stroms auf dem Display angezeigt.

## Ich habe eine Raumstation RS10 oder sogar eine Steuersoftware
Super! Wunschliste, am besten mit jeweils separaten Dumpfiles:
- Zunächst ist ein Dump von einer Minute mit nichts anderem als dem Steuergerät sinnvoll, um eventuelle Unterschiede zu erkennen.
- Heizung, RaspberryPi und Raumstation/Steuersoftware verdrahten, Heizung einschalten und erstmal nur mitschneiden, ohne weitere Interaktionen. So sollten Handshakes und Initialisierungen erkennbar sein.
- Einzelne Aktionen der Raumstation/Steuersoftware mitschneiden. Für mich besonders interessant:
    - Warmwasser-Temperatur verändern
    - Party-Taste
    - Sonstige Werte verändern
    - usw.
- Die genaue Bezeichnung und die Version des Steuergerät nicht vergessen, wird kurz nach dem Einschalten des Stroms auf dem Display angezeigt.

## Meine Frage wurde nicht beantwortet!
Fragen gerne an per mail am gamma(at)valar.de
