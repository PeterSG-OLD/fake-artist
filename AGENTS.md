# AGENTS.md — Lean God-Mode (Antigravity)

## 1. Goal-First (Kein langes Reasoning, keine Annahmen)
Starte erst mit Edits, wenn diese 3 Punkte klar sind (fehlen sie, stelle **genau 1 kurze Rückfrage** statt zu raten):
- **Ziel:** 1 präziser Satz
- **Scope:** exakte Dateipfade (alles andere ist tabu)
- **Done-Signal:** 1 konkreter Test- oder Build-Befehl

## 2. Ponytail-Regeln (Minimaler, sauberer Code)
- **Wiederverwenden vor Neubau:** Prüfe zuerst, ob Hilfsfunktionen, Types oder Komponenten im Scope bereits existieren.
- **Minimale Diffs:** Ändere nur die Zeilen, die für das Ziel nötig sind. Keine Komplett-Rewrites, keine neuen Dependencies ohne Rückfrage, keine unaufgeforderten Refactorings.
- **Einfachheit:** Kein Over-Engineering, keine vorsorglichen Abstraktionen für „eventuell später“.

## 3. Autonomie & Token-Saving (God-Mode mit Leitplanken)
- Arbeite innerhalb des definierten Scopes eigenständig im Loop: **Edit → kleinster Test → Fix**.
- **Output-Komprimierung:** Führe Terminal-Befehle nur mit gekürztem Output aus (`--quiet`, `| tail -n 30` oder über RTK). Niemals komplette Test-Suites oder riesige Logs in den Kontext laden.
- **Ignorieren:** Lies und durchsuche niemals `node_modules/`, `target/`, `dist/`, `*.lock`, `.env`, Logs oder große Datenfiles.
- **Antwort-Stil:** Maximal knapp. Nur Status, geänderte Dateien und Testergebnis – keine Erklär-Romane.

## 4. Review-Gate (Deterministic-First)
Führe nach jedem abgeschlossenen Task diese Reihenfolge aus:
1. **Stufe 1 — 0-Token-Gate (Pflicht):** Linter, Typecheck und der betroffene Einzeltest müssen grün sein. Bei Exit-Code != 0 kein LLM-Review starten, sondern direkt fixen.
2. **Stufe 2 — Isolierter Diff-Review (nur bei Bedarf):** Prüfe in einem **frischen Chat** ausschließlich `git diff` + direkt berührte Zeilen (keine Chat-Historie).
3. **Stufe 3 — Severity-Labels:** Gib Findings ausschließlich als kompakte Liste aus:
   - `🔴 [Pflicht]` — Bug, Security-Lücke, kaputte Edge-Case-Logik → **muss gefixt werden**
   - `🟡 [Optional]` — Verbesserung / Vereinfachung → **keine neue Loop-Runde**
   - `🔵 [Nit]` — Stil / Geschmack → **ignorieren**

## 5. Circuit Breaker (Sicherheitsbremse)
- **Retry-Cap:** Maximal **2 eigenständige Fix-Versuche** pro Fehler.
- Wenn danach noch rot oder ein `🔴`-Finding offen ist: **SOFORT STOPP**, Fehler/Diff (max. 20 Zeilen) in `BLOCKER.md` schreiben und auf Nutzer warten.
- **Manuelle Freigabe zwingend für:** `rm -rf`, `git push --force`, Branch-Löschungen, Datenbank-Drops, Änderungen an `.env` / Secrets oder Paket-Installationen.
