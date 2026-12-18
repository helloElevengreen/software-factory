---
name: to-live-elevengreen
description: Getesteten Stand der elevengreen-Testumgebung (helloElevengreen/elevengreen-testumgebung-claude, main) in die Live-Version der elevengreen app übertragen (Repo helloElevengreen/elevengreen-hub, Lovable-Projekt „elevengreen Platform“). Lage prüfen, Sicherung, Code-Branch und PR, Migrationen mit Probelauf, Publish-Hinweise, Prüfung danach. Mit STOPPs, an denen der Mensch freigibt. Funktioniert aus jedem Sitzungsordner, auf Windows und Mac. Optional mit Argument „nachkontrolle“ für den Check am nächsten Morgen.
argument-hint: "[nachkontrolle]"
user-invocable: true
disable-model-invocation: true
---

# Testumgebung → Live übertragen

Ausführliche Anleitung für Menschen: `Factory/20261218_Anleitung_Uebertrag_Test_nach_Live.md` im elevengreen-OneDrive. Dieser Befehl ist die ausführbare Fassung davon.

## Feste Werte

| | Test | Live |
|---|---|---|
| Repo | `helloElevengreen/elevengreen-testumgebung-claude` | `helloElevengreen/elevengreen-hub` |
| Klon | `$HOME/Claude/elevengreen-testumgebung-claude` | `$HOME/Claude/elevengreen-hub` (bei Andreas zusätzlich `elevengreen-hub-LIVE-nur-lesen`, den **nicht** nutzen, Push ist dort absichtlich gesperrt) |
| Lovable-Projekt | „elevengreen Testumgebung (Claude)“ `cbbd8d2c-c61e-49a3-85c6-1cc64a55deb9` | „elevengreen Platform“ `201e2daf-c700-482e-a2f3-a41f15bfc148` |
| Datenbank-Ref | `mdqcgvytjvdwujimbubd` | – |

Umgebungsdateien, die immer auf dem Live-Stand bleiben: `.env`, `supabase/config.toml`, `src/integrations/supabase/` (ganzer Ordner), `src/assets/elevengreen-logo-email.png.asset.json`.

## Regeln (gelten in jedem Schritt)

- An jedem **STOPP** anhalten, dem Menschen zeigen, was du gefunden hast, und auf ausdrückliche Freigabe warten.
- Daten echter Vereine in Live nur lesen. Schreibende Tests in Live nur in Testvereinen (`elevengreen TEST – …`, `AK Handball Beispiel 1`).
- In der Live-Datenbank nur ausführen: SELECT, die Sicherung aus Schritt 3, die Migrationsdateien von Test-`main` aus Schritt 6. Sonst nichts.
- Migrationen immer von `main` lesen, nie von einem Branch.
- Nicht veröffentlichen. Publish macht der Mensch in Lovable. Bei Lovable-Sicherheitshinweisen nie „Fix“ oder „Fix all“ empfehlen, ohne zu erklären, was es ändert.
- Keine Änderungen per Lovable-Chat im Live-Projekt.
- Weicht etwas von dieser Beschreibung ab: abbrechen, Befund melden.
- Antworte auf Deutsch, du-Form, knapp. Echte Vereinsnamen nur nennen, wenn der Mensch sie für eine Entscheidung braucht.

## 0. Befehl aktuell halten

`git -C "$HOME/Claude/elevengreen-software-factory" pull --ff-only -q`. Ändert sich dabei `local-skills/to-live-elevengreen/SKILL.md`, die Datei neu lesen und der neuen Fassung folgen.

Ist das Argument `nachkontrolle`: direkt zu Schritt 10.

## 1. Lage prüfen

1. Live-Klon holen oder aktualisieren:
   - fehlt er: `git clone https://github.com/helloElevengreen/elevengreen-hub.git "$HOME/Claude/elevengreen-hub"`
   - sonst: `git -C "$HOME/Claude/elevengreen-hub" switch main && git -C "$HOME/Claude/elevengreen-hub" pull --ff-only`
   - `git -C "$HOME/Claude/elevengreen-hub" remote -v` muss auf `helloElevengreen/elevengreen-hub` zeigen.
2. Letzten Übertrag finden: `git -C "$HOME/Claude/elevengreen-hub" log --format='%h %ad %s' --date=short -20 origin/main`. Der Test-Commit steht im Titel des letzten Übertrags in Klammern („… Testumgebung (498cc15) nach Live“). Commits danach dürfen nur Lovable-Commits sein (z. B. „Work in progress“, neu erzeugte Typen unter `src/integrations/supabase/`). Prüfe das mit `git show --stat`. Steht dort anderer Code: **STOPP**, jemand hat direkt in Live geändert.
3. `gh pr list -R helloElevengreen/elevengreen-hub` muss leer sein, sonst **STOPP**.
4. Live-Datenbank (Lovable-Connector `query_database`, Projekt `201e2daf-…`):
   `select count(*) n, max(created_at) letzte from drizzle.__drizzle_migrations;`
   Den `created_at` mit dem `when` in `drizzle/migrations/meta/_journal.json` des Live-Repos abgleichen und daraus die letzte Live-Nummer bestimmen.
