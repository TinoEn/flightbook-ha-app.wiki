# Flightbook für Home Assistant

Mit Flightbook führst du ein Motorflugbuch, wertest Blockzeiten und Landungen aus und rechnest Charterkosten ab. Die Daten liegen in deiner Home-Assistant-Installation. Diese Anleitung gilt für **Version 0.5.0**.

[Installation](#installation) · [Erster Flug](#erster-flug) · [Flugimport](#flugimport) · [Charterkosten](#charterkosten) · [MQTT](#mqtt) · [Datensicherung](#datensicherung)

## Installation

Du brauchst **Home Assistant OS** auf einem System mit **aarch64** oder **amd64**, ein Administratorkonto und Internetzugang für die Installation. Die App bringt Python, die benötigten Bibliotheken und SQLite mit. Flugbuch, Auswertungen und Charterkosten funktionieren ohne MQTT. Nur für Sensoren im Home-Assistant-Dashboard brauchst du den [MQTT-Dienst](#mqtt).

1. Melde dich als Administrator an und öffne **Einstellungen → Apps → App installieren**.
2. Öffne oben rechts **⋮ → Repositories**. Füge diese Adresse hinzu und schließe den Dialog.

   `https://github.com/TinoEn/flightbook-ha-app`

3. Suche **Flightbook** und wähle **Installieren**. Der erste Build kann einige Minuten dauern.
4. Wähle **Starten** und aktiviere **In der Seitenleiste anzeigen**.
5. Öffne **Flightbook** in der Seitenleiste. Wenn du **Auswertung**, **Flugbuch** und **Charterkosten** siehst, ist die App bereit. Der Zugriff läuft über Home Assistant (Ingress). Du musst keinen Port freigeben.

**Flightbook fehlt?** Prüfe die Repository-Adresse und lade die App-Liste neu. Fehlt nur der Seitenleisteneintrag, prüfe das Administratorkonto und die Anzeigeoption. Startet die App nicht, öffne das Protokoll auf der App-Seite.

## Erster Flug

1. Wähle **＋ Neuer Flug**. Auch bei geöffneter Importhilfe kannst du direkt einen Flug erfassen.
2. Gib Flugdatum, Kennzeichen und Flugzeugtyp ein. Verwende für Abflug und Ziel je vier ICAO-Buchstaben, zum Beispiel EDLE und EDLN.
3. Trage **Block Off** und **Block On** in derselben Zeitbasis ein. Aus 10:15 und 11:35 berechnet Flightbook **1 h 20 min**. Liegt Block On vor Block Off, zählt die Ankunft zum Folgetag.
4. Gib die Anzahl der Landungen ein. Aktiviere **Als PIC geflogen**, wenn du verantwortlicher Pilot warst. Die Angabe gilt für den gesamten Flug.
5. Wähle **Speichern**. Prüfe den Eintrag im **Flugbuch** oder öffne über **Kosten ergänzen** den zugehörigen Kostenentwurf.

### Suchen, korrigieren und auswerten

Suche im **Flugbuch** beispielsweise nach dem Kennzeichen. Tippe auf die Flugzeile, ändere die Angaben und speichere erneut. **Flug löschen → Endgültig löschen** entfernt den Flug auch aus den Auswertungen. Das Löschen lässt sich in der App nicht rückgängig machen.

Die **Auswertung** zeigt Flüge, Blockzeit und Landungen für 90 Tage, 365 Tage und den gesamten Bestand. PIC-Zeit und PIC-Landungen stehen separat darunter. Die Zeitfenster schließen heute und die vorherigen 89 bzw. 364 Kalendertage ein. Das Diagramm zeigt nur Monate oder Jahre mit Flügen.

## Flugimport

1. Öffne **Flugbuch → Flüge importieren**. Bei einem leeren Flugbuch erscheint die Hilfe automatisch.
2. Lade die CSV- oder Excel-Vorlage herunter oder verwende eine eigene Datei mit Kopfzeile. Exportiere Numbers-Dateien als CSV oder XLSX. Bei XLSX liest Flightbook das erste Tabellenblatt.
3. Verwende eine Zeile je Flug. Hier ist ein fiktives CSV-Beispiel.

   ```csv
   Datum;Kennzeichen;Flugzeugtyp;Abflugplatz;Zielflugplatz;Block Off;Block On;Landungen;PIC
   2025-06-14;D-EXYZ;C172;EDLE;EDLN;10:15;11:35;1;Ja
   ```

4. Wähle die Datei. Prüfe die automatische Spaltenzuordnung. Bei mehrdeutigen Datumswerten wie 03/04/2025 wähle die Reihenfolge von Tag und Monat und klicke auf **Datei prüfen**. Zulässig sind 0 bis 999 Landungen und Ja/Nein oder 1/0 für PIC.
5. Vergleiche die ersten zehn neuen Flüge und die Summen aller neuen Flüge mit deiner Datei. Erst **Flüge importieren** speichert die neuen Einträge. Flightbook berechnet die Blockzeiten selbst.

**Doppelte Flüge und Konflikte** — Identische Zeilen werden übersprungen. Stimmen Datum, Kennzeichen und Block Off überein, weichen aber andere Angaben ab, prüfe den vorhandenen Flug. Korrigiere oder entferne die Konfliktzeile in der Datei und wähle sie erneut aus. Der Import überschreibt keine Flüge.

**Dateigrenzen** — Maximal 4 MB, 20.000 Datenzeilen, 100 Spalten und 500.000 Zellen pro Datei. Teile größere Dateien auf und wiederhole die Kopfzeile in jedem Teil. CSV unterstützt UTF-8 und Windows-1252 sowie Semikolon, Komma, Tabulator und das Zeichen `|`.

## Charterkosten

Für jeden neu erfassten oder importierten Flug erscheint unter **Charterkosten → Zu ergänzen** ein Entwurf. Ältere Flüge erhalten beim Update keine rückwirkenden Entwürfe.

1. Öffne den Entwurf und prüfe Datum und Kennung. Übernimm die tatsächlichen Anfangs- und Endstände des Hobbs-Zählers. Die Blockzeit aus dem Flugbuch dient nur zur Orientierung.
2. Prüfe den Stundenpreis, trage Treibstoffmenge und Literpreis ein und ergänze die Landekosten separat. Falls der Beleg abweicht, gib den Treibstoffbetrag zuletzt ein.
3. Speichere die Position als **offen**. Erst gespeicherte Positionen zählen in Summen und Exporten.

**Rechenbeispiel** — Bei 1,2 Hobbs-Stunden zu 100 € und 20 Litern zu 3 € ergeben sich 120 € Flugzeugkosten und 60 € Treibstoffkosten. Die Charterkosten betragen **180 €**. Eine Landegebühr von 12 € steht separat.

Solange eine Position Entwurf ist, folgt sie Änderungen und Löschungen des Flugs. Nach dem Speichern bleibt sie unabhängig bestehen. Einen überflüssigen Entwurf kannst du löschen, ohne den Flug zu verlieren.

### Bestand übernehmen und abrechnen

- **Import** — Wähle **Bestandsdaten importieren** und verwende CSV oder XLSX mit den 14 Spalten der Chartervorlage. Prüfe Anzahl und Summe und wähle **Geprüfte Einträge übernehmen**. Gleiche Kombinationen aus Datum, Kennung und beiden Hobbs-Ständen werden übersprungen. Separat importierte Kosten ersetzen keine Flugentwürfe. Prüfe daher vor dem Ergänzen, ob die Position bereits vorhanden ist.
- **Abrechnung** — Filtere nach Jahr und Kennung, wähle den Status **offen** und dann **Offene Posten als CSV**. Der Export lässt den Status unverändert. Öffne nach der Abrechnung jede betroffene Position und speichere sie als **abgerechnet**.

## MQTT

Für das Dashboard kann Flightbook zwölf Sensoren automatisch über MQTT Discovery anmelden. Flightbook fragt den MQTT-Dienst beim Home-Assistant-Supervisor ab.

1. Wenn noch kein MQTT-Dienst verfügbar ist, installiere unter **Einstellungen → Apps → App installieren** die App **Mosquitto broker** und starte sie.
2. Öffne **Einstellungen → Geräte & Dienste** und richte die erkannte **MQTT**-Integration ein. Prüfe, dass MQTT Discovery aktiviert ist.
3. Starte Flightbook neu und suche unter **Geräte & Dienste → Entitäten** nach Flightbook. Wähle die gewünschten Sensoren für eine Entitäten-Karte in deinem Dashboard.

Die Standard-IDs beginnen mit `sensor.flightbook_`. Zum Beispiel zeigt `sensor.flightbook_flugstunden_90_tage` die Blockstunden der letzten 90 Tage.

| Endung | Bedeutung |
| --- | --- |
| `flugstunden_90_tage` | Blockstunden der letzten 90 Tage |
| `flugstunden_365_tage` | Blockstunden der letzten 365 Tage |
| `flugstunden_gesamt` | Gesamte Blockzeit in Stunden |
| `flugstunden_monat` | Laufender Monat mit Monatswerten seit Jahresbeginn als Attribute |
| `landungen_90_tage` | Landungen aller Typen in 90 Tagen |
| `landungen_gesamt` | Alle Landungen |
| `letzter_flug` | Datum des letzten Flugs |
| `tage_seit_letztem_flug` | Kalendertage seit diesem Flug |
| `letztes_flugzeug` | Kennzeichen und Typ |
| `letzte_flugstrecke` | Abflugplatz und Ziel |
| `charterkosten_jahr` | Offene und abgerechnete Charterkosten seit Jahresbeginn in Euro, ohne Entwürfe und Landekosten |
| `landungsampel_90_tage` | Landungen in 90 Tagen mit exakt derselben Typbezeichnung wie beim letzten Flug |

Die Sensoren ignorieren zukünftige Daten. Ohne bisherigen Flug bleiben Angaben zum letzten Flug und die Ampel unbekannt. Fehlen alle Sensoren, prüfe Broker, MQTT-Integration und die Verfügbarkeit des MQTT-Dienstes für den Supervisor.

**Die Landungsampel ist keine Freigabe zur Passagiermitnahme.** Rot entspricht null Landungen, Gelb einer oder zwei und Grün mindestens drei. Die Ampel zählt alle erfassten Landungen des Typs unabhängig von der Pilotenrolle.

**Datenschutz** — MQTT-Clients mit Leserecht für `flightbook/state` können auch Kennzeichen, Strecke und Jahreskosten lesen. Prüfe die Zugriffsrechte, selbst wenn du diese Werte auf keinem Dashboard anzeigst.

## Datensicherung

Erstelle vor Updates und vor der Deinstallation ein Home-Assistant-Backup mit den Flightbook-App-Daten. Die Datenbank liegt innerhalb der App unter `/data/flightbook.sqlite`.

- Sichere die Flüge über **Flugbuch → CSV exportieren**.
- Stelle bei **Charterkosten** alle Filter auf **Alle** und wähle **Auswahl als CSV**. Entwürfe sind im Export nicht enthalten.
- Bewahre beide Dateien außerhalb des Geräts auf. Veröffentliche keine persönlichen Flugdaten auf GitHub.

Vor einem Import in ein gefülltes Flugbuch sichert Flightbook den bisherigen Flugbestand automatisch. **Flugbuch → Letzte Importsicherung** lädt diese CSV herunter. Der nächste erfolgreiche Import in ein gefülltes Flugbuch ersetzt die Sicherung. Ein erneuter CSV-Import ergänzt fehlende Flüge und lässt spätere Einträge bestehen. Für die vollständige Wiederherstellung benötigst du das Home-Assistant-Backup.
