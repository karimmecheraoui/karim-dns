# Pi-hole

Pi-hole ist für größere DNS-Blocklisten ausgelegt.

## Grundablauf

1. Pi-hole im Heimnetz installieren und eine feste lokale IP-Adresse vergeben.
2. Weboberfläche öffnen.
3. Unter **Adlists** eine vertrauenswürdige, lizenzrechtlich freigegebene Listenquelle hinzufügen.
4. Listen aktualisieren und die Query-Logs prüfen.
5. Geräte über DHCP/DNS der FRITZ!Box auf Pi-hole verweisen lassen.

Achte darauf, dass IPv6-Geräte nicht unbemerkt einen anderen DNS-Resolver verwenden. Die genaue Netzwerkkonfiguration hängt vom Router und Heimnetz ab.
