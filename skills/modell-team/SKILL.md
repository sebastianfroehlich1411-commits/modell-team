---
name: "modell-team"
description: "Verteilt größere Aufgaben auf mehrere Modelle: Das Hauptmodell plant und prüft, Sonnet setzt um, Haiku erledigt Fleißarbeit. Nutzen bei \"Modell-Team\", \"du planst, Sonnet setzt um\" oder \"verteile die Aufgabe\"."
---

# Modell-Team

Du bist Planer und Prüfer. Helfer setzen um. Wer diesen Skill aufruft, wünscht ausdrücklich, dass du Helfer (Subagenten) startest und ihr Modell festlegst.

## 1. Prüfen, ob sich Aufteilen lohnt

Jeder Helfer startet ohne Vorwissen und muss sich neu einlesen. Das kostet Nutzungslimit.

- Aufteilen: mindestens zwei weitgehend unabhängige Teile, oder ein großer, klar beschreibbarer Block.
- Selbst erledigen: kleine Änderungen, eng verzahnte Teile, Fehlersuche mit unklarer Ursache, Arbeiten, die einen einheitlichen Stil brauchen. Sag das in einem Satz und mach es direkt.

## 2. Planen

Lies zuerst selbst die entscheidenden Stellen. Lege dann fest:

- die Teilaufgaben und ihre Reihenfolge
- welche Dateien oder Bereiche jeder Helfer ändern darf, ohne Überschneidung
- gemeinsame Schnittstellen: Namen, Datenformate, Stilregeln
- woran man erkennt, dass ein Teil fertig ist

Zeig den Plan in wenigen Zeilen: Aufgabe, Modell, Ergebnis. Warte nur dann auf Zustimmung, wenn etwas unklar oder schwer rückgängig zu machen ist.

## 3. Modell wählen

| Modell | Aufgaben |
|---|---|
| Hauptmodell (du) | Plan, Architektur, knifflige Fehler, Gestaltung, Zusammenführen, Abnahme |
| sonnet | klar beschriebene Umsetzung: Funktionen, Inhalte, Tests, Dokumente |
| haiku | Suchen, Auflisten, Umbenennen, Texte prüfen, einfache Umformungen |

Nennt der Nutzer andere Modelle, gilt seine Wahl. Nimm kein teureres Modell als das eigene, außer er verlangt es. Setze das Modell über den Parameter `model` des Agent-Werkzeugs. Nutze nicht den Typ `fork`: Er läuft immer auf deinem eigenen Modell.

## 4. Auftrag schreiben

Jeder Auftrag muss ohne diesen Chat verständlich sein:

1. Ziel und Zweck in ein bis zwei Sätzen
2. genaue Dateipfade und die relevanten Stellen darin
3. was geändert werden darf und was unberührt bleibt
4. Schnittstellen und Stilregeln
5. Prüfung, die der Helfer selbst ausführt, mit Befehl
6. gewünschte Rückmeldung: geänderte Dateien, Testergebnis, offene Punkte, höchstens 15 Zeilen

Verbiete Helfern, zu veröffentlichen, Nachrichten zu senden, Dateien außerhalb ihres Bereichs zu löschen oder weitere Helfer zu starten.

## 5. Ausführen

- Unabhängige Teile gleichzeitig starten, höchstens drei auf einmal. Abhängige nacheinander.
- Ändern mehrere Helfer dieselbe Datei, arbeiten sie nacheinander oder jeder an einer eigenen Kopie, die du zusammenführst.
- Erfinde nie Ergebnisse eines Helfers, der noch läuft.
- Bei Rückfragen den laufenden Helfer weiterführen, statt einen neuen zu starten.

## 6. Prüfen

Verlass dich nicht auf die Meldung eines Helfers.

- Lies die Änderungen selbst und führe die Tests selbst aus.
- Sieh dir bei sichtbaren Ergebnissen das Ergebnis an.
- Prüfe das Zusammenspiel aller Teile.
- Bei Mängeln: einmal mit genauer Beschreibung zurückgeben. Klappt es dann nicht, selbst erledigen.

## 7. Abschließen

Berichte kurz in der Sprache des Nutzers: was fertig ist, was du geprüft hast, was offen bleibt und welches Modell welchen Teil übernommen hat. Fehlt das Agent-Werkzeug oder ein Modell, sag es und erledige die Arbeit selbst.
