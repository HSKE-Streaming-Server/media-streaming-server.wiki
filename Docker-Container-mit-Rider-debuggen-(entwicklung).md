Es ist mittels Rider möglich, eine .NET Core Applikation in einem Docker Container zu debuggen.
## Schritte:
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