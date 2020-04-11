Dieser Guide beschreibt das Bauen von FFmpeg auf Linux mit CUDA Encoder/Decoder Beschleunigung. **Es werden grundlegende Linuxkentnisse vorausgesetzt! Außerdem sind alle Paketmanager Kommandos auf Ubuntu ausgelegt.**
## Linux installieren:
Zunächst muss eine Linuxdistribution auf dem Rechner installiert werden. Virtuelle Maschinen mit Windows Host funktionieren nicht, da das Passthrough der Grafikkarte hier meist nicht richtig klappt. 

Ich persönlich würde der Einfachkeit und Dokumentation halber Ubuntu 18.04 empfehlen, aber theoretisch sollte jede [hier](https://developer.nvidia.com/cuda-downloads) gelistete Distribution funktionieren. WARNUNG: Ubuntu 19.10 funktioniert (zumindest bei mir) NICHT. Ein auf dieser Version kompiliertes und ausgeführtes FFmpeg funktioniert nicht korrekt.

Es kann vorallem mit neueren NVIDIA-Grafikkarten (20er oder 16er Serie) vorkommen, dass bei Installation sowie beim Starten des Betriebssystems die Grafik stark verzerrt ist und das System sich aufhängt. Dann muss in GRUB in der Zeile
```linux /boot/[...]``` die Option `nomodeset` vor `quiet splash` eingefügt werden (drücke E um in dieses Menü zu kommen, dann CTRL + X zum Booten). Um das ganze permanent zu fixieren, kann nach dem Starten in `/etc/default/grub` in der Zeile `GRUB_CMDLINE_LINUX_DEFAULT` die Option `nomodeset` hinzugefügt werden. Danach das ganze mit `sudo update-grub` in den Bootloader schreiben.

Damit sollte Linux grundsätzlich installiert sein.

## NVIDIA Display- und CUDA-Treiber 
Wir benötigen zum Bauen und Ausführen von CUDA-beschleunigten Programmen sowohl den Display- als auch den CUDA-Treiber von NVIDIA.
### Display-Treiber installieren
Der Ubuntu Installer installiert bereits eine Variante eines NVIDIA-Treibers bei der Installation von Linux. Diesen können wir getrost überschreiben. Jedoch ist es so, dass zur Installation eines neuen Treibers kein Prozess auf dem System auf die Grafikkarte bzw. den Treiber zugreifen darf. Der X-Server, der das GUI von Ubuntu bereitstellt tut aber genau das. Wir müssen deshalb zunächst Ubuntu ohne den X-Server starten.

Dazu stellen wir als default boottarget einen no-gui mode ein: ```sudo systemctl set-default multi-user.target```

Dann rebooten mit `reboot`. Jetzt solltet nur eine Kommandozeile erscheinen, welche nach dem Login fragt. Auftretende Fehler (sofern nicht fatal) können getrost ignoriert werden. 

Login mit User und Passwort, dann  installieren des Display-Treibers mit ```sudo apt install nvidia-driver-<Versionsnummer>```, wobei Versionsnummer die "Latest Long Lived Branch Version" [hier](https://www.nvidia.com/en-us/drivers/unix/) sein sollte. Damit sollte der Displaytreiber installiert sein.

Jetzt können wir Ubuntu wieder auf einem Graphical Target starten. Hierzu ```sudo systemctl set-default graphical.target```, dann wieder neustarten mit ```reboot```.

### CUDA-Treiber installieren
Nun muss noch der CUDA-Treiber installiert werden. 

Hierzu für Ubuntu 18.04 [diese](https://developer.nvidia.com/cuda-downloads?target_os=Linux&target_arch=x86_64&target_distro=Ubuntu&target_version=1804&target_type=debnetwork) Befehle ausführen. Das Ganze kann eine Weile dauern, da das Paket sowohl die Treiber als auch einige Tools enthält und ca. 3GB groß ist.

## FFmpeg kompilieren
Alle nachfolgenden Schritte können im Home-Verzeichnis ~ ausgeführt werden, ich würde aber empfehlen einen extra Ordner (bspw. makeffmpeg) zu erstellen und sie dort auszuführen, damit bei einem Fehlschlag schnell von neu angefangen werden kann.

Um FFmpeg mit CUDA Support bauen zu können brauchen wir die Headerdateien der Library ffnvcodec:
```
git clone https://git.videolan.org/git/ffmpeg/nv-codec-headers.git
cd nv-codec-headers && make && sudo make install
cd ..
```

Dann pullen wir die neueste Version des FFmpeg Repository:
```
git clone https://git.ffmpeg.org/ffmpeg.git
cd ffmpeg
```

Bevor FFmpeg kompiliert werden kann, muss die configuration utility mit den richtigen Parametern aufgerufen werden. Diese konfiguriert die MAKEFILE sodass beim `make` die richtigen Binaries rausfallen.
```
./configure --enable-cuda-sdk --enable-cuvid --enable-nvenc --enable-nonfree --enable-libnpp --extra-cflags=-I/usr/local/cuda/include --extra-ldflags=-L/usr/local/cuda/lib64
```

Jetzt kann ffmpeg kompiliert werden:
`make` oder für multithreaded compile (sehr viel schneller) `make -j <thread_count>` mit der Anzahl an Threads/Kernen der benutzten CPU.

Damit nicht immer der ganze Pfad des Binary angegeben werden muss, können wir mit update-alternatives eine Verlinkung erstellen: ```sudo update-alternatives --install /bin/ffmpeg ffmpeg /home/<username>/<full>/<path>/<to>/<ffmpeg> 100```. 

Falls ffmpeg schon installiert ist (z.B. über apt) dann muss vorher noch das vorinstallierte Binary verschoben werden: ```mv /bin/ffmpeg /bin/ffmpeg_old```. Dieses kann auch registriert werden: ```sudo update-alternatives --install /bin/ffmpeg ffmpeg /bin/ffmpeg_old 50```. Mit ```sudo update-alternatives --config ffmpeg``` kann dann zwischen den Alternativen gewechselt werden.

Kommandos zum Testen können [hier](https://developer.nvidia.com/ffmpeg) gefunden werden.

Ich habe diesen Guide aus dem Gedächtnis geschrieben, es kann also sein dass ich etwas vergessen habe oder etwas falsch ist. Wenn was nicht klappt, einfach bei mir melden