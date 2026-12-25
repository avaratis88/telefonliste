# Stationstelefone

iPhone-Web-App, um Stationstelefone schnell zu finden.

- **Liste:** alle Stationen mit Bereich, Mobil- und Tresennummer, farbig nach Bereich.
- **Suche:** Suchfeld oben über der Liste, filtert beim Tippen nach Station, Fachbereich, Suchwort oder Nummer (mehrere Wörter möglich), inklusive ÄrztInnen vom Dienst, weitere Rufnummern und DECT-Liste (auch Personennamen und Funktionen); × löscht die Suche.
- **ÄrztInnen vom Dienst:** Arztbereitschaft je Klinik (Mo–Fr und Wochenende mit Uhrzeit) plus weitere Rufnummern, in der Liste unter den Stationen und in der Suche.
- **DECT-Liste Anästhesie:** Dienste, ÄrztInnen, OP-Säle, Ambulanz sowie IMC/Intensiv mit DECT- und weiteren Nummern, als eigener Abschnitt ganz unten; unsichere oder widersprüchliche Einträge sind mit ⚠ markiert.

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

**Empfohlen: Nummern als Text einfügen.**

1. Den kompletten Inhalt der Nummerndatei kopieren, z. B. aus der Nachricht des Eigentümers oder nach Öffnen der Datei in einem Texteditor.
2. Die App **vom Home-Bildschirm** öffnen und unten auf den blauen Button **Nummern als Text einfügen** tippen.
3. Den Text einfügen und **Übernehmen** tippen. Die Meldung „… Einträge gespeichert.“ bestätigt den Import.

**Alternative: Nummerndatei laden.** Die Nummerndatei (`.json`) in der Dateien-App speichern, in der App unten auf **Nummerndatei laden (.json)** tippen und die Datei auswählen (die Endung ist egal, auch `.txt` geht).

Die Nummern bleiben danach lokal auf dem iPhone gespeichert und funktionieren auch offline. Die App vom Home-Bildschirm und der Browser-Tab haben getrennten Speicher: Die Nummern deshalb in der App laden, die du tatsächlich benutzt. Für eine neue Version der Liste die neue Datei einfach erneut einfügen bzw. laden.

## ÄrztInnen vom Dienst

Die Gesamtdatei vom Eigentümer enthält Stationen und Arztbereitschaft zusammen und wird wie oben geladen. Eine reine Dienstdatei lässt sich ebenso laden; die bereits gespeicherten Stationen bleiben dabei erhalten (und umgekehrt bleibt der Dienst erhalten, wenn nur die alte Stationsdatei geladen wird). „RB“ heißt Rufbereitschaft.

Format (nur zur Info): ein Objekt mit `stationen` (bisherige Liste), `dienst` und `weitere`; jeder Dienst-Eintrag hat `k` (Klinik), `mf` (Mo–Fr) und optional `we` (Wochenende) als Paare aus Uhrzeit und Nummer. Fehlt `we`, gilt die Nummer rund um die Uhr. Die bisherige reine Stationsliste funktioniert weiter.

## DECT-Liste Anästhesie

Die Gesamtdatei kann zusätzlich die DECT-Liste enthalten und wird wie oben geladen. Eine Datei ohne DECT-Liste lässt die gespeicherte DECT-Liste unverändert. Der Abschnitt steht unter Stationen, ÄrztInnen vom Dienst und weiteren Rufnummern und ist über das Suchfeld nach Name, Vorname, Funktion, Gruppe oder Nummer durchsuchbar. Einträge mit **⚠** sind unsicher oder widersprüchlich (z. B. doppelt vergebene Nummer, fehlende DECT-Nummer) und sollten geprüft werden; der Hinweis steht direkt am Eintrag. Alle markierten Einträge (auch bei Stationen, ÄrztInnen vom Dienst und weiteren Rufnummern) stehen gesammelt unter dem gelben Button **⚠ … zu prüfen** unter dem Suchfeld; dort lassen sie sich bearbeiten oder mit **Geprüft** abhaken. Die Hinweistexte stammen aus der Nummerndatei (optionaler Schlüssel `hinweise`, Schlüssel → Text) und stehen nicht im Repository. Antippen öffnet den Eintrag zum Bearbeiten (Name, Funktion, Nummern je Zeile als Bezeichnung und Nummer, Hinweis) oder Ausblenden.

Format (nur zur Info): `dect` ist eine Liste von Gruppen `{g, e}`; jede Zeile in `e` hat fünf Texte: Name, Funktion, DECT, weitere Nummern (z. B. `Tel 5xxxx; Fax 5xxxx`, durch `;` getrennt) und Hinweis (leer = sicher).

## Eigene Nummern und Änderungen

Über den blauen **+**-Button unten rechts lassen sich eigene Einträge anlegen (Station/Name, Bereich, Mobil, Tresen, optional Farbe). Sie erscheinen in Liste und Suche mit dem Vermerk **eigen**; Antippen öffnet sie zum Bearbeiten oder Löschen.

Auch alle Einträge aus der Nummerndatei (Stationen, ÄrztInnen vom Dienst, Weitere Rufnummern, DECT-Liste) lassen sich durch **Antippen** bearbeiten: Name, Bereich, Nummern, Uhrzeiten, Hinweis und Farbe. Bei Diensten steht je Zeile die Uhrzeit, ein Leerzeichen und die Nummer (z. B. `08:00–16:30 -12345`); ohne Uhrzeit nur die Nummer. Geänderte Einträge tragen den Vermerk **geändert**, **Zurücksetzen auf Original** stellt den Stand aus der Datei wieder her. Nicht benötigte Einträge lassen sich **ausblenden**; unter der Liste erscheint dann **Ausgeblendete anzeigen**, um sie wieder einzublenden.

