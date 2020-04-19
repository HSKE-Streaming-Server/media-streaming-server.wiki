# Setup
## Treiberinstallation auf Linux
Neuestes Installationsskript [hier](http://sundtek.de/media/sundtek_netinst.sh) herunterladen und als root ausführen.
Danach ```mediaclient --installstreamer``` um die Serverkomponente zu installieren.
Der Sundtek-Server startet nach jedem Neustart des Rechners automatisch über eine Servicekomponente.

## Einrichtung des Streamingservers
Der Streamingserver ist jederzeit unter http://localhost:22000 zu erreichen. Zuerst muss ein Sendersuchlauf mit dem Tuner durchgeführt werden. Dafür unter 'Setup' den richtigen Stick auswählen, dann Setup starten und mit der richtigen Übertragungsform einrichten. Danach sind alle Sender unter TV/Radio -> Alle zu finden. 

Nun muss eine Playlist erstellt werden, hierfür Klick oben rechts auf Setup, dann Playlist-Namen eingeben und Enter. Es sollten jetzt alle Free-TV- und Radiosender ausgewählt werden. Diese sind anzeigbar indem die drei mit einem Schloss gekennzeichneten Kategorien abgewählt werden. Danach können alle Sender einmal angeklickt werden um sie in die Playlist zu übernehmen.

Nun sollte der Streamingserver bereits funktionstüchtig sein, dies kann mittels dem VLC-Player getestet werden. Hierfür unter Universal Plug'n'Play den Server auswählen und unter TV-Channels einen Sender auswählen.

## Technische Einzelheiten
Je nach Setup des Rechners sollten im VLC-Player mehrere Instanzen des Sundtek-Servers zu sehen sein. 
* ```<RECHNERNAME>:tunX``` (IP bei mir 10.195.0.190), wobei X die Numerierung des Tuners ist. Hierbei handelt es sich direkt um den Tuner. Bei Multituner Sticks können hier auch noch mehrere Einträge zu sehen sein.
* ```<RECHNERNAME>:lo``` (IP immer 127.0.0.1 oder Hostname localhost), die Instanz des Sundtek-Servers auf dem lokalen Loopback Netzwerk Interfaces.
* ```<RECHNERNAME>:<INTERFACENAME>``` (IP = Interfaceaddresse, bei mir z.B. 192.168.178.30), diverse Instanzen des Sundtek-Servers auf anderen Netzwerk Interfaces.

Vorallem bei einem Multituner-Setup sollte darauf geachtet werden, nicht direkt den Tuner sondern einen der anderen Instanzen anzusteuern, damit der Content aller Tuner (sowie evtl. Aufnahmen und andere Medien) abgerufen werden kann.

# Streaming
## Server und UPnP Advertising
Der Sundtek-Server gibt sich selbst über UPnP frei, das bedeutet alle UPnP-fähigen Clients im Netzwerk können ihn sehen und auf ihn zugreifen. Es werden zum einen alle TV- und Radio-Kanäle unter "TV Channels" freigegeben, des weiteren alle erstellten Playlists sowie "Media" und "Recorded TV". Was "Media" ist habe ich noch nicht herausgefunden, jedoch kann über das Webinterface die Aufzeichnung von Sendungen konfiguriert und geplant werden.

## Streams
Alle Streams werden über HTTP übertragen. Die entsprechenden Links können z.B. über VLC extrahiert werden. Sie sind in dem Format: ```http://<IP_ADDRESS>:22000/stream/<CHANNEL>```, also beispielsweise ist das Erste über http://localhost:22000/stream/Das%20Erste zu erreichen.

Streamprotokoll: TO BE DETERMINED (mit Wireshark)

Streamformat: MPEG-TS mit mehreren Streams: Video, Audio, Teletext, Spur für Taube usw.


# Nützliche Kommandos und Informationen
* ```mediaclient --installstreamer``` zum Installieren des UPnP Streaming-Servers
* ```mediaclient -e``` zum Enumerieren aller angeschlossener Tuner-Sticks, ihres Status' und der Unix-Pfade der entsprechenden Tunerkomponenten
* ```mediaclient --lc``` zeigt an, welche Prozesse auf welche Geräte zugreifen (Achtung: Unix Geräte! 1 Tuner beinhaltet mehr als ein Unix Gerät!)
* ```sudo systemctl status sundtek.service``` und ```sudo systemctl restart sundtek.service```, respektive Status des Sundtek Services anzeigen und neustarten (Linux Grundwissen!).
* Momentan habe ich manchmal noch Probleme damit, den Tuner aus seinem Tiefschlaf zu erwecken. Grund dafür muss noch geklärt werden, evtl. mittels Sundtek Support 
* Das Sundtek Forum (https://support.sundtek.de/) erweist sich zwar als gute Informationsquelle, scheint aber von Sundtek etwas vernachlässigt zu werden. Es gibt teilweise Threads aus 2017 mit grundlegenden Feature Requests, die bis heute nicht implementiert wurden (Paradebeispiel: https://support.sundtek.com/index.php?topic=2343.0).