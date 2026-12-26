# Modell-Team

Ein Skill für Claude, der größere Aufgaben auf mehrere Modelle verteilt. Das Hauptmodell plant und prüft, die anderen setzen um.

| Modell | Aufgaben |
|---|---|
| **Hauptmodell** (das du gerade nutzt) | Plan, Gestaltung, knifflige Fehler, Zusammenführen, Abnahme |
| **Sonnet** | klar beschriebene Umsetzung: Funktionen, Inhalte, Tests, Dokumente |
| **Haiku** | Suchen, Auflisten, Umbenennen, einfache Umformungen |

## Installieren

**Claude Code**

```
/plugin marketplace add sebastianfroehlich1411-commits/modell-team
/plugin install modell-team@modell-team
```

**Claude-App:** Den Ordner `skills/modell-team` als ZIP packen und in den Einstellungen bei den Skills hochladen.

## Benutzen

Den Skill aufrufen und die Aufgabe dazuschreiben. In Claude Code:

```
/modell-team:modell-team Baue eine Bestenliste und ein neues Menü in mein Spiel ein
```

In der Claude-App heißt er `/modell-team`. Es reicht auch ein Satz wie „Verteile die Aufgabe“ oder „Du planst, Sonnet setzt um“.

## So läuft es ab

1. **Lohnt es sich?** Kleine oder eng verzahnte Aufgaben erledigt das Hauptmodell selbst.
2. **Plan:** Es liest die wichtigen Stellen und legt fest, wer welche Dateien ändern darf.
3. **Aufträge:** Jeder Helfer bekommt einen Auftrag, der ohne den Chat verständlich ist, samt eigener Prüfung.
4. **Ausführen:** Höchstens drei Helfer arbeiten gleichzeitig, jeder in seinem eigenen Bereich.
5. **Prüfen:** Das Hauptmodell liest die Änderungen selbst, führt die Tests aus und führt alles zusammen.
6. **Bericht:** Du erfährst, was fertig ist, was offen bleibt und welches Modell was gemacht hat.

## Gut zu wissen

- Jeder Helfer muss sich neu einlesen und verbraucht dabei Nutzungslimit. Es lohnt sich bei großen Aufgaben, nicht bei kleinen.
- Der Skill braucht eine Umgebung, in der Claude Helfer (Subagenten) starten kann. Fehlt das, erledigt Claude die Arbeit allein und sagt es.
- Helfer dürfen nichts veröffentlichen, keine Nachrichten senden und keine weiteren Helfer starten.

## Aufbau

```
.claude-plugin/plugin.json        Angaben zum Plugin
.claude-plugin/marketplace.json   macht das Repository direkt installierbar
skills/modell-team/SKILL.md       der Skill selbst
```

## In English

A German-language skill for Claude that splits larger tasks across models: your main model plans and reviews, Sonnet implements, Haiku does the legwork. Install it in Claude Code with the two commands above.
