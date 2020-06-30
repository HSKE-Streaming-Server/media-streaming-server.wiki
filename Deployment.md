# Checkliste benötigte Komponenten
Die folgende Liste stellt eine Übersicht aller benötigten Komponenten dar, um das komplette Projekt auf einem Server zu installieren.
ToDo: genaue Bezeichnung TV-Stick, genau Beschreibung der Linuxversionen, Deployment unter Windows??

Betriebssystem: Linux

<details>
   <summary> Checkliste</summary>




## 1. ffmpeg
## 2. .Net Core SDK(ab v. 2.0)(recommend v. 3.1)
## 3. XAMPP (v. 7.4.7-0)
Hinweis: Für die Entwicklung wurde XAMPP verwendet. XAMPP beinhaltet 4., 5. und 6. diese können aber auch als einzelne Programme separat installiert werden.

### 4. Apache HTTP Server(v. 2.4.43)
       
### 5. MySQL
       
### 6. phpMyAdmin (v5.0.2)


## 7. Python (3.8.2)
## 8. Docker (Weiterentwicklung)
## 9. SUNDTEK TVStick(optional)
</details>

# Installation
<details>
   <summary>Installationsanleitung</summary>

ToDo: installtion unter Linux 

## 1. ffmpeg installieren

### 1.1 Download ffmpeg: https://www.ffmpeg.org/download.html oder unter https://github.com/FFmpeg/FFmpeg 

### Clone: https://github.com/FFmpeg/FFmpeg.git

### (Windows)ffmpeg Umgebungsvariable setzen: https://blog.dotmat.de/2017/05/12/windows-eigene-umgebungsvariablen/ 

## 2. .Net Core 3.1 herunterladen und installieren

### 2.1 Download .Net Core 3.1 SDK: https://dotnet.microsoft.com/download 

Entweder XAMPP oder Apache und MySQL einzeln nutzen (Reverse-Proxy einrichten)
## 3. XAMPP herunterladen und installieren (beinhaltet Datenbank-Setup)

<details>
   <summary>Guide</summary>

   ### 3.1 Download v.7.2.31 oder höher: https://www.apachefriends.org/download.html

   ### 3.2 Apache konfigurieren

Um unsere API vom Netz aus aufrufbar zu machen, wollen wir Apache als Reverse Proxy einrichten. Das bedeutet, dass wenn Apache eine Request an "http://localhost/api/[...]" bekommt, diese an unseren Kestrel Application Server (welcher unsere API ausführt) weiterleitet. 

Dafür brauchen wir in der Apache Konfiguration (unter Linux: `/opt/lampp/etc/httpd.conf`, unter Windows C:\xampp\apache\conf\httpd.conf) einen one-liner:
`ProxyPass "/api" "http://localhost:5000"`. Diesen hängen wir einfach ans Ende der Konfigurationsfile an. 
Außerdem sollten diese Module nicht auskommentiert sein: 
   - LoadModule proxy_module modules/mod_proxy.so
   - LoadModule proxy_http_module modules/mod_proxy_http.so

Auf Linux stehen uns weiterhin Unix-Sockets zur IPC zur Verfügung. Diese sollten nach Möglichkeit statt Weiterleitung über HTTP genutzt werden, da sie eine Verbesserung der Performance mit sich bringen.
Hierfür stattdessen die Zeile: `ProxyPass "/api/" "unix:/tmp/kestrel-api.sock|http://localhost/"`

### 3.3 Datenbank SQL-Scripte 
können mit PHP-MyAdmin ausgeführt werden.
Full Script, mit TV, Radio und verschiedenen Mediatheken: https://gist.github.com/niklasstich/05858b124fafa464dc96a9bbbf6448ef

Stand 07.06.2020 (Veraltete Links wurden entfernt)
https://gist.github.com/DominikWiesner/571a858c927cc1a6f3275c939a503f05

Login-Data Script
https://gist.github.com/DominikWiesner/81d59ab988ce65a445f7d9927df2a6a5

Stand 19.06.2020 (+Livestream)
https://gist.github.com/DominikWiesner/acf6d8f723a0d2c359a133e03b52bc69
</details>

## 4. Python installieren

### Downloaden Python: https://www.python.org/downloads/release/python-382/

### Installieren:  
(Windows) Anleitung wie bei ffmpeg. Python als Umgebungsvariable hinzufügen
(Linux) Anleitung: https://docs.python-guide.org/starting/install3/linux/ (Ebenso sollte pip wie in der Anleitung beschrieben installiert werden)

Danach sollten folgenden Module (unter Windows in der CMD und unter Linux in der BASH) installiert werden.

Die Befehle lauten (für Windows wie für Linux):

pip install requests==2.23.0

pip install PyMySQL==0.9.3

pip install pandas==1.0.3

  ## 5. SUNDTEK TV-Stick (optional)

