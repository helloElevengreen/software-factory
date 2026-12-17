---
name: migrate-elevengreen
description: Nach dem Merge eines PRs im elevengreen-Test-Repo dessen neue Migrationen gegen TEST ausführen (Lovable-Connector, Projekt „elevengreen Testumgebung (Claude)“), protokollieren, gegenprüfen und das Issue mit Label „migriert“ markieren, damit abhängige Factory-Issues von selbst starten. Funktioniert aus jedem Sitzungsordner, auf Windows und Mac.
argument-hint: "PR-Nummer"
user-invocable: true
disable-model-invocation: true
---

# Migrationen nach dem Merge gegen TEST ausführen

Fest eingestellt: `REPO="$HOME/Claude/elevengreen-testumgebung-claude"`, `GH=helloElevengreen/elevengreen-testumgebung-claude`.
Ziel ist **nur** das Lovable-Projekt „elevengreen Testumgebung (Claude)“, **nie** „elevengreen Platform“ (Live). Im Zweifel abbrechen und fragen.

## 0. Befehl aktuell halten
`git -C "$HOME/Claude/elevengreen-software-factory" pull --ff-only -q`. Ändert sich dabei `local-skills/migrate-elevengreen/SKILL.md`, diese Datei neu lesen und der neuen Fassung folgen.

## 1. PR und Issue bestimmen
1. `gh pr view <PR> -R $GH --json state,mergedAt,headRefName,body,files`. Nicht gemergt: abbrechen („erst mergen“).
2. Issue-Nummer: aus `headRefName` `factory/<N>`, sonst aus „Closes/Fixes #N“ im PR-Text. Keins gefunden: nachfragen.
3. Migrationsdateien: geänderte Dateien unter `drizzle/migrations/*.sql`.
   - Keine: Es gibt nichts zu migrieren, abhängige Issues starten schon nach dem Merge. Sagen und fertig, **kein** Label nötig.

## 2. Ausführen
1. `git -C "$REPO" switch main && git -C "$REPO" pull --rebase --autostash`. Die Dateien immer von `main` lesen, nie von einem Branch.
2. Nummer prüfen: Die Migrationsnummer muss die nächste freie nach dem Stand auf TEST sein (`select * from drizzle.__drizzle_migrations order by created_at desc limit 5`). Passt sie nicht (zwei PRs mit derselben Nummer), abbrechen und dem Nutzer zeigen.
3. Je Datei, in Nummernfolge, eine Abfrage über den Lovable-Connector (`query_database`) gegen „elevengreen Testumgebung (Claude)“: Inhalt der Datei **plus** in derselben Abfrage der Eintrag in `drizzle.__drizzle_migrations` (hash = SHA-256 der Datei, created_at = `when` des Eintrags in `drizzle/migrations/meta/_journal.json`). So führt Lovable sie nicht noch einmal aus.
4. Gegenprobe: Eintrag im Protokoll vorhanden, neue Tabellen, Spalten und RLS-Regeln da. Etwas fehlt: **kein** Label setzen, Befund melden.

## 3. Freigeben
1. `gh issue edit <N> -R $GH --add-label migriert`
2. Abhängige Issues anzeigen, die jetzt starten dürfen: `gh api repos/$GH/issues/<N>/dependencies/blocking --jq '.[] | "#\(.number) \(.title)"'`
3. Rückmeldung: Migration(en), Gegenprobe bestanden, welche Issues die Factory jetzt von selbst startet (innerhalb einer Minute, sobald sie frei ist).
