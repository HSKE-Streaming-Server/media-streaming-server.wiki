# Design

# Client

# Server

# ffmpeg

# ASP.NET Core

# Datenbank (MySQL)

| Name       	| ID          	| Name        	| Category    	| Tunersource 	| LiveStream 	| ImageLocation 	| Link         	|
|------------	|-------------	|-------------	|-------------	|-------------	|------------	|---------------	|--------------	|
| Datentyp   	| varchar(40) 	| varchar(50) 	| varchar(50) 	| bit(1)      	| bit(1)     	| varchar(250)  	| varchar(250) 	|
| Constraint 	| NOT NULL    	| NOT NULL    	| NOT NULL    	| NOT NULL    	| NOT NULL   	| DEFAULT NULL  	| NOT NULL     	|

***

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

