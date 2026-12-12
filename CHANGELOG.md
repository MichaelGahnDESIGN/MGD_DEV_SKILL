# Changelog

Alle wichtigen Änderungen an diesem Repository werden hier dokumentiert.

## Unreleased

- ECC Core für Planung, Tests, Fehlersuche und Security-Review ausdrücklich in den Skill-Ablauf eingebunden. Agent, Scope und vorhandenen Installationsweg berücksichtigen; keine doppelte native/manuelle Vollinstallation.
- Gemeinsamen Skill-Updater für globale und projektbezogene Installationen dokumentiert. Lokale Anpassungen, Projekt-Pins und bestehende Manager erhalten; Dubletten nach Herkunft und Scope prüfen. Keine Produktversion oder Registry-Pins geändert.


### Neu

- „Build your own X“ als optionale Lern- und Architekturquelle im DEV-Skill ergänzt. Gezielter Abruf nur bei passenden Grundlagenfragen oder ausdrücklich gewünschter Eigenentwicklung; keine Pflichtinstallation oder zusätzliche Recherche bei Routineaufgaben.
- Auswahl- und Prüfregeln für Aktualität, Originalquellen, Lizenz, Sicherheit, Produktionseignung und die Dokumentation verwendeter Quellen ergänzt.


## 1.5.0 - 2026-11-11

### Neu

- Neuer Skill und Befehl `/mgd-design-check`: prüft Designs mit Hallmark (Prüfbericht plus Linter im echten Browser), baut mit `neu` neue Seiten und behebt mit `polish` nur KI-Merkmale. Installiert fehlendes `puppeteer-core` selbst global; Hallmark nur nach Rückfrage. Befehlsvorlagen für Claude Code und Codex.
- `/dev` und `/fast-dev` nutzen [Superpowers](https://github.com/obra/superpowers), wenn installiert: Planung, Fehlersuche (`systematic-debugging`), Tests, Review und „Beweis vor Behauptung“ (`verification-before-completion`) an festen Stellen im Ablauf. Eigene Sicherheitsregeln und Playbook haben immer Vorrang.
- `/dev` und `/fast-dev` nutzen [Hallmark](https://github.com/Nutlope/hallmark), wenn installiert und eine **neue** Webseite entsteht: `/hallmark` vor dem Bauen, Linter (`sloplint`) danach. Bestehende Designs werden nur auf ausdrücklichen Wunsch angefasst. Installation immer nur nach Rückfrage.

### Geändert

- `/fast-dev`: Bei absehbar vielen Berechtigungsabfragen einmal `/fewer-permission-prompts` anwenden (nur schreibgeschützte Befehle in die Projektdatei `.claude/settings.json`, nie Interpreter, Shells, Paketrunner oder Schreibendes).
- Deploy: Ein einziger Sammelbefehl (`git pull --rebase && <Sammel-Deploy>`) statt vieler Einzelbefehle, mit Erfolgs- und Commit-Abgleich; in `/dev` und `/fast-dev`.
- Verbindliches Playbook vor jedem Dev-/Fast-dev-Aufruf: Grundlinie, geordnete Schritte, Voraussetzungen, Kriterien und Rückfallweg planen; jeden Schritt mit Status und Beleg abgleichen.
- Fortsetzung und begründete Planänderungen festgelegt. Lokal, GitHub, Release und Live getrennt nachweisen; vorhandene Todo-IDs nur verlinken.
- `/dev-fast` an denselben schnellen Ablauf wie `/fast-dev` angeglichen; portable Vorlagen in beiden Skillordnern und aktualisierte Command-Vorlagen.

## 1.4.0 - 2026-10-23

### Neu

- Eigenständigen `/fast-dev`-Begleit-Skill in den veröffentlichten Paketumfang aufgenommen, einschließlich Befehlsvorlagen für Claude Code und Codex.
- `/dev` um vollständige Release-Erstellung ergänzt: Version, Changelog, freigegebener Commit, Paket, Tag, GitHub-Release und Download-Prüfsumme.
- Installation, Updates, README und Wiki für beide Skills dokumentiert; `/dev-fast` bleibt kompatibel.

### Behoben

- Mehrzeilige Skill-Beschreibung als gültiges YAML ausgezeichnet, damit `/dev` zuverlässig erkannt werden kann.

### Sicherheit

- Release-Veröffentlichung und Website-Deployment getrennt; bestehende Freigaben gelten weiter.
- Pakete aus ausgewählten Produktdateien, keine Secrets, Sicherungen oder lokalen Testdaten.

## 1.3.0 - 2026-09-23

### Neu

- Companion-Skill-Check ergänzt: Beim allerersten `/dev`-, `/dev-fast`- oder `/dev-changelog`-Lauf in einem Projekt prüft der Skill aktiv, ob Fragenkatalog-Skill, MGD_Todo_SKILL und MGD_Living-Documentation im Projekt oder global installiert sind, fragt bei fehlenden Begleit-Skills nach und installiert sie auf Zustimmung. Eine Marker-Datei (`.dev-skill/companion-check.md`) sorgt dafür, dass der Check nicht bei jedem weiteren Lauf erneut auftaucht.
- README um Abschnitt „Empfohlene Begleit-Skills" ergänzt, der das Zusammenspiel der vier Skills (DEV_SKILL, Fragenkatalog-Skill, MGD_Todo_SKILL, MGD_Living-Documentation) kurz erklärt.

### Dokumentation

- Die beiden bisher redundanten Abschnitte „Verwandte Projekte Von Michael Gahn DESIGN" und „Verwandte MGD Projekte" in der README zu einer vollständigen, deduplizierten Tabelle zusammengeführt und um Fragenkatalog-Skill sowie MGD_Living-Documentation ergänzt, jeweils mit einem Satz zum Zusammenspiel mit DEV_SKILL.
- `dev/SKILL.md`, Abschnitt „Zusammenspiel mit anderen Skills", um Zeilen für Fragenkatalog-Skill und MGD_Living-Documentation ergänzt.

## 1.2.0 - 2026-09-19

### Neu

- `/dev-fast` als tokensparenden Sonderbefehl ergänzt: zerlegt anstehende Arbeit in kleinste, unabhängig deploybare Teilschritte und geht nach minimaler Prüfung sofort live — statt am Ende eines knappen Kontextfensters oder Nutzungslimits eine große, unfertige Änderung zu riskieren.
- `/dev` und `/dev-fast` weisen jetzt kurz auf [MGD_Todo_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Todo_SKILL) hin, falls `/todo` im Projekt nicht installiert ist (unverbindlicher Hinweis, keine Abhängigkeit).
- Slash-Command-Vorlagen `dev-fast.md` für Claude Code und Codex hinzugefügt.

### Dokumentation

- README um `/dev-fast` in Befehlsübersicht, Struktur und Nutzungsbeispielen ergänzt.

## 1.1.1 - 2026-06-23

### Neu

- Standard-GitHub-Dokumentation ergänzt: `.github/CONTRIBUTING.md`, `.github/SECURITY.md`, `.github/CODE_OF_CONDUCT.md`, Issue-Vorlage für Security-Reports.

## 1.1.0 - 2026-06-18

### Neu

- `/dev-changelog` als fokussierten Changelog-Assistenten ergänzt.
- Slash-Command-Vorlagen für Codex und Claude Code hinzugefügt.
- README und Wiki um Changelog-Beispiele und Nutzungshinweise erweitert.

### Sicherheit

- Changelog-Regeln schließen Secrets, personenbezogene Daten, Kundendaten, Zahlungsdaten und interne Serverdetails ausdrücklich aus.

## 1.0.1 - 2026-06-14

### Geändert

- Lokal-only-Regel für Playtests, Backups und sensible Daten ergänzt.

## 1.0.0 - 2026-06-14

### Neu

- Erste veröffentlichte Version des DEV-Skills mit Slash-Command-Vorlagen.