Eigene Einträge und Änderungen liegen getrennt von der Nummerndatei im Gerätespeicher (Änderungen nach Stationsname bzw. Klinik) und bleiben beim erneuten Laden der Datei erhalten. Eine Änderung hat dabei Vorrang vor einer neueren Nummer aus der Datei; im Zweifel den Eintrag zurücksetzen.

## Liste teilen und abgleichen

Ganz unten gibt **Meine Liste teilen** die aktuelle Liste mit allen eigenen Änderungen weiter, als Datei (`.txt`, über das Teilen-Menü) oder als kopierten Text. Eigene Einträge lassen sich dabei abwählen; Favoriten und Ausblendungen werden nicht übertragen. Die App selbst lädt nichts ins Netz.

Zum Einlesen den Text einfügen oder die Datei laden, genau wie die Nummerndatei. Sind schon Nummern gespeichert, öffnet sich der **Abgleich**:

- **Identisch:** bleibt unverändert.
- **Unterschiedlich** (gleicher Eintrag, andere Nummer): je Eintrag **Meine** oder **Geteilte** wählen, oder alle auf einmal. Weicht der Bereich bzw. die Funktion ab, geht auch **Beide behalten**.
- **Neu:** wird ergänzt, einzeln abwählbar. Steht die Nummer schon unter einem anderen Namen in der Liste, weist die App darauf hin.
- **Ändern** neben jeder Version öffnet die Nummern zum Anpassen, bevor sie übernommen werden. Angepasste Einträge aus der Nummerndatei gelten danach als **geändert**.
- Einträge, die nur in der eigenen Liste stehen, bleiben erhalten.

Vor **Übernehmen** wird nichts geändert. Eine normale Nummerndatei ersetzt die geladenen Daten weiterhin komplett.

**Per QR-Code:** Im Teilen-Fenster **Als QR-Code zeigen** wählen, auf dem anderen Handy ganz unten **Liste per QR-Code scannen**. Die Liste wird komprimiert auf mehrere Codes verteilt, die im Wechsel laufen; die Reihenfolge beim Scannen ist egal. Wahlweise die ganze Liste oder nur Eigenes und Geändertes. Danach folgt derselbe Abgleich. Das klappt auch ohne Netz, die Kamerabilder bleiben auf dem Gerät. Die QR-Bibliotheken liegen in `lib/` (Lizenzen in `lib/LIZENZEN.txt`).

Format (nur zur Info): wie die Gesamtdatei, zusätzlich `geteilt` (Zeitstempel) und `eigene` (eigene Einträge) und `teil` (nur Eigenes und Geändertes).

## Favoriten und Datenstand

Mit dem **☆** neben dem Namen (Stationen, ÄrztInnen vom Dienst, weitere Rufnummern, DECT-Liste, eigene Einträge) lässt sich ein Eintrag anpinnen. Favoriten erscheinen oben unter **★ Favoriten** in der Reihenfolge des Anpinnens, die Liste darunter bleibt unverändert. Erneutes Tippen auf den Stern löst den Favoriten. Beim Suchen ist der Favoritenbereich ausgeblendet. Favoriten liegen getrennt von Nummerndatei, eigenen Einträgen und Änderungen im Gerätespeicher und bleiben beim erneuten Laden der Datei erhalten.

Unten unter den Lade-Buttons steht **Daten geladen am …** mit Datum und Uhrzeit des letzten erfolgreichen Ladens der Nummerndatei. Bei Daten, die vor diesem Update geladen wurden, erscheint die Angabe erst nach dem nächsten Laden.

## Schutz vor Datenverlust

Die App fordert beim Start dauerhaften Speicher an (`navigator.storage.persist()`), damit der Browser die Daten nicht von sich aus aufräumt. Zusätzlich spiegelt sie alle App-Daten (Nummern, eigene Einträge, Änderungen, Favoriten, Prüfstatus) nach jeder Änderung in eine IndexedDB-Kopie. Fehlt beim Start etwas im normalen Speicher, wird es aus dieser Kopie wiederhergestellt. Löscht man im Browser ausdrücklich alle Website-Daten oder entfernt die App vom Home-Bildschirm, sind beide Kopien weg; dann die Nummerndatei neu laden.

## Updates

Beim Start und beim Zurückkehren in die App prüft sie, ob eine neue Version online ist. Wenn ja, lädt sie sich automatisch einmal neu; Nummern, eigene Einträge, Änderungen und Favoriten bleiben erhalten.

## Datenschutz

Die Telefonnummern stehen **nicht** in diesem Repository und nicht im Netz. Die Web-Seite enthält nur die leere App; die Nummerndatei wird separat vom Eigentümer weitergegeben. Bitte die Datei nicht öffentlich teilen.

## Schnellzugriff und Neuerungen

Unter dem Suchfeld liegt eine schmale Leiste mit Sprung-Knöpfen zu den vorhandenen Abschnitten (★ Favoriten, Stationen, ÄrztInnen, Weitere, DECT, Neu). Der kleine runde Pfeil über dem **+** springt ganz nach unten und, unten angekommen, wieder nach oben. Nach einem Update zeigt ein dezenter Hinweis unter dem Suchfeld die neueste Neuerung; Antippen öffnet das Update-Log, **×** blendet den Hinweis bis zum nächsten Update aus (gemerkt in `st-news`).
