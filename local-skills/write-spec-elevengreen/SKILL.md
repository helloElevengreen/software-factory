---
name: write-spec-elevengreen
description: Spec für die elevengreen app (Test-Repo helloElevengreen/elevengreen-testumgebung-claude, IDs FEAT-X/BUG-X/TASK-X) im Interview schreiben, Abhängigkeiten zu unfertigen Features selbst ermitteln und nach main pushen. Ohne Argument schlägt der Befehl vor, was als Nächstes spezifiziert wird, zuerst aus features/INDEX.md, dann aus dem Teamboard (Bereich Entwicklung). Funktioniert aus jedem Sitzungsordner, auf Windows und Mac. Danach /to-factory-elevengreen.
argument-hint: "FEAT-X, Feature-Name, Board-Karte oder leer für einen Vorschlag"
user-invocable: true
---

# Spec schreiben: elevengreen

Fest eingestellt, unabhängig vom Ordner dieser Sitzung (`~` = Benutzerordner, auf Windows `C:\Users\<Name>`):

| | |
|---|---|
| Repo-Ordner | `~/Claude/elevengreen-testumgebung-claude` |
| Factory-Ordner (Quelle dieses Befehls) | `~/Claude/elevengreen-software-factory` |
| GitHub-Repo | `helloElevengreen/elevengreen-testumgebung-claude` (nie `elevengreen-hub`, das ist Live) |
| IDs | `FEAT-<Nr>`, `BUG-<Nr>`, `TASK-<Nr>`, nächste freie Nummern stehen in `features/INDEX.md` |
| Factory | elevengreen (netcup), `/to-factory-elevengreen` |

Im Folgenden `REPO="$HOME/Claude/elevengreen-testumgebung-claude"`, `GH=helloElevengreen/elevengreen-testumgebung-claude`.

## 0. Befehl aktuell halten
`git -C "$HOME/Claude/elevengreen-software-factory" pull --ff-only -q`. Ändert sich dabei `local-skills/write-spec-elevengreen/SKILL.md`, diese Datei neu lesen und ab hier der neuen Fassung folgen. Scheitert der Pull (anderer Branch, lokale Änderungen), kurz melden und mit der vorhandenen Fassung weitermachen.

## 1. Vorbereitung
1. Prüfen: `git -C "$REPO" remote get-url origin` muss auf `helloElevengreen/elevengreen-testumgebung-claude` zeigen. Sonst abbrechen und sagen, was nicht stimmt.
2. Aktualisieren: `git -C "$REPO" switch main` (nur wenn kein uncommitteter Stand im Weg ist, sonst nachfragen) und `git -C "$REPO" pull --rebase --autostash`. Lokale Änderungen an generierten Dateien (z. B. `src/routeTree.gen.ts`) nie committen.
3. Kontext lesen: `AGENTS.md`, `CLAUDE.md`, `features/INDEX.md` im Repo-Ordner. Bei Fragen zur App den Code dort lesen.

## 1a. Was spezifizieren? (nur ohne Argument)
Ist ein Feature, eine ID oder eine Board-Karte genannt, diesen Schritt überspringen. Sonst einen Vorschlag machen:

1. **Index zuerst.** In `features/INDEX.md` nach Zeilen suchen, die noch eine Spec brauchen: Status „Roadmap“, Spec-Entwürfe, die noch nicht freigegeben sind, und Punkte unter „Später, noch ohne Nummer“. Gibt es solche, sie als Vorschlag zeigen (höchstens fünf, mit einem Satz, warum jetzt).
2. **Sonst das Teamboard.** Das Teamboard (Bereich Entwicklung) ist das Auffangbecken für alle Ideen, Tasks und Bugs.
   - Klon finden: `$HOME/Claude/elevengreen-teamboard`, `$HOME/Documents/GitHub/elevengreen-teamboard` oder `$HOME/mnt/elevengreen-teamboard`. Es muss eine `.env` darin liegen. Den Inhalt der `.env` nie anzeigen. Fehlt beides, sagen, was fehlt, und nach der gewünschten Karte fragen.
   - `git -C "$TB" pull -q`. Dann `python3 "$TB/supabase/dev_cli.py" naechste 30 --json` und `python3 "$TB/supabase/dev_cli.py" inbox --json` (auf Windows `python -X utf8`). Offene Stopps: `dev_cli.py stopps`.
   - Aussortieren: Karten mit Status „Fertig“, Karten, die schon eine ID aus dem Index im Titel oder in der Notiz tragen, und Karten, die nur eine Entscheidung, ein Termin oder ein Inhaltsdokument sind (alte Typen `entscheidung` oder `planung`).
   - **Typ der Karte bestimmt die ID:** `feature` = FEAT, `bug` = BUG, `technik` = TASK (gleiche Nomenklatur wie im Index).
   - **Vorauswahl** von drei bis fünf Karten (Features, Tasks oder Bugs) mit je einem Satz Begründung. Kriterien: Rang im Board, schwere Bugs vor Komfort, Nähe zu dem, was gerade in der Factory läuft (gleiche Masken und Tabellen bündeln), Termine aus den Karten (Einreichungen, Ligastarts, Vorführungen). Karten nennen mit Titel, die Board-ID nur in Klammern.
3. **Unklar, was als Nächstes kommt?** Dann das offen sagen statt zu raten und höchstens drei Fragen zum Fokus stellen, z. B.: Welche Liga oder welcher Termin steht in den nächsten Wochen an? Geht es eher um Vertrieb (Vorführung, Testzugang) oder um Bestandskunden (Einreichung, Bilanz)? Was soll bis Ende des Quartals in der App stehen? Danach die Vorauswahl machen.
4. Andreas oder Maël wählen. Erst danach weiter mit Schritt 2.
5. **Board-Karte verknüpfen,** sobald die Spec nach `main` gepusht ist: eine Änderungsdatei `$TB/updates/JJJJ-MM-TT-spec-<ID>.json` mit `[{"op":"progress","collection":"dev","id":"<karten-id>","data":{"status":"in_arbeit","bauauftrag":"Spec <ID>: features/<ordner>/spec.md (JJJJ-MM-TT). Übergabe an die Factory mit /to-factory-elevengreen <ID>."}}]`, anwenden mit `apply_changes.py`, danach nach den Regeln in `$TB/CLAUDE.md` committen und pushen. Ohne Board-Klon dem Nutzer sagen, welche Karte die ID bekommen soll. „Fertig“ setzt im Board nur ein Mensch.

## 2. Interview und Spec
Folge der Anleitung in `~/Claude/elevengreen-software-factory/local-skills/write-spec/SKILL.md` vollständig (Grill-Me-Prinzip, Vorlage `template.md` im selben Ordner), mit diesen Abweichungen:
- Alle Pfade gelten relativ zum Repo-Ordner, nie zum Sitzungsordner.
- IDs heißen `FEAT-<Nr>`, `BUG-<Nr>` oder `TASK-<Nr>` statt `PROJ-X`, wie in `features/INDEX.md` geführt. Die Zeile „Nächste freie ID“ behält ihr Format (`FEAT-n · BUG-n · TASK-n`), nie `PROJ-` schreiben.
- Nur TEST-Vereine und „AK Handball Beispiel 1“ als Beispiele, keine echten Vereine verändern.
- Den Abschnitt „Abhängigkeiten“ füllst du nicht per Frage, sondern nach Schritt 3.

## 3. Abhängigkeiten selbst ermitteln (Pflicht, vor dem Entwurf an den Nutzer)
Der Nutzer soll nicht selbst im Blick haben müssen, worauf ein Feature aufbaut. Das erledigst du.

1. **Kandidaten sammeln:** alles, was noch nicht fertig auf `main` liegt.
   - `features/INDEX.md`: Zeilen mit Status ungleich „Fertig“.
   - Offene Issues: `gh issue list -R $GH --state open --limit 100 --json number,title,labels,body`
   - Offene PRs: `gh pr list -R $GH --json number,title,headRefName,files`
2. **Jeden Kandidaten lesen** (Spec unter `features/…/spec.md`, sonst Issue-Text, bei PRs die geänderten Dateien).
3. **Entscheiden.** Abhängig ist die neue Spec von einem Kandidaten, wenn sie etwas nutzt, ändert oder voraussetzt, das erst der Kandidat anlegt: Tabelle oder Spalte, Seite, Funktion, Datenfluss, Regel. Ebenfalls eintragen: Beide ändern dieselbe Tabelle oder denselben Bildschirm grundlegend (sonst kollidieren Migrationen oder Code). Bloße Themennähe ist keine Abhängigkeit. Fertige Features auf `main` sind keine Abhängigkeit.
4. **Eintragen** im Abschnitt „Abhängigkeiten“, je Zeile `- FEAT-3 (#32): <ein Satz, was genau gebraucht wird>`. Hat der Kandidat noch kein Issue: `- FEAT-7 (noch kein Issue): …`. Sonst `- Keine`.
5. **Dem Nutzer in einer Zeile zeigen**, mit deiner Empfehlung, z. B. „Hängt ab von FEAT-3 (#32), weil die Löschsperre die Übernahme-Tabelle aus FEAT-3 braucht. Passt so?“ Er bestätigt oder korrigiert.

## 4. Abschluss
Laut `AGENTS.md` dürfen Specs direkt nach `main`: nur `features/` committen, nach Freigabe durch den Nutzer pushen (`git -C "$REPO" pull --rebase` vorher). Kam der Auftrag aus dem Board, die Karte wie in Schritt 1a.5 verknüpfen. Dann `/to-factory-elevengreen <ID>` vorschlagen. Weitere Specs können sofort folgen: Die Factory arbeitet sie nacheinander ab und wartet bei Abhängigkeiten von selbst.
