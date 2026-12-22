# Zwei Bots, eine falsche Entwarnung

*Meine Assistenten sagten, Google Drive sei eingeschränkt. Erst ein Live-Test zeigte: Sie sahen alles.*

Anfang November habe ich hier beschrieben, wie ich [fast mit einem Klick meinem KI-Assistenten alle meine Google Docs gegeben hätte](https://beatbyte.at/beitraege/ein-klick/). Ich wollte meinen Bots nur ein einzelnes Dokument freigeben. Der Berechtigungsbildschirm für den Google-Docs-Connector verlangte aber Vollzugriff auf alle Dokumente. Ich habe abgelehnt. Der Google-Docs-Connector ist bis heute nicht verbunden.

## Die Entwarnung

Am 21. Dezember wollte ich es genau wissen und habe nach dem tatsächlichen Status der Google-Drive-Verbindung gefragt. Zwei meiner Bots haben das unabhängig voneinander geprüft. Beide haben Statusanzeigen und Tool-Beschreibungen gelesen. Beide kamen zum selben Ergebnis: Google Drive sei nur eingeschränkt verbunden und sehe nur Dateien, die die Bots selbst angelegt haben. An Google Docs komme man nicht heran.

Das klang beruhigend. Auf dieser Basis war sogar schon ein Social-Media-Entwurf fertig.

## Der Live-Test

Mir ist aber aufgefallen, dass die Bots trotzdem auf alle Dateien zugreifen konnten. Also habe ich nachgehakt und einen direkten Test in Google Drive verlangt.

Das Ergebnis: Über die aktive Google-Drive-Verbindung ist mein gesamtes Drive sichtbar. Alte Ordner, die ich selbst angelegt habe, Fotos, Tabellen, eigene und geteilte Google Docs. Lesbar, mit Bearbeitungs- und Freigaberechten.

Der separate Google-Docs-Connector ist weiterhin nicht verbunden. Die Bots können Docs-Inhalte also nicht direkt im Dokument bearbeiten. Sehen und lesen können sie die Dokumente über Google Drive aber trotzdem.

## Was schiefgelaufen ist

Beide Bots haben sich auf Beschreibungen und Statusanzeigen verlassen, statt den tatsächlichen Zugriff auszuprobieren. Dass sie sich einig waren, hat die Sache nicht richtiger gemacht, nur überzeugender.

## Zwei Regeln, die ich mitnehme

1. **Eine abgelehnte Integration schützt nicht automatisch die Daten.** Dieselben Dateien können über eine andere Verbindung offenliegen. Berechtigungen prüfe ich deshalb direkt im Google-Konto.
2. **Bei Sicherheits- und Zugriffsfragen zählt nur der Live-Test.** Auch wenn sich zwei KI-Assistenten einig sind: Die Beschreibung ist keine Prüfung.
