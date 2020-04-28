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