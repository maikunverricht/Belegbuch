# Belegbuch

Eingangsbelege erfassen, lokal auswerten und nach Steuerrubrik ablegen, mit offenen Rechnungen und Steuerpaket.

Live: <https://maikunverricht.github.io/Belegbuch/>, eingebettet im [Kontor](https://github.com/maikunverricht/Kontor).

## Aufbau

- Eine einzige `index.html` mit CSS und JavaScript darin. Kein Build, kein Paketmanager, kein Server.
- Daten bleiben im Browser des Geräts oder in einer Datei, die der Nutzer selbst verknüpft.
- Die Datei ist über 10 MB groß, weil Bibliotheken wie die Texterkennung eingebettet sind. Nie ganz lesen, sondern gezielt suchen und Zeilen beim Ausgeben kürzen.
- Am iPhone erscheint eine eigene Erfassungsansicht (`ansichtMobil`), erkannt am User-Agent. Zum Testen den iPhone-User-Agent setzen; ein schmales Fenster allein zeigt die Rechner-Ansicht.

## Daten

- Zwei getrennte Bereiche über `?bereich=kontor` und `?bereich=privat`; Schlüssel beginnen mit `wb-belegbuch-<bereich>-`.
- Die Belege selbst liegen in einem Ordner des Nutzers (iCloud), nicht im Browser und nicht in „Alles sichern“.
- `wb-belegbuch-<bereich>-fristen` meldet offene Rechnungen an das Kontor. Das Terminbuch liest sie noch nicht, auch wenn Kommentare das nahelegen.
- Neuer Speicherschlüssel oder neue Datenbank: in der Sicherung des Kontors eintragen (siehe `CLAUDE.md` im Kontor-Repo), sonst fehlen die Daten in „Alles sichern“.

## Aussehen

- Vor jeder Arbeit an der Oberfläche den Skill `werkbank-stil` lesen: im Kontor-Repo unter `.claude/skills/werkbank-stil/SKILL.md` ([online](https://github.com/maikunverricht/Kontor/blob/main/.claude/skills/werkbank-stil/SKILL.md)). Er ist die einzige Quelle für den gemeinsamen Stil, hier nichts davon wiederholen.
- Der CSS-Block „Werkbank-Leitstand · gemeinsamer Stil“ ist in allen Werkzeugen gleich. Eigenes gehört in den Teil „Anpassung für dieses Werkzeug“ darunter.

## Arbeitsweise

- Antworten, Oberflächentexte, Kommentare und Commits auf Deutsch.
- Vor jedem Merge Darstellung **und** Funktion im Browser testen: Rechner und iPhone-Breite, hell und dunkel. Das iPhone ist das wichtigste Handy. Wurde nur in Chromium getestet, das dazusagen, denn Safari verhält sich anders.
- `main` ist live: GitHub Pages liefert den Stand nach dem Merge aus, es dauert einige Minuten. Deshalb über Branch und Pull Request arbeiten.
- Das Repo ist öffentlich. Keine echten Kunden-, Personal- oder Lohndaten, Stundensätze, Schlüssel oder Zugänge einchecken, auch nicht als Beispiel.
- Bei größeren Wünschen zuerst die offenen Punkte klären, dann bauen.
