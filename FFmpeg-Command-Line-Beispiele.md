**FFmpeg Transcodierung**

Auswal von Inputdatei und Generierung von Outputdatei

(Der Input kann sowohl eine lokale Datei, als auch eine URL sein)
`ffmpeg -i "inputname.format" "outputname.format"`

Wichtige Parameter:
* `-r:v Wert ; Framerate Video`
* `-c:v Codecname ; neues Videoencoding`
* `-c:a Codecname ; neues Audioencoding`
* `-c:v copy ; Videostream wird kopiert`
* `-c:v:2 Codecname ; Videostream 2 der Mediendatei ausgewählt, sofern vorhanden`
* `-filter:v scale="720:480" ; Auflösung wird auf 480p geändert`
* `-filter:v scale="720:-i" ; Bildschirmhöhe wird automatisch berechnet - kann bei H.264/H.265 zu problemen führen.`
* `-crf Wert ; Constant Rate Factor, höherer Wert -> schlechtere Qualität und höhere Kompression, siehe Glossar`
* `-q:v Wert (-qp Wert bei H.264/265) ; Variable Bitrate, bestimmt Videoqualität, wird von CRF variabel eingestellt`
* `-preset Typ ; Gibt die Encodinggeschwindigkeit für CRF an, einstellbar zwischen ultrafast und veryslow`
* `-tune Typ ; Optimierung für Input-Typen für CRF z.B. Wenn der Input ein Film oder eine Animation ist`
* `-maxrate Wert ; Maximalwert einer variablen Bitrate, muss mit -bufsize verwendet werden`
* `-bufsize Wert ; Passt im genannten Intervall die Bitrate an (Höhere Bufsize -> Höhere Bitrate-Schwankungen)`

Beim Erstellen eines MPEG-DASH Streams wird crf, preset, maxrate und bufsize empfohlen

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