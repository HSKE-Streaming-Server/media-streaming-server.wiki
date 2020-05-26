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