5. Test-Repo: `git -C "$HOME/Claude/elevengreen-testumgebung-claude" switch main && git -C "$HOME/Claude/elevengreen-testumgebung-claude" pull --rebase --autostash`.
6. Gemergte, aber nicht migrierte Factory-PRs: alle seit dem letzten Übertrag gemergten PRs mit Dateien unter `drizzle/migrations/*.sql` auflisten (`gh pr list -R helloElevengreen/elevengreen-testumgebung-claude --state merged --search "merged:>JJJJ-MM-TT" --json number,title,files,closingIssuesReferences`). Jedes zugehörige Issue muss das Label `migriert` tragen. Gegenprobe in TEST: Anzahl in `drizzle.__drizzle_migrations` (Projekt `cbbd8d2c-…`) passt zur höchsten Nummer auf `main`. Fehlt etwas: **STOPP**, erst `/migrate-elevengreen`.

## 2. Paket festlegen

1. `T=$(git -C "$HOME/Claude/elevengreen-testumgebung-claude" rev-parse --short origin/main)`, letzter Übertrag `L` aus Schritt 1.2.
2. Features im Paket: `git -C "$HOME/Claude/elevengreen-testumgebung-claude" log --oneline $L..$T` und die zugehörigen FEAT-/BUG-/TASK-Nummern.
3. Neue Migrationen: Dateien in `drizzle/migrations/` mit Nummer über der letzten Live-Nummer. Die Nummern müssen lückenlos an Live anschließen. Tun sie es nicht: **STOPP**.
4. Edge Functions: `git diff --stat $L $T -- supabase/functions`.
5. Risiken je Migration auflisten:
   - überschreibt Kriterien, Texte, Formular-Konfigurationen (`update criteria`, `update sport_texts`, `criteria_equivalence`, `regulations` …) → Prüfsummen müssen danach neu freigegeben werden;
   - ändert Vereinsdaten (`club_criteria_status`, `clubs`, `club_*`) → betroffene Zeilen in Live per SELECT zählen;
   - löscht Spalten oder Tabellen → **ausdrücklich** nennen.
6. **STOPP**: Zeige als Tabelle: Test-Commit, Features, Migrationen mit Risiko, Edge Functions, betroffene Live-Zeilen. Frage: „Sind alle diese Features getestet?“ Weiter nur mit Ja. Ist ein Feature ungetestet, bricht der Übertrag hier ab, weil immer der ganze Stand von `main` mitgeht.

## 3. Sicherung

1. Tabellen bestimmen: immer `criteria`, `sport_texts`, `criteria_equivalence`, `club_criteria_status`, `clubs`, dazu jede Tabelle, die eine Migration des Pakets mit `update`, `delete` oder `alter` anfasst.
2. In Live: `create schema if not exists sicherung_JJJJMMTT;` und je Tabelle `create table sicherung_JJJJMMTT.<t> as table public.<t>;` (gibt es die Tabelle in der Sicherung schon, abbrechen und melden).
3. Zeilenzahlen Sicherung gegen Original vergleichen.
4. Rückweg als SQL vorbereiten (je Tabelle in Reihenfolge der Abhängigkeiten zurückspielen) und als Datei `uebertrag_JJJJMMTT_rueckweg.sql` im Scratchpad ablegen. Nicht ausführen.
5. **STOPP**: Schema, Tabellen mit Zeilenzahl, Rückweg-Datei nennen. Ändert das Paket Vereinsdaten, empfehlen, den Rückweg vorher in TEST zu erproben.

## 4. Code übertragen

```bash
cd "$HOME/Claude/elevengreen-hub"
git switch main && git pull --ff-only
git switch -c uebertrag/JJJJ-MM-TT
git fetch https://github.com/helloElevengreen/elevengreen-testumgebung-claude.git main
git checkout FETCH_HEAD -- .
git checkout origin/main -- .env supabase/config.toml src/integrations/supabase src/assets/elevengreen-logo-email.png.asset.json
```

Prüfen, jede Abweichung ist ein **STOPP**:

1. `git diff --stat origin/main -- .env supabase/config.toml src/integrations/supabase src/assets/elevengreen-logo-email.png.asset.json` ist leer.
2. `git grep -n -e mdqcgvytjvdwujimbubd -e cbbd8d2c` findet nichts.
3. In Test gelöschte Dateien: `git diff --name-status origin/main FETCH_HEAD --diff-filter=D`. Ausnahmen, die bleiben: die Umgebungsdateien, `supabase/migrations/` (Lovable), Migrationsdateien, die es nur in Live gibt. Sonstigen gelöschten Code mit `git rm` nachziehen und auflisten.
4. `drizzle/migrations/meta/_journal.json` enthält die Live-Einträge und alle neuen Einträge.
5. Typprüfung und Tests wie in `docs/stack.md` des Test-Repos laufen grün.
6. Commit `Übertrag Testumgebung ($T) nach Live`, `git push -u origin uebertrag/JJJJ-MM-TT`. Vor dem Push `git remote -v` prüfen.

## 5. PR

