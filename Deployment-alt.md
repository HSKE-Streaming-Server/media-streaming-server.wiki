## Deployment mit Docker
Benötigt werden hierzu die Docker Engine und docker-compose.
Für Windows Home (mindestens Version 2004 mit WSL 2): https://docs.docker.com/docker-for-windows/install-windows-home/

Für Windows Pro/Edu/Enterprise oder besser: https://docs.docker.com/docker-for-windows/install/

Für Linux: https://docs.docker.com/engine/install/ubuntu/ und https://docs.docker.com/compose/install/
### Debug Builds
Im Root-Verzeichnis dieses Projekts befindet sich eine docker-compose.yaml Datei. Diese definiert alle Services, welche nötig sind um einen Debug Build der Applikation auszuführen.

1. Zunächst einmal alle Container bauen `docker-compose build`
2. Gebaute Container starten: `docker-compose up`
3. Client Repository bauen: Im Client Verzeichnis `npm install && npm run build`
4. Inhalt des `dist` Verzeichnisses nach `docker/web/webroot` im Server-Repository kopieren

Der Service sollte nun unter `localhost:80` erreichbar sein.

### Release Builds
Geplant, aber momentan noch nicht verfügbar.

## Traditionelles Deployment

Vorraussetzungen: 

* Apache & MySQL (bevorzugt XAMPP)
* .NET Core Runtime 2.0+ & ASP.NET Core Runtime
* ffmpeg installieren und als PATH hinzufügen
* Beide git Repositories heruntergeladen

1. Apache & MySQL starten (mit XAMPP über Interface)
1. `GrabberTestScript.sql` in phpmyadmin Interface ausführen, um Testdatenbank zu bekommen
1. Reverse Proxy in apache Config einrichten (siehe [hier](https://github.com/HSKE-Streaming-Server/media-streaming-server/wiki/Apache-als-Reverse-Proxy-einrichten)), danach Apache reloaden/restarten
1. `TranscoderConfig.json` und `GrabberConfig.json` anpassen (speziell MySql User und Passwort)
1. Client bauen (`npm install && npm run build`), dann alle Files aus `dist` in webroot kopieren
1. Server bauen (`dotnet build`)
1. Server ausführen (`dotnet run [PATH_TO_API_DLL]`)

Um den API Server richtig zu deployen, noch extra `dotnet publish`, dann den entstandenen Ordner an eine geeignete Stelle verschieben. Sonst debug build.