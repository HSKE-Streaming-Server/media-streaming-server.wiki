Dieser Guide beschreibt wie der Server "nginx" verwendet werden kann, um einen Media-Stream zu streamen. Das ganze wird auf Linux eingerichtet und dient allerdings nur als proof of concept und wird in Zukunft nicht verwendet, da es zu statisch ist. Wir werden später eine API für diesen Zweck entwickeln.
Nichts­des­to­trotz möchte ich euch zeigen wie das ganze funktioniert, da ich viel dabei gelernt habe.

## Linux installieren:
Zunächst habe ich Linux auf einer VirtualBox installiert, da ich selber Windows auf meinem Rechner verwende. Die jeweiligen Downloads dazu habe ich euch hier verlinkt:

[Linux/Ubuntu](https://ubuntu.com/download/desktop)

[VirtualBox](https://www.virtualbox.org/wiki/Downloads)

Habt ihr die jeweilige Software heruntergalden, kann man mit der Installation von VirtualBox beginnen.
Hat man dies erfolgreich erledigt, kann man auch schon mit der Einrichtung einer solchen Virtuellen Box beginnen.
Dafür startet ihr "VirtualBox.exe" im Verzeichnis "Programme"->"Oracle"->"VirtualBox" (standart installation).
Danach klicken wir auf "Neu" und wir werden gebeten, einen Namen (frei wählbar) und einen "Typen"->Linux sowie eine "Version"->Ubuntu anzugeben. Danach könnt ihr noch die Größe des Arbeitsspeichers angeben. Anschließend klickt ihr auf "Erzeugen", und ihr könnt die Größe der Festplatte angeben (10GB sind bei diesem Proof of Concept völlig ausreichend, den Rest würde ich auf default lassen). Klicken wir nochmal auf "Erzeugen" können wir die VirtualBox im Main Menü sehen. Doch bevor wir sie starten müssen wir noch ein paar Dinge erledigen.

Klicken wir einmal auf unsere VirtualBox, erscheint rechts eine Auflistung. Hier können wir noch wichtige Settings ändern.

System: 

Machen wir einen Doppelklick auf System erscheint ein "Untermenü". Auf diese klicken wir auf "Prozessor" und können die Anzahl der Kerne erhöhen. (Ich habe 4 eingestellt)

Massenspeicher: 

In diesem Untermenü klicken wir auf das CD-Icon, unter "Controller: IDE". Es erscheint rechts ein Fenster mit "Attribute". Dort klicken wir wieder auf das CD-Icon und wählen die Ubuntu .iso aus, beziehunsweise wählen wir den Pfad aus, der auf die Datei zeigt.

Netzwerk:

Zu guter Letzt, möchen wir ja auch noch mit der VirtualBox ins Internet gehen können und wöhlen bei "Netzwerk"->"Adapter 1" aus . Dort aktivieren wir "Netwerkadapter aktivieren" und wählen bei "Angeschlossen an:"->"Netzwerkbrücke aus". Als Name habe ich den "Realtek...Family Controller".

Jetzt können wir endlich die VirtualBox starten. Ist dies geschehen, müsst ihr lediglich Ubuntu nach euren Verhältnissen installieren. Ist die Installation vollendet, können wir auch schon mit dem eigentlichen Stream-Server fortfahren.

## Streaming-Server installieren und einrichten

Zunächst installieren wir  nginx:
```
sudo apt update
sudo apt install nginx
```

Nach der installation startet der Server automatisch, und wir können schon die erste Website auf "localhost" in der adress-bar des Browsers sehen und legen folgende Ordner/Datei-Struktur an:
Die Dafür notwendigen Dateien sind im Anhang verfügbar.
```bash
.
+-- /var
|   +-- /www
    |   +-- /live
        |   +-- master_3744.m3u8
        |   +-- /master_3744
            |   +-- /00469
                |   +-- /master_3744_01099.ts
                |   +-- /master_3744_01100.ts
                |   +-- /master_3744_01101.ts
                |   +-- /master_3744_01102.ts
                |   +-- /master_3744_01103.ts
                |   +-- /master_3744_01104.ts
```

Zu guter Letzt müssen wir dem Server noch mitteilen, dass es neue Seiten gibt.
Dafür öffnen wir den Ordner "sites-enabled".

```
cd /etc/nginx/sites-enabled
```

Dort erstellen wir die Datei "live".

```
sudo nano live
```
und schreiben folgendes hinein:
```
server {
       listen 81;
       listen [::]:81;

       server_name test-server;

	location / {
	root /var/www/html;
	index index.html;
	}
	location /live/ {
	root /var/www/;
	}
}
```
Der Server hört auf den Port :81 und heißt test-server.
Natürlich könnten wir hier auch noch die index.html verändern, ist aber für unser Beispiel irrelevant.


Zum Abschluss müssen wir nun lediglich den Server neu starten:
```
sudo service nginx restart
```

und den Link:
```
localhost:81/live/master_3744.m3u8
```
in einen Media-Player unsere Wahl eingeben.

(In Browsern wird es ein Cross-Origin Problem geben, was allerdings für dieses Beispiel noch keinen großen Einfluss hat)


Falls es Problem gibt, oder Fehler in der Dokumentation sind, gerne bei mir melden.




