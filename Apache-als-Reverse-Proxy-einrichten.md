Um unsere API vom Netz aus aufrufbar zu machen, wollen wir Apache als Reverse Proxy einrichten. Das bedeutet, dass wenn Apache eine Request an "http://localhost/api/[...]" bekommt, diese an unseren Kestrel Application Server (welcher unsere API ausführt) weiterleitet. 

Dafür brauchen wir in der Apache Konfiguration (unter Linux: `/opt/lampp/etc/httpd.conf`, unter Windows C:\xampp\apache\conf\httpd.conf) einen one-liner:
`ProxyPass "/api" "http://localhost:5000"`. Diesen hängen wir einfach ans Ende der Konfigurationsfile an. 
Außerdem sollten diese Module nicht auskommentiert sein: 
   - LoadModule proxy_module modules/mod_proxy.so
   - LoadModule proxy_http_module modules/mod_proxy_http.so


Auf Linux stehen uns weiterhin Unix-Sockets zur IPC zur Verfügung. Diese sollten nach Möglichkeit statt Weiterleitung über HTTP genutzt werden, da sie eine Verbesserung der Performance mit sich bringen.
Hierfür stattdessen die Zeile: `ProxyPass "/api/" "unix:/tmp/kestrel-api.sock|http://localhost/"`