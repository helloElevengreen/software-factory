---
name: to-factory-elevengreen
description: Fertige Spec an die elevengreen-Factory übergeben (GitHub-Issue mit Label factory in helloElevengreen/elevengreen-testumgebung-claude), Abhängigkeiten als „blocked by“ verknüpfen, damit die Factory von selbst wartet. Funktioniert aus jedem Sitzungsordner, auf Windows und Mac. Nach /write-spec-elevengreen.
argument-hint: "FEAT-X"
user-invocable: true
disable-model-invocation: true
---

# An die elevengreen-Factory übergeben

Fest eingestellt: `REPO="$HOME/Claude/elevengreen-testumgebung-claude"`, `GH=helloElevengreen/elevengreen-testumgebung-claude` (nie `elevengreen-hub`).

## 0. Befehl aktuell halten
`git -C "$HOME/Claude/elevengreen-software-factory" pull --ff-only -q`. Ändert sich dabei `local-skills/to-factory-elevengreen/SKILL.md`, diese Datei neu lesen und der neuen Fassung folgen. Scheitert der Pull, kurz melden und weitermachen.

## 1. Prüfen
1. `git -C "$REPO" remote get-url origin` zeigt auf `helloElevengreen/elevengreen-testumgebung-claude`. Sonst abbrechen.
2. Spec finden: `ls -d "$REPO"/features/<ID>-*/` mit `spec.md` darin. Fehlt sie: abbrechen, „Erst `/write-spec-elevengreen`.“
3. Spec liegt auf GitHub: `git -C "$REPO" fetch origin` und `git -C "$REPO" diff --quiet origin/main -- features/<ordner>/spec.md`. Ist sie lokal geändert, nicht committet oder nicht gepusht: sagen, was fehlt, und fragen, ob du nur `features/` committen und pushen sollst (`pull --rebase` vorher). Nicht ungefragt pushen.
4. Doppelte Übergabe vermeiden: `gh issue list -R $GH --state open --search "<ID> in:title" --json number,title,labels`.
   - Offenes Issue **mit** Label `factory`: Link zeigen, weiter bei Schritt 3 (Abhängigkeiten nachziehen), kein zweites Issue.
   - Offenes Issue **ohne** Label `factory` (alte Übergabe, zurückgehalten): dieses verwenden, weiter bei Schritt 3.

## 2. Abhängigkeiten aktualisieren
Seit dem Spec-Interview können neue Specs dazugekommen sein. Deshalb noch einmal:
1. Abschnitt „Abhängigkeiten“ der Spec lesen.
2. Kurzprüfung wie in `/write-spec-elevengreen` Schritt 3 gegen alles, was **seit dem letzten Commit der Spec** neu ist (`git -C "$REPO" log -1 --format=%cI -- features/<ordner>/spec.md`, dann neuere offene Issues und PRs). Neue Abhängigkeit gefunden: dem Nutzer in einer Zeile zeigen, nach Bestätigung in der Spec ergänzen und mit pushen.
3. Zu jeder Abhängigkeit die Issue-Nummer ermitteln: `gh issue list -R $GH --state all --search "<DEP-ID> in:title" --json number,title,state`.
   - Kein Issue vorhanden, aber Spec da: dem Nutzer vorschlagen, die Voraussetzung zuerst zu übergeben (diesen Befehl für sie ausführen). Ohne Issue der Voraussetzung lässt sich nichts verknüpfen.
   - Keine Spec und kein Issue: Abhängigkeit kann nicht gebaut werden. Abbrechen und sagen, was fehlt.

## 3. Issue anlegen, **zuerst ohne** Label `factory`
Reihenfolge ist wichtig: Erst verknüpfen, dann das Label setzen. Sonst beginnt die Factory, bevor sie von der Abhängigkeit weiß.

1. Text (Datei im Temp-Ordner):
   ```
   Spec: features/<ordner>/spec.md

   <ein Satz, worum es geht, aus den User Stories>

   **Abhängigkeiten:** <FEAT-3 (#32), … oder „keine“>

   **Akzeptanzkriterien (Kurzfassung):**
   - AK-1: …

   _Die Spec ist der Vertrag. Die Factory baut danach und meldet sich hier bei Fragen._
   ```
2. Neues Issue: `gh issue create -R $GH --title "<ID>: <Feature-Name>" --body-file <datei>` (ohne `--label`). Nummer aus dem Link merken (`N`).
3. Je Abhängigkeit mit Issue-Nummer `M` verknüpfen:
   `gh api -X POST repos/$GH/issues/N/dependencies/blocked_by -F issue_id=$(gh api repos/$GH/issues/M --jq .id)`
   Kontrolle: `gh api repos/$GH/issues/N/dependencies/blocked_by --jq '.[].number'` zeigt alle `M`. Klappt das nicht, **kein** Label setzen, Fehler melden.
4. Erst jetzt: `gh issue edit N -R $GH --add-label factory`.
5. `features/INDEX.md` hier nicht ändern.

## 4. Rückmeldung
Issue-Link und eine Zeile Status:
- Ohne Abhängigkeit: „Die Factory übernimmt innerhalb einer Minute, sobald sie frei ist.“
- Mit Abhängigkeit: „Wartet auf FEAT-3 (#32). Die Factory startet von selbst, sobald FEAT-3 gemergt und, falls es eine Migration hat, mit `/migrate-elevengreen` migriert ist.“