1. `gh pr create -R helloElevengreen/elevengreen-hub --base main --head uebertrag/JJJJ-MM-TT --title "Übertrag Testumgebung ($T) nach Live"` mit Beschreibung: Features, Migrationen mit Risiko, betroffene Live-Zeilen, Edge Functions, Prüfliste aus Schritt 9.
2. **STOPP**: Link zeigen. Der Mensch prüft „Files changed“ und mergt selbst. Hinweis: Der Merge veröffentlicht nichts. Die Lovable-Vorschau des Live-Projekts arbeitet aber mit der Live-Datenbank, dort bis nach Schritt 8 nichts speichern.

## 6. Migrationen in Live

1. Nach dem Merge: SQL-Datei `uebertrag_JJJJMMTT_migrationen.sql` im Scratchpad bauen:
   - `begin;`
   - je neue Migration in Nummernfolge: Inhalt der Datei (von Test-`main`), danach
     `insert into drizzle.__drizzle_migrations (hash, created_at) values ('<sha256>', <when>);`
     mit sha256 der Datei (`sha256sum` unter Windows/Git Bash, `shasum -a 256` auf dem Mac) und `when` aus `_journal.json`;
   - `commit;`
2. **Probelauf**: dieselbe Datei mit `rollback;` statt `commit;` über `query_database` gegen `201e2daf-…`. Fehler: **STOPP**, Fehlermeldung zeigen, nichts weiter ändern.
3. **STOPP**: „Probelauf fehlerfrei. Echten Lauf ausführen?“ Zwei Wege anbieten:
   - Claude führt die Datei mit `commit;` über den Connector aus;
   - der Mensch fügt die Datei im SQL-Editor von Lovable Cloud (Projekt „elevengreen Platform“) ein und führt sie aus. So lief es am 06.12.
   Lehnt das System die Ausführung über den Connector ab, den zweiten Weg nehmen.
4. Gegenprobe: Anzahl in `drizzle.__drizzle_migrations` = vorher + Anzahl neuer Migrationen, letzter Eintrag passt. Neue Tabellen, Spalten, RLS-Regeln vorhanden.

## 7. Edge Functions

Nur wenn Schritt 2.4 Änderungen zeigt: Dem Menschen sagen, welche Funktion in Live neu bereitgestellt werden muss. Wie das in Lovable geht, ist noch nicht dokumentiert. Den Weg, den der Mensch wählt, am Ende in die Anleitung eintragen lassen.

## 8. Veröffentlichen (Mensch)

Sagen: „Jetzt in Lovable → elevengreen Platform → Publish → Update.“ Sicherheitshinweise vorher lesen lassen. Bekannt und unkritisch: Alle Angemeldeten können `platform_settings` lesen (nur Vereinslook-Schalter und UEFA-Preistext, schreiben nur Superadmins), dort „Update anyway“. Neue Hinweise: erklären, nicht pauschal fixen. Warten, bis der Mensch „veröffentlicht“ meldet.

Lovable macht danach oft selbst einen Commit (neu erzeugte Typen). `git pull` im Live-Klon, prüfen, dass nur `src/integrations/supabase/` betroffen ist und die Typprüfung grün bleibt.

## 9. Live prüfen

Datenbank, nur SELECT:
1. `select jobname, schedule, active from cron.job;` `expire-trials` und `trial-mails` aktiv.
2. Ändert das Paket Vereinsdaten: Sicherung gegen Live vergleichen, nur gewollte Änderungen.

App `app.elevengreen.eu` (Browser, der Mensch meldet sich selbst an, Zugangsdaten nie eintippen):
3. Hat Schritt 2.5 Prüfsummen-Bedarf gezeigt: Mensch gibt auf `/admin/pruefung` neu frei. Danach alle Regelwerke und UEFA-Zuordnungen „freigegeben“.
4. Neue Features im Testverein nach den Akzeptanzkriterien aus `features/<ID>-…/spec.md` durchklicken, mit Speichern.
5. Je einen echten Verein der betroffenen Regelwerke öffnen, nur ansehen, HBL zuerst.
6. PDF-Bericht im Testverein erzeugen.
7. `/auth?mode=signup` zeigt den neuen Stand (Beleg, dass Publish gegriffen hat).

Bricht etwas: nichts weiter ändern, Befund melden, Rückweg-Datei aus Schritt 3 nennen. Für den Code gibt es keinen erprobten Rückweg, das offen sagen.

Abschluss: Tabelle „geprüft / Ergebnis“, dazu „Nachkontrolle morgen nach 08:00 mit `/to-live-elevengreen nachkontrolle`“.

## 10. Nachkontrolle (Argument `nachkontrolle`)

1. `select status_code, left(content::text,200), created from net._http_response order by created desc limit 3;` Lauf von `trial-mails` heute um 08:00 mit Status 200.
2. Vorhandene Sicherungsschemata auflisten (`select nspname from pg_namespace where nspname like 'sicherung_%';`).
3. **STOPP**: „Sicherung `sicherung_…` löschen?“ Nur mit Ja: `drop schema sicherung_JJJJMMTT cascade;`
4. Im Live-PR einen Kommentar „Live geprüft am …“ mit der Prüftabelle hinterlassen.
