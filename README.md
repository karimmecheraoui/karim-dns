# karim-dns

DNS-Filterprojekt für FRITZ!Box und andere DNS-Filter.

Dieses Repository sammelt Dokumentation, Hinweise zur Einrichtung und – sobald die jeweiligen Nutzungsrechte geklärt sind – kompatible Filterlisten.

## Projektstatus

- [x] Öffentliches Repository angelegt
- [x] Dokumentations-Grundgerüst
- [ ] Eigene, rechtlich freigegebene Filterliste
- [ ] Regelmäßige Aktualisierung und Validierung

## Schnellstart: FRITZ!Box

Die FRITZ!Box kann je nach Modell und FRITZ!OS-Version eigene DNS-Filterlisten bzw. Domainsperren nur eingeschränkt verwalten. Prüfe deshalb zuerst die konkrete Funktion und das Limit deiner Firmware.

1. Öffne `http://fritz.box`.
2. Aktiviere bei Bedarf die **Erweiterte Ansicht**.
3. Suche in den Einstellungen nach **Internet / Filter / Listen** bzw. der Kindersicherung.
4. Importiere oder übernimm nur eine Liste, die zum Format und Limit deiner FRITZ!Box passt.
5. Teste anschließend einzelne Domains und kontrolliere, ob legitime Webseiten versehentlich blockiert werden.

Für größere Listen ist ein eigener DNS-Filter wie Pi-hole oder AdGuard Home meist besser geeignet. Siehe [Pi-hole](docs/PIHOLE.md) und [AdGuard Home](docs/ADGUARD.md).

## Listen

Im Ordner [lists/](lists/README.md) steht, welche Listen hier gepflegt werden. Es wird derzeit **keine fremde Datenbank mitgeliefert**.

## Rechte und Herkunft

Eine öffentlich erreichbare GitHub-Datei ist eine Weiterverbreitung. Eine Erlaubnis zur privaten Nutzung reicht dafür nicht automatisch aus. Vor der Veröffentlichung fremder Listen müssen die schriftlichen Rechte ausdrücklich auch öffentliche Bereitstellung, Spiegelung und ggf. Bearbeitung/Formatumwandlung abdecken.

Die SvenDNS-Schutzliste ist deshalb in diesem Repository nicht enthalten. Sie darf erst hinzugefügt werden, wenn eine schriftliche Erlaubnis genau diese öffentliche Veröffentlichung und die geplante Verarbeitung abdeckt. Den ursprünglichen Urheberhinweis und alle vorgeschriebenen Hinweise dürfen wir nicht entfernen oder verändern.

- Nutzungsbedingungen: https://www.svendns.de/nutzungsbedingungen/#schutzliste
- Kontakt: info@svendns.de

## Mitwirken

- Nur Quellen mit nachvollziehbarer Herkunft und klaren Nutzungsrechten verwenden.
- Änderungen mit Datum, Quelle und Zweck dokumentieren.
- Neue Regeln vor Veröffentlichung auf Fehlalarme testen.
- Keine vollständigen fremden Listen ohne passende Freigabe committen.

## Haftungshinweis

DNS-Filter können Webseiten, Apps oder Funktionen versehentlich blockieren. Eine Filterliste ist keine vollständige Sicherheitslösung und ersetzt weder Updates noch Geräteschutz.
