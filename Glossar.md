# Über dieses Dokument
Der Sinn dieses Dokuments ist die einheitliche Definition von Begriffen. Dies ist nötig, da wir im Team alle unterschiedliche Levels von Wissen zu diversen Themen haben, aber dennoch diese Begrifflichkeiten zum Kommunizieren brauchen. Dieses Glossar soll also als ein "Nachschlagewerk" dienen, falls ein Begriff mal nicht vollständig bekannt ist. Es enthält außerdem weiterführende Links zu Informationsquellen, welche noch tiefer ins Detail gehen. Alle Angaben natürlich wie immer ohne Gewähr und ohne Gewehr.

***

# Glossar
## Videokompression
"Videokompression dient zur Reduzierung der Datenrate eines digitalisierten Videosignals, um es einfacher speichern oder übertragen zu können" [[Wikipediaartikel Videokompression](https://de.wikipedia.org/wiki/Videokompression)]. Dies ist notwendig, da unkomprimierte Videodateien extrem groß werden können. Als Rechenbeispiel ein fünfminütiges Full HD (1920p zu 1080p) Video mit 60 Bildern pro Sekunde:

```
1920 Pixel * 1080 Pixel = 2.073.600 Pixel pro Bild
60fps * 2.073.600 Pixel pro Bild = 124.416.000 Pixel/s
300 Sekunden * 124.416.000 Pixel/s = 37.324.800.000 Pixel insgesamt
Mit 24Bit pro Pixel: 3 Byte/Pixel * 37.324.800.000 Pixel = 111.974.400.000 Byte ≈ 112 Gigabyte
```
Ziel bei den meisten Kompressionsvarianten ist die Reduktion von Redundanz. Dabei wird zwischen **spatial** und **temporal compression** unterschieden. Hierbei gehen keine Informationen verloren, man spricht von verlustloser Kodierung.

Teilweise wird auch Irrelevanzreduktion betrieben, bei welcher versucht wird diejenigen Informationen auszulassen, welche für den Menschen sowieso nicht wahrnehmbar sind (z.B. Farbunterabtastung durch Reduzierung der Farbinformationen), diese ist aber inhärent verlustbehaftet, da hier immer Informationen verloren gehen.

Ein genereller Überblick kann auch [in diesem Techquickie Video](https://www.youtube.com/watch?v=qbGQBT2Vwvc) gewonnen werden.
### Spatial Compression
Spatial compression, auch **intraframe compression**, reduziert die Redundanz in einem einzelnen Frame (von Latein _intra_ innerhalb, innen). Diese Art der Kompression wird zum Beispiel auch bei JPEG Bildern angewendet. Es wird hierbei generell gesprochen versucht, redundante Bildinformationen zu gruppieren und mit Referenzen zu ersetzen. Allgemeine Beispiele für diese Art von Kompression sind [LZSS](https://en.wikipedia.org/wiki/Lempel%E2%80%93Ziv%E2%80%93Storer%E2%80%93Szymanski) oder [LZW](https://de.wikipedia.org/wiki/Lempel-Ziv-Welch-Algorithmus).

[Computerphile erklärt in diesem Video](https://www.youtube.com/watch?v=Q2aEzeMDHMA) ein spezielles Beispiel eines solchen Algorithmus, dem "Discrete Cosine Transform" (JPEG DCT). Achtung, es wird mathematisch!

### Temporal Compression (und was zur Hölle sind i-, b- und p-Frames)
Temporal compression, auch **interframe compression**, reduziert die Redundanz zwischen aufeinanderfolgenden Frames (von Latein _inter_ zwischen). Da sich in einem Video meist nicht jedes Pixel von Frame zu Frame ändert, sondern manche Regionen eventuell sogar das gesamte Video über gleichbleiben, tritt zwischen Frames viel Redundanz auf. Diese wird durch temporal compression so gut wie möglich eliminiert. 

Generell gesprochen wird hierbei die volle Bildinformation (also jedes Pixel einzeln) nur in vereinzelten, jedoch regelmäßigen Frames codiert. Diese werden auch **i-Frames** genannt und sind entsprechend relativ groß ([siehe Rechenbeispiel](https://github.com/HSKE-Streaming-Server/media-streaming-server/wiki/_new#videokompression)). 

Alle anderen Frames zwischen diesen i-Frames sind entweder **p-Frames** oder **b-Frames**. p-Frames enthalten nur die Änderungen seit dem letzten Frame. Hat ein Video beispielsweise einen statischen Rahmen oder einen Hintergrund, der sich nicht ändert, so müssen diese nicht in jedem Frame codiert werden. Es gibt hierbei Anweisungen für keine Änderung, drehen, verschieben, Farbänderungen usw.. b-Frames funktionieren ähnlich, können hierbei aber auch nachfolgende Frames für Referenzen verwenden. 

Werden beide Techniken richtig angewendet kann so die nötige Datenmenge (oder auch Bitrate, hierzu später mehr) erheblich reduziert werden.

## Ressource/Content
Als Ressource oder Content wird eine kleinst mögliche abspielbare Einheit bezeichnet. Dabei kann es sich zum Beispiel um ein Video in einer Online-Mediathek wie ARD handeln oder um einen Internet Live-Stream wie er beispielsweise von zdf angeboten wird.

## TODO: Bitrate, Qualität und Auflösung, Codec, Container, Corruptions definieren

In [FFmpeg Command Line Beispiele](https://github.com/HSKE-Streaming-Server/media-streaming-server/wiki/FFmpeg-Command-Line-Beispiele) wird nur teilweise auf die Funktionsweise der FFmpeg-Parameter eingegangen. In diesem Abschnitt findet Ihr  **einige** FFmpeg-Parameter vor, die einer detaillierten Erklärung bedürfen.

* **-crf**

Constant Rate Factor (CRF). "Rate control" legt fest, wie viele Bits für jeden Frame verwendet werden. Dies bestimmt letztendlich die Dateigröße und auch die Verteilung der Qualität. 
Der Bereich der CRF-Skala liegt zwischen 0 und 51, wobei 0 verlustfrei, 23 die Standardeinstellung ist und 51 die schlechteste Qualität darstellt. 

Die übliche Nutzung der CRF liegt im Bereich von 20 - 30 für eine akzeptable Qualität (subjektiv).

Hierbei ist zu beachten, dass -crf nur bestimmte Formate und nicht alle Codecs unterstützt (H264/H265/VPX wird unterstützt).
Eine Erhöhung des CRF-Werts um +6 führt zu einer Halbierung der Bitrate/Dateigröße, wohingegen -6 die Bitrate verdoppelt.

* **-preset**

-preset (Voreinstellung) ist eine Liste von mehreren Optionen, die eine bestimmte Kodiergeschwindigkeit im Verhältnis zur Kompressionsrate bietet. 

Eine langsamere Voreinstellung sorgt für eine bessere Komprimierung. In unserem Fall für niedrige Bandbreiten im Bereich von 300 - 800 Kbit/s können wir auf die Optionen `medium, fast, faster` zurückgreifen.

Presets in absteigender Reihenfolge der Encodinggeschwindigkeit:

`1. ultrafast`
`2. superfast`
`3. veryfast`
`4. faster`
`5. fast`
`6. medium – default preset`
`7. slow`
`8. slower`
`9. veryslow`

* **-tune**

Mit -tune kann auf die Besonderheiten eines Inputs eingegangen werden und somit eine Optimierung vorgenommen werden. 

1. `film` – use for high quality movie content; lowers deblocking
2. `animation` – good for cartoons; uses higher deblocking and more reference frames
3. `grain` – preserves the grain structure in old, grainy film material
4. `stillimage` – good for slideshow-like content
5. `fastdecode` – allows faster decoding by disabling certain filters
6. `zerolatency` – good for fast encoding and low-latency streaming
7. `psnr` – ignore this as it is only used for codec development
8. `ssim` – ignore this as it is only used for codec development

* **-profile**

Mit Optionen können die Outputs auf ein bestimmtes H.264-Profil begrenzt werden. Einige Geräte (meist sehr alt oder veraltet) unterstützen nur die eingeschränkteren Profile "Constrained Baseline" oder "Main". Diese Profile können mit -`profile:v- baseline` oder `-profile:v- main` eingestellt werden (nicht empfohlen, da obsolet).

Letztendlich wird bei uns die Einstellung des Profils nicht weiter berücksichtigt, da die meisten modernen Geräte  das "Advanced High Profile" unterstützen. Mit dashavc264:live werden automatisch die Standard-Optionswerte festgelegt, um die Konformität mit dem geeigneten Profil sicherzustellen.

* **-frag-rap**

Alle Fragmente beginnen mit einem Zufallszugriffspunkt. Die Fragmentdauer entspricht möglicherweise nicht genau der, die von `-frag` abgefragt wird, da kodierte Videodaten nicht verändert werden.
