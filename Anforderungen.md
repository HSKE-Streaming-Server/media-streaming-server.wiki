# INPUT 1: Grabbing von Videodaten über TV-Stick

* Es muss möglich sein, einen Sender über den TV-Stick zu empfangen und anzusehen (Sowohl Video als auch Audio)
* Es muss möglich sein, alle frei empfangbaren Sender über den TV-Stick zu grabben
* Es muss möglich sein, jederzeit den momentanen Sender umzuschalten.
* Es muss möglich sein, eine Liste der empfangbaren Sender zu ermitteln.
* Der aktuell angeschaute Kanal muss an die Output-Pipeline weitergegeben werden.

# INPUT 2: Grabbing von Videodaten durch Verbindungen zu Mediatheken

* Es muss möglich sein, Inhalte von Mediatheken in der Datenbank zusammeln.
* Es muss möglich sein, abgelaufene Inhalte aus der Datenbank zu entfernen.
* Es muss möglich sein, Inhalte in der Datenbank zu aktualisieren.

# OUTPUT: Videokonvertierung zu Codec XYZ
* Die Codecs der Helferbibliothek müssen vom Player unterstützt werden
* Die Bibliothek muss eine breite Auswahl an Codecs enthalten.
* Das Codieren und Decodieren muss möglichst performant sein.
* Die Bibliothek sollte GPU-Beschleunigt werden können.
* Das Codieren muss die Datei möglichst stark komprimieren.
* Das Codieren sollte möglichst verlustfrei sein.
# Client-Webseite

## Anforderungen

### Funktional Anforderungen:

* Die Website soll ein Video streamen.
* Die Website soll ein Link von dem Streaming Server erhalten.
* Die Website soll ein Media Player verwenden.
* Der Client könnte die Qualität und Bitrate einstellen.
* Der Client könnte ein bestimmtes Stream auswählen
* Die Website könnte ein Login System verwenden.
* Der Benutzer kann zwischen verschiedenen Streams wählen

### Nicht Funktional Anforderungen:

* Die Webseite soll einfach zu verwenden sein.

## Userstories

Die folgenden Userstories sind nach der Vorlage aus SWT1 erstellt:

```
Als <Benutzerrolle>
Möchte ich <Funktionalität/Systemverhalten>
So dass <fachlicher Wert für den Benutzer/Kunden bzw. wirtschaftlicher Nutzen>

```
* Als Benutzer möchte ich zwischen verschiedenen Medien wählen können so dass ich immer das Streamen kann, was ich gerade sehen will.
* Als Benutzer möchte ich das Video pausieren können
* Als Benutzer möchte ich das Video fortsetzen können
* Als Benutzer möchte ich den Videocodec (Bitrate) festlegen können
* Als Benutzer möchte ich die Lautstärke des Stream festlegen können
* Als Benutzer möchte ich das Video in Vollbild sehen können
* Als Benutzer möchte ich das Video minimieren können
* Als Benutzer möchte ich die Auflösung festlegen können
* (Optional) Untertitel anzeigen lassen
* (Optional) Geschwindigkeit 
* (Optional) Als Benutzer möchte ich mich einloggen können so dass nur ich auf meine Medien zugreifen kann
* (Optional) Als Benutzer  möchte ich mich ausloggen können so dass niemand in meiner Abwesenheit meinen Account nutzen kann.