# Stationstelefone

iPhone-Web-App, um Stationstelefone schnell zu finden.

- **Liste:** alle Stationen mit Bereich, Mobil- und Tresennummer, farbig nach Bereich.
- **Suche:** Suchfeld oben über der Liste, filtert beim Tippen nach Station, Fachbereich, Suchwort oder Nummer (mehrere Wörter möglich), inklusive Ärzte vom Dienst und weitere Rufnummern; × löscht die Suche.
- **Ärzte vom Dienst:** Arztbereitschaft je Klinik (Mo–Fr und Wochenende mit Uhrzeit) plus weitere Rufnummern, in der Liste unter den Stationen und in der Suche.

App: https://avaratis88.github.io/telefonliste/

## Anwendung zum Homebildschirm hinzufügen

### iPhone

1. Den Link oben im Browser öffnen.
2. Oben rechts auf das **Teilen-Symbol** tippen.
3. **Zum Home-Bildschirm** wählen und bestätigen.
4. Die App ab jetzt über das Symbol auf dem Home-Bildschirm öffnen.

### Android

1. Den Link oben im Browser öffnen.
2. Oben rechts auf das **Menü ⋮** tippen.
3. **Zum Startbildschirm hinzufügen** (oder **App installieren**) wählen und bestätigen.
4. Die App ab jetzt über das Symbol auf dem Startbildschirm öffnen.

## Nummern laden (einmalig)

1. Die Nummerndatei (`.json`) vom Eigentümer der App besorgen und in der Dateien-App speichern.
2. Die App **vom Home-Bildschirm** öffnen und unten auf **Nummerndatei laden** tippen.
3. Die Datei auswählen (die Endung ist egal, auch `.txt` geht). Die Meldung „… Einträge gespeichert.“ bestätigt den Import.

**Alternative: Nummern als Text einfügen.** Den kompletten Inhalt der Nummerndatei kopieren, in der App unter **Nummern als Text einfügen** einfügen und **Übernehmen** tippen. Das hilft vor allem auf Android, wenn WhatsApp die Datei nur öffnen statt speichern will: Datei mit einem Texteditor öffnen oder den Inhalt als Nachricht schicken lassen, dann alles kopieren.

Die Nummern bleiben danach lokal auf dem iPhone gespeichert und funktionieren auch offline. Die App vom Home-Bildschirm und der Browser-Tab haben getrennten Speicher: Die Datei deshalb in der App laden, die du tatsächlich benutzt. Für eine neue Version der Liste die neue Datei einfach erneut laden.

## Ärzte vom Dienst

Die Gesamtdatei vom Eigentümer enthält Stationen und Arztbereitschaft zusammen und wird wie oben geladen. Eine reine Dienstdatei lässt sich ebenso laden; die bereits gespeicherten Stationen bleiben dabei erhalten (und umgekehrt bleibt der Dienst erhalten, wenn nur die alte Stationsdatei geladen wird). „RB“ heißt Rufbereitschaft.

Format (nur zur Info): ein Objekt mit `stationen` (bisherige Liste), `dienst` und `weitere`; jeder Dienst-Eintrag hat `k` (Klinik), `mf` (Mo–Fr) und optional `we` (Wochenende) als Paare aus Uhrzeit und Nummer. Fehlt `we`, gilt die Nummer rund um die Uhr. Die bisherige reine Stationsliste funktioniert weiter.

## Eigene Nummern und Änderungen

Über den blauen **+**-Button unten rechts lassen sich eigene Einträge anlegen (Station/Name, Bereich, Mobil, Tresen, optional Farbe). Sie erscheinen in Liste und Suche mit dem Vermerk **eigen**; Antippen öffnet sie zum Bearbeiten oder Löschen.

Auch alle Einträge aus der Nummerndatei (Stationen, Ärzte vom Dienst, Weitere Rufnummern) lassen sich durch **Antippen** bearbeiten: Name, Bereich, Nummern, Uhrzeiten, Hinweis und Farbe. Bei Diensten steht je Zeile die Uhrzeit, ein Leerzeichen und die Nummer (z. B. `08:00–16:30 -12345`); ohne Uhrzeit nur die Nummer. Geänderte Einträge tragen den Vermerk **geändert**, **Zurücksetzen auf Original** stellt den Stand aus der Datei wieder her. Nicht benötigte Einträge lassen sich **ausblenden**; unter der Liste erscheint dann **Ausgeblendete anzeigen**, um sie wieder einzublenden.

Eigene Einträge und Änderungen liegen getrennt von der Nummerndatei im Gerätespeicher (Änderungen nach Stationsname bzw. Klinik) und bleiben beim erneuten Laden der Datei erhalten. Eine Änderung hat dabei Vorrang vor einer neueren Nummer aus der Datei; im Zweifel den Eintrag zurücksetzen.

## Datenschutz

Die Telefonnummern stehen **nicht** in diesem Repository und nicht im Netz. Die Web-Seite enthält nur die leere App; die Nummerndatei wird separat vom Eigentümer weitergegeben. Bitte die Datei nicht öffentlich teilen.
