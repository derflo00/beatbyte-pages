# Warum ein toter Server nicht melden kann, dass er tot ist

*Mein Homeserver war zwei Stunden offline, und mein Server-Alarm blieb still. Seitdem überwacht ein externer Dienst, ob noch Lebenszeichen kommen.*

## Der stille Alarm

Am 24. Dezember war mein Homeserver rund zwei Stunden komplett offline. Lokale Dienste darauf funktionierten nicht – aber mein eingerichteter Server-Alarm blieb komplett still.

Der Grund ist im Nachhinein fast peinlich simpel: Der Alarm-Webhook wird vom Server selbst verschickt. Wenn der Server abstürzt oder keinen Strom mehr hat, kann er natürlich auch keine Warnung mehr absetzen.

## Die Übergangslösung

Eine Übergangslösung davor war eine stündliche Routine, bei der mein KI-Bot aktiv nachsieht, ob der Server noch erreichbar ist. Funktioniert zwar, hat aber zwei Haken: Stündliches Polling verbraucht KI-Tokens im Leerlauf, und im Ernstfall erfährt man bis zu eine Stunde zu spät vom Ausfall.

## Ein Dead Man's Switch statt Polling

Die saubere Lösung haben wir noch am selben Tag umgesetzt – ein klassischer Dead Man's Switch statt Polling:
Ein winziger Cronjob auf dem Homeserver schickt alle 5 Minuten einen simplen Ping an Healthchecks.io. Bleibt das Lebenszeichen aus (5 Minuten Intervall plus 5 Minuten Kulanz), schlägt der externe Dienst spätestens nach etwa 10 Minuten Alarm – per Webhook direkt an meinen IT-Bot (plus E-Mail). Der Bot prüft beim Aufwachen kurz selbst gegen und meldet mir sowohl den Ausfall als auch die Rückkehr.

## Das Ergebnis

Die stündliche Bot-Routine ist pausiert. Ergebnis: 0 KI-Tokens im Leerlauf, sechsmal schnellere Warnung und ein Alarm, der auch dann zuverlässig auslöst, wenn der Server komplett weg ist.