<details>
   <summary>Guide</summary>

   ### Setup

   ### Treiberinstallation auf Linux

Neuestes Installationsskript [hier](http://sundtek.de/media/sundtek_netinst.sh) herunterladen und als root ausführen.
Danach ```mediaclient --installstreamer``` um die Serverkomponente zu installieren.
Der Sundtek-Server startet nach jedem Neustart des Rechners automatisch über eine Servicekomponente.

   ### Einrichtung des Streamingservers

Der Streamingserver ist jederzeit unter http://localhost:22000 zu erreichen. Zuerst muss ein Sendersuchlauf mit dem Tuner durchgeführt werden. Dafür unter 'Setup' den richtigen Stick auswählen, dann Setup starten und mit der richtigen Übertragungsform einrichten. Danach sind alle Sender unter TV/Radio -> Alle zu finden. 

Nun muss eine Playlist erstellt werden, hierfür Klick oben rechts auf Setup, dann Playlist-Namen eingeben und Enter. Es sollten jetzt alle Free-TV- und Radiosender ausgewählt werden. Diese sind anzeigbar indem die drei mit einem Schloss gekennzeichneten Kategorien abgewählt werden. Danach können alle Sender einmal angeklickt werden um sie in die Playlist zu übernehmen.

Nun sollte der Streamingserver bereits funktionstüchtig sein, dies kann mittels dem VLC-Player getestet werden. Hierfür unter Universal Plug'n'Play den Server auswählen und unter TV-Channels einen Sender auswählen.

   ### Technische Einzelheiten

Je nach Setup des Rechners sollten im VLC-Player mehrere Instanzen des Sundtek-Servers zu sehen sein. 
* ```<RECHNERNAME>:tunX``` (IP bei mir 10.195.0.190), wobei X die Numerierung des Tuners ist. Hierbei handelt es sich direkt um den Tuner. Bei Multituner Sticks können hier auch noch mehrere Einträge zu sehen sein.
* ```<RECHNERNAME>:lo``` (IP immer 127.0.0.1 oder Hostname localhost), die Instanz des Sundtek-Servers auf dem lokalen Loopback Netzwerk Interfaces.
* ```<RECHNERNAME>:<INTERFACENAME>``` (IP = Interfaceaddresse, bei mir z.B. 192.168.178.30), diverse Instanzen des Sundtek-Servers auf anderen Netzwerk Interfaces.

Vorallem bei einem Multituner-Setup sollte darauf geachtet werden, nicht direkt den Tuner sondern einen der anderen Instanzen anzusteuern, damit der Content aller Tuner (sowie evtl. Aufnahmen und andere Medien) abgerufen werden kann.

  ### Streaming

  ### Server und UPnP Advertising

Der Sundtek-Server gibt sich selbst über UPnP frei, das bedeutet alle UPnP-fähigen Clients im Netzwerk können ihn sehen und auf ihn zugreifen. Es werden zum einen alle TV- und Radio-Kanäle unter "TV Channels" freigegeben, des weiteren alle erstellten Playlists sowie "Media" und "Recorded TV". Was "Media" ist habe ich noch nicht herausgefunden, jedoch kann über das Webinterface die Aufzeichnung von Sendungen konfiguriert und geplant werden.

  ### Streams
Alle Streams werden über HTTP übertragen. Die entsprechenden Links können z.B. über VLC extrahiert werden. Sie sind in dem Format: ```http://<IP_ADDRESS>:22000/stream/<CHANNEL>```, also beispielsweise ist das Erste über http://localhost:22000/stream/Das%20Erste zu erreichen.

Streamprotokoll: TO BE DETERMINED (mit Wireshark)

Streamformat: MPEG-TS mit mehreren Streams: Video, Audio, Teletext, Spur für Taube usw.


  ### Nützliche Kommandos und Informationen
* ```mediaclient --installstreamer``` zum Installieren des UPnP Streaming-Servers
* ```mediaclient -e``` zum Enumerieren aller angeschlossener Tuner-Sticks, ihres Status' und der Unix-Pfade der entsprechenden Tunerkomponenten
* ```mediaclient --lc``` zeigt an, welche Prozesse auf welche Geräte zugreifen (Achtung: Unix Geräte! 1 Tuner beinhaltet mehr als ein Unix Gerät!)
* ```sudo systemctl status sundtek.service``` und ```sudo systemctl restart sundtek.service```, respektive Status des Sundtek Services anzeigen und neustarten (Linux Grundwissen!).
* Momentan habe ich manchmal noch Probleme damit, den Tuner aus seinem Tiefschlaf zu erwecken. Grund dafür muss noch geklärt werden, evtl. mittels Sundtek Support 
* Das Sundtek Forum (https://support.sundtek.de/) erweist sich zwar als gute Informationsquelle, scheint aber von Sundtek etwas vernachlässigt zu werden. Es gibt teilweise Threads aus 2017 mit grundlegenden Feature Requests, die bis heute nicht implementiert wurden (Paradebeispiel: https://support.sundtek.com/index.php?topic=2343.0).

</details>

  ## 6. Letzte Schritte

1. Apache & MySQL starten (mit XAMPP über Interface)
1. `GrabberTestScript.sql` in phpmyadmin Interface ausführen, um Testdatenbank zu bekommen
1. Reverse Proxy in apache Config einrichten (siehe [hier](https://github.com/HSKE-Streaming-Server/media-streaming-server/wiki/Apache-als-Reverse-Proxy-einrichten)), danach Apache reloaden/restarten
1. `TranscoderConfig.json` und `GrabberConfig.json` anpassen (speziell MySql User und Passwort)
1. Client bauen (`npm install && npm run build`), dann alle Files aus `dist` in webroot kopieren
1. Server bauen (`dotnet build`)
1. Server ausführen (`dotnet run [PATH_TO_API_DLL]`)

Um den API Server richtig zu deployen, noch extra `dotnet publish`, dann den entstandenen Ordner an eine geeignete Stelle verschieben. Sonst debug build.

</details>

# Deployment mit Docker (empfohlen!)

<details>
   <summary>Installationsanleitung</summary>



Benötigt werden hierzu die Docker Engine und docker-compose.
Für Windows Home (mindestens Version 2004 mit WSL 2): https://docs.docker.com/docker-for-windows/install-windows-home/

Für Windows Pro/Edu/Enterprise oder besser: https://docs.docker.com/docker-for-windows/install/

Für Linux: https://docs.docker.com/engine/install/ubuntu/ und https://docs.docker.com/compose/install/

### Hinweis: Unter Windows muss HyperV und Virtualisierung aktiviert sein

Anleitung: https://docs.microsoft.com/de-de/virtualization/hyper-v-on-windows/quick-start/enable-hyper-v

Virtualisierung der CPU:

Dies kann im Taskmanager schnell überprüft werden unter dem Tab Leistung die CPU Anklicken und im rechten unteren Teil findet man die Virtualisierung.

Anleitung: https://support.bluestacks.com/hc/de/articles/115003174386-Wie-kann-ich-Virtualisierung-VT-auf-meinem-PC-aktivieren-


### Debug Builds
Im Root-Verzeichnis dieses Projekts befindet sich eine docker-compose.yaml Datei. Diese definiert alle Services, welche nötig sind um einen Debug Build der Applikation auszuführen.

1. Zunächst einmal alle Container bauen `docker-compose build`
2. Gebaute Container starten: `docker-compose up`
3. Client Repository bauen: Im Client Verzeichnis `npm install && npm run build`
4. Inhalt des `dist` Verzeichnisses nach `docker/web/webroot` im Server-Repository kopieren (z.B. ``cd dist && cp * ../../media-streaming-server/docker/web/webroot``)

Der Service sollte nun unter `localhost:80` erreichbar sein.

### Release Builds

Geplant, aber momentan noch nicht verfügbar.

## Debuggen mit Docker 

<details>
   <summary>Guide</summary>

### Es ist mittels Rider möglich, eine .NET Core Applikation in einem Docker Container zu debuggen.

### Schritte:

1. Jetbrains Rider installieren und mit Studentenkonto aktivieren (bei erstem Starten darauf achten, nicht ausversehen das Docker Plugin zu deaktivieren).
In den Docker Einstellungen muss eventuell noch 'Expose daemon without TLS' aktiviert werden, sonst mag der Docker daemon nicht mit unserem Rider reden :/

![](https://i.imgur.com/29pzMHw.png)

2. Settings > Build, Execution, ... > Docker > Tools überprüfen, ob korrekt (evtl. .exe bei Windows auswählen)

![](https://i.imgur.com/d8l3ucz.png)

3. 'Edit Configurations'

![](https://i.imgur.com/E6qTxsr.png)

4. Neue Konfiguration mit docker-compose anlegen

![](https://i.imgur.com/9USTtba.png)

5. Folgende Werte anlegen (wenn der Server beim Werte ändern plötzlich rot wird, überprüfen ob Docker Service/Daemon läuft, evtl. muss eine eigene Konfiguration unter 'Create new...' angelegt werden.)

![](https://i.imgur.com/KdJ02jO.png)

6. Jetzt können mit Klick auf Debug alle Services gestartet werden. An den API Container wird automatisch ein Remote Debugger angehängt, der es uns ermöglicht, diesen Container voll zu debuggen. Konsolenlogs der Container sind zu finden unter Services > Docker > Compose: docker-compose.yaml > [Dropdown] > [...]_api_1 usw.

![](https://i.imgur.com/Nmb1Z9X.png)
</details>


</details>