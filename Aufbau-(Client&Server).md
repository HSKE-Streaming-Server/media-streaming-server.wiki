# Design

<details>
   <summary>Description</summary>

## Paketdiagramm

![](https://raw.githubusercontent.com/HSKE-Streaming-Server/media-streaming-server/master/pics/server_package_diagram.jpg)

## Sequenzdiagramm

![](https://raw.githubusercontent.com/HSKE-Streaming-Server/media-streaming-server/master/pics/squenzdiagramm.jpg)



</details>

# Client

<details>
   <summary>Description</summary>

## View Komponenten 

![](https://raw.githubusercontent.com/HSKE-Streaming-Server/media-streaming-server/master/pics/ClientKomponenten.png)

## Architektur

In diesem Projekt wird Flux als Design Muster verwendet, um die alle Daten in Client zu verwalten. 
Flux ist die Anwendungsarchitektur, die Facebook zum Erstellen clientseitiger Webanwendungen verwendet. Es ergänzt die zusammensetzbaren Ansichtskomponenten durch die Verwendung eines unidirektionalen Datenflusses.
Flux Struktur besteht aus verschiedenen Stationen, die die Daten durchlaufen sollen.

Actions, Mutations, und States.

![](https://facebook.github.io/flux/img/overview/flux-simple-f8-diagram-1300w.png)

In dem Vue Komponent wird ein Action durch “dispatch” aufgerufen, ` store.dispatch("source/fetchAllSources", routeTo.params.source)`

in der Funktion fetchAllMedia wird ein “Mutations” durch commit aufgerufen. `commit("SET_ALL_Sources", response.data);`

Als Mutation SET_ALL_MEDIA wird ein State media gesetzt, und gespeichert. Damit man diese Daten irgendwo in der Applikation zugreifen kann. `SET_ALL_Sources(state, sources) {
    state.media = media;
  }` 

Einer der Vorteile dieses Patterns ist: es wird nicht notwendig die selbe funktion in mehreren Komponenten aufzurufen., sondern eine Funktion wird in eine .js Datei gespeichert und immer von einer Action aufgerufen.

### Struktur: 

![](https://i.imgur.com/XQbf2rb.png)

### Deployment



#### local testing

for local testing, it might be neccessary to add this line to the `.htaccess` inside the apache's webroot.

```
Header set Access-Control-Allow-Origin "*"
```

#### Project setup
```
npm install
```

##### Compiles and hot-reloads for development
```
npm run serve
```

##### Compiles and minifies for production
```
npm run build
```

##### Lints and fixes files
```
npm run lint
```

### Customize configuration
See [Configuration Reference](https://cli.vuejs.org/config/).

### JSON Server setup
```
npm i json-server
```

### JSON Server run
```
json-server --watch json-api-server.json
```

### run JSON server and Vue.js dev server
```
npm start
```


</details>

# Server

<details>
   <summary>Description</summary>


## API

<details>
   <summary>List</summary>

### `get` http://serveradress

`response`: Website

---

### `post` http://serveradress/authenticate

`body`:

```
{
	'token':string
}
```

`response`: 

```
{
	'success':bool,
	'userdata':{
		'username':string
	}
}
```

---

### `post` http://serveradress/login

`body`:

```
{
	'username':string,
	'password':string
}
```

`response`: 

```
{
	'success':bool,
	'userdata':{
                'token':string
	}
}
```


### `post` http://serveradress/logout

`body`:

```
{
	'token':string,
}
```

`response`: 

```
{
	'success':bool,
}
```
---

### `post` http://serveradress/categories

`body`:

```
{
	'token':string,
}
```

`response`: 

```
[
    "category1", "category2", ...
]
```

---

### `post` http://serveradress/media

`body`:

```
{
        'token': string
	'category': string
}
```

> source = ZDF, DMAX, Television, Radio, etc...


`response`: 

```
{
	'media':[{
		'id':string, (GUID)
		'name':string,
		'image':string,
		'type':string,
		'description':string,
		...
	}]
}
```

---

### `post` http://serveradress/stream


`body`:

```
{
        'token': string
	'streamid': string, (GUID)
	'settings': {
		'VideoPresetId': number, (Preset-ID)
		'AudioPresetId': number  (Preset-ID)
	}
}
```

`response`: 

```
{
	'stream_link': string,
	'actual-settings': {
		'video': number, (preset-ID)
		'audio': number  (preset-ID)
	}
}
```

> Want to get stream settings back, if wanted settings arent suppported

---

### `post` http://serveradress/presets

`body`:

```
{
	'token':string,
}
```

`response`:

```
{
	'videoPreset':[{
		'presetID': number, 
                'displayName':string,
		'resolutionX': number, 
		'resolutionY': number, 
		'bitrate': number
		...}],
	'audioPreset':[{
		'presetID': number,
                'displayName':string, 
		'bitrate': number 
		...}]
}
```

### `post` http://serveradress/keepalive

`body`:

```
{
        'token': string
	'audiopreset': number, (preset-ID)
	'videopreset': number, (preset-ID)
	'transcodedVideoUri': string, (.mpd path)
}
```

`response`: 

```
{
	
}
```
---

### `post` http://serveradress/detail

`body`:

```
{
        'token': string
	'streamId': string
}
```
`response`: 

```
{
	'id':string, (GUID)
	'name':string,
	'image':string,
	'type':string,
	'description':string,
	...
}
```

</details>

## ffmpeg

<details>
   <summary>Details</summary>

**FFmpeg Transcodierung:**

Auswal von Inputdatei und Generierung von Outputdatei

(Der Input kann sowohl eine lokale Datei, als auch eine URL sein)
`ffmpeg -i "inputname.format" "outputname.format"`

Wichtige Parameter:
* `-y ; Überschreiben von Output-Dateien`
* `-f Typ ; Angeben eines Formats`
* `-r:v Wert ; Framerate Video`
* `-c:v Codecname ; neues Videoencoding`
* `-c:a Codecname ; neues Audioencoding`
* `-c:v copy ; Videostream wird kopiert`
* `-c:v:2 Codecname ; Videostream 2 der Mediendatei ausgewählt, sofern vorhanden`
* `-filter:v scale="720:480" ; Auflösung wird auf 480p geändert`
* `-filter:v scale="720:-i" ; Bildschirmhöhe wird automatisch berechnet - kann bei H.264/H.265 zu problemen führen.`
* `-crf Wert ; Constant Rate Factor, höherer Wert -> schlechtere Qualität und höhere Kompression,` [siehe Glossar](https://github.com/HSKE-Streaming-Server/media-streaming-server/wiki/Glossar)
* `-q:v Wert (-qp Wert bei H.264/265) ; Variable Bitrate, bestimmt Videoqualität, wird von CRF variabel eingestellt`
* `-preset Typ ; Gibt die Encodinggeschwindigkeit für CRF an, einstellbar zwischen ultrafast und veryslow`
* `-tune Typ ; Optimierung für Input-Typen für CRF z.B. Wenn der Input ein Film oder eine Animation ist`
* `-maxrate Wert ; Maximalwert einer variablen Bitrate, muss mit -bufsize verwendet werden`
* `-bufsize Wert ; Passt im genannten Intervall die Bitrate an (Höhere Bufsize -> Höhere Bitrate-Schwankungen)`
* `-pix_fmt Typ; Angeben eines Pixel Formats -> Farbunterabtastung (Legt fest wie Pixel in einer Gruppe sich die Farbinformationen teilen)`

Beim Erstellen eines MPEG-DASH Streams wird auf -crf, -preset, -maxrate und -bufsize zurückgegriffen (empfohlen).

**Erstellen einer Manifest-Datei (MPEG-DASH):**

Generierung eines Ordners "output" mit einer Manifest-Datei und konvertiert die mp4-Dateien in Streams in demselbem Verzeichnis 

`MP4Box -dash 2000 -rap -frag-rap  -bs-switching no -profile "dashavc264:live" "output_5000.mp4" "output_2000.mp4"  "output_audio.m4a" -out "output/output.mpd"`

`MP4Box` wird zur Generierung von Inhalten verwendet werden, die der MPEG-DASH-Spezifikation entsprechen.

Parameter:
* `-dash Zeit(ms) ; Segmentiert die Datei mit der angegeben Segmentdauer in Blöcke`
* `-rap ; Erzwingt, dass Segmente mit zufälligen Zugriffspunkten beginnen (sog. Keyframes). Trotz -dash entspricht die Segmentdauer möglicherweise nicht genau den Anforderungen, da codierte Videodaten nicht geändert werden.`
* `-frag-rap ; Erstellt Sub-Segmente innerhalb von Segmenten`
* `-bs-switching Wert ; Festlegen des Bitstream-Modus (no -> Generierung von DASH-Inhalten)`
* `-profile Typ ; Nutzung aufgrund von Kompatibilitätsgründen` [siehe Glossar](https://github.com/HSKE-Streaming-Server/media-streaming-server/wiki/Glossar)
* `-out ; Gibt den Namen der Ausgabedatei für MPD an (relativen Pfad).`

**Commands fuer hardwarebeschleunigtes Transcodieren:**

Inputformat, welches Grafikkarte unterstuetzt, vorrausgesetzt (siehe https://developer.nvidia.com/ffmpeg)



Video -> H265, Audio -> Copy
`ffmpeg -hwaccel cuda -hwaccel_output_format cuda -i source2.webm -c:v hevc_nvenc -c:a copy output.ts`

Video -> H265, Audio -> AAC 32k/s
```ffmpeg -hwaccel cuda -hwaccel_output_format cuda -i source2.webm -c:v hevc_nvenc -c:a libfdk_aac -profile:a aac_he_v2 -b:a 32k output.ts```

Video -> H264, Audio -> Copy
```ffmpeg -hwaccel cuda -hwaccel_output_format cuda -i source2.webm -c:v h264_nvenc output.ts```

Video -> H264, Audio -> AAC 32k/s
```ffmpeg -hwaccel cuda -hwaccel_output_format cuda -i source2.webm -c:v h264_nvenc -c:a libfdk_aac -profile:a aac_he_v2 -b:a 32k output.ts```

</details>

</details>

# Datenbank (MySQL)

<details>
   <summary>Details</summary>

| Name       	| ID          	| Name        	| Category    	| Tunersource 	| LiveStream 	| ImageLocation 	| Link         	| Description    	|
|------------	|-------------	|-------------	|-------------	|-------------	|------------	|---------------	|--------------	| --------------	|
| Datentyp   	| varchar(40) 	| varchar(100) 	| varchar(20) 	| bit(1)      	| bit(1)     	| varchar(250)  	| varchar(250) 	| varchar(350) 		|
| Constraint 	| NOT NULL    	| NOT NULL    	| NOT NULL    	| NOT NULL    	| NOT NULL   	| DEFAULT NULL  	| NOT NULL     	| DEFAULT NULL 		|

***
Ressource/Content siehe (Glossar)[https://github.com/HSKE-Streaming-Server/media-streaming-server/wiki/Glossar]

****ID****

Die ID ist ein SHA1-Hash aus dem URI-Link zur Ressourcce/zum Content. Sie wird als Primärschlüssel verwendet.
In der Regel sind SHA-1-Hashes nicht länger als 40 Zeichen, weshalb hier ein varchar(40) Datentyp ausgewählt wurde.

***

****Name****

Ist der Name der Ressource/des Contents. Z.B.: Rosamunde Pilcher - Evitas Rache.

***

****Category****

Beschreibt die Herkunft der Ressource/des Contents. Im Fall von Rosamunde Pilcher - Evitas Rache, wäre es 'zdf', da dort die URI hin verweist.

***

****Tunersource****

Wird als Bool verwendet. Zeigt an, ob die Ressource/der Content vom Tuner stammt. Diese Information ist wichtig, da der Tuner lediglich nur eine Ressource/ein Content gleichzeitig wiedergeben kann.

***

****LiveStream****

Wird als Bool verwendet. Zeigt an, ob die Ressource/der Content ein Live-Stream (z.B. ZDF) ist. Dies ist wichtig, um dem Client mehr Übersicht anzubieten.

***

****ImageLocation****

Enthält eine URI, die auf ein Bild, z.B. eine Videos/einer Sendung verweist. So kann dem Clienten ein Bild zu der Ressource/dem Content angezeigt werden. Falls jedoch keine URI vorhanden sein sollte, wird der Inhalt standardmäßig auf Null gesetzt.

***

****Link****

Enthält eine URI, die auf eine Resource/einen Content verweist. Diese wird als Input (-I) für FFMPEG verwendet.

***


****Description****

Die Beschreibung kann bis zu 350 Zeichen umfassen und soll dem Benutzer einen Eindruck über den Content geben.

</details>