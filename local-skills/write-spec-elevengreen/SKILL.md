---
name: write-spec-elevengreen
description: Spec für die elevengreen app (Test-Repo helloElevengreen/elevengreen-testumgebung-claude, IDs FEAT-X/BUG-X/TASK-X) im Interview schreiben, Abhängigkeiten zu unfertigen Features selbst ermitteln und nach main pushen. Funktioniert aus jedem Sitzungsordner, auf Windows und Mac. Danach /to-factory-elevengreen.
argument-hint: "FEAT-X oder Feature-Name"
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
Laut `AGENTS.md` dürfen Specs direkt nach `main`: nur `features/` committen, nach Freigabe durch den Nutzer pushen (`git -C "$REPO" pull --rebase` vorher). Dann `/to-factory-elevengreen <ID>` vorschlagen. Weitere Specs können sofort folgen: Die Factory arbeitet sie nacheinander ab und wartet bei Abhängigkeiten von selbst.
