<!-- MGD-HEADER -->
<p align="center"><a href="https://Michael-Gahn.de"><img src="assets/mgd-logo.png" alt="Michael Gahn DESIGN" width="48"></a></p>

<p align="center"><img src="assets/banner.svg" alt="MGD DEV" width="100%"></p>

<p align="center">
  <img alt="Lizenz" src="https://img.shields.io/github/license/MichaelGahnDESIGN/MGD_DEV_SKILL?label=Lizenz">
  <a href="https://github.com/MichaelGahnDESIGN/MGD_DEV_SKILL/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/MichaelGahnDESIGN/MGD_DEV_SKILL?label=Release"></a>
  <img alt="Sprache" src="https://img.shields.io/badge/Sprache-Shell-2f6fed">
  <a href="https://Michael-Gahn.de"><img alt="by Michael Gahn DESIGN" src="https://img.shields.io/badge/by-Michael%20Gahn%20DESIGN-cd1616"></a>
</p>
<!-- /MGD-HEADER -->

# DEV-Skill

Ich nutze AI-Agenten nicht nur zum Schreiben einzelner Dateien, sondern auch für
die wichtigen Projektaufgaben am Rand: Stände prüfen, GitHub
abgleichen, Backups im Blick behalten, Deployments vorbereiten, Browser-Smokes
machen und am Ende sauber dokumentieren, was wirklich passiert ist.

Aus genau diesem Alltag heraus ist der **DEV-Skill** entstanden.

Der Skill ist eine wiederverwendbare Arbeitsanweisung für Claude Code, ChatGPT
Codex und andere AI-Agenten. Er soll einem Agenten helfen, ein Softwareprojekt
nicht hektisch, sondern kontrolliert in einen nachvollziehbaren Arbeitsstand zu
bringen.

Wichtig: Der Skill ist projektneutral. Er enthält keine festen Projektnamen,
keine privaten Serverpfade und keine kundenspezifischen Annahmen. Der Agent soll
immer aus dem jeweiligen Repository ableiten, welche Regeln, Testbefehle,
Deployment-Ziele, Backup-Orte und Dokumentationsstrukturen gelten.

## Wofür ich den Skill gebaut habe

Ich wollte einen wiederverwendbaren Ablauf für typische Projekt-Situationen, in
denen ein Agent mehr tun muss als nur Code ändern.

Zum Beispiel:

- offene Änderungen, Branches, Remotes und Tags prüfen;
- lokale Arbeit mit GitHub abgleichen;
- Dev-, Staging- und Live-Stände vergleichen;
- Tests, Builds und Smoke-Checks ausführen;
- Weboberflächen mit Playwright oder einem Browser-Tool prüfen;
- Backups und Rückfallwege vor Deployments berücksichtigen;
- Changelog-Dateien pflegen, damit Änderungen später in Updatern, Menüs oder
  Notificationcentern nutzbar werden;
- alte Backups, Build-Artefakte und Cache-Dateien vorsichtig einordnen;
- Projektwissen und Dokumentation aktualisieren;
- am Ende klar berichten, was geprüft wurde und was offen bleibt.

Der Skill ist besonders dann hilfreich, wenn ein Projekt übergeben,
veröffentlicht, aufgeräumt oder für den nächsten Arbeitsschritt vorbereitet
werden soll.

## Was dieser Skill nicht ersetzt

Der DEV-Skill ist kein Autopilot für Live-Deployments. Er ersetzt keine
menschliche Freigabe, keinen Restore-Test, kein Security-Audit und keine
rechtliche Prüfung.

Er ist bewusst vorsichtig formuliert. Wenn es um Produktivsysteme, Datenbanken,
Uploads, Admin-Bereiche, Zahlungen oder personenbezogene Daten geht, soll der
Agent lieber einmal mehr nachweisen, was er tut, als einmal zu schnell handeln.

## Verbindliches Playbook bei jedem Aufruf

`/dev`, `/fast-dev` und der Alias `/dev-fast` planen **vor der Umsetzung** ein
Playbook und arbeiten dessen Schritte in Reihenfolge ab. Ein bestehendes
Playbook wird fortgeführt. Ohne Projektvorgabe liegt es unter
`docs/playbooks/<Datum>-<Auftrag>.md`; bei rein lesenden Aufträgen steht es im Bericht.

Das Playbook hält Ziel, Grundlinie, geschützte Bereiche, geordnete Schritte,
Voraussetzungen, betroffene Dateien, Erfolgskriterien, Rückfallweg und echte
Prüfbelege fest. Nach jedem Schritt werden Status und Ergebnis aktualisiert.
Bei Fehlern warten die abhängigen Schritte; Planänderungen werden vor dem neuen
Weg begründet. Beim Fortsetzen gleicht der Agent Playbook, Git und Zielstand ab.

Es ergänzt vorhandene Todos um die Ausführungsreihenfolge und verlinkt deren IDs.
Es ersetzt keine Aufgabenverwaltung und erteilt keine Deploy-/Löschfreigabe.
Lokal, GitHub, Release und Live bleiben getrennte Nachweise.

- [Vorlage im Dev-Skill](dev/references/PLAYBOOK.template.md)
- [Gleiche portable Vorlage im Fast-dev-Skill](fast-dev/references/PLAYBOOK.template.md)
- [Playbook-Ablauf im Wiki](https://github.com/MichaelGahnDESIGN/MGD_DEV_SKILL/wiki/Workflow-Playbook)

Beide Vorlagen liegen im jeweiligen Skillordner und werden bei der normalen
Ordnerinstallation mitkopiert. Fast-dev verwendet denselben Vertrag mit kleinen
Schritten und gezielten Prüfungen; keine umfassenden Testläufe ohne Anlass.

## Empfohlene Begleit-Skills

Der DEV-Skill spielt bewusst mit drei weiteren Skills von Michael Gahn DESIGN
zusammen, die im selben Projekt oft sinnvoll sind:

- **[Fragenkatalog-Skill](https://github.com/MichaelGahnDESIGN/Fragenkatalog-Skill)**
  — interaktiver Design-Fragenkatalog mit KI-Antworten aus wählbarer
  Experten-Perspektive, inklusive Rechts-Kategorie.
- **[MGD_Todo_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Todo_SKILL)**
  — selbst-gehostete `TODO.html` mit Bearbeiten-Funktion und
  Dokument-Verknüpfung.
- **[MGD_Living-Documentation](https://github.com/MichaelGahnDESIGN/MGD_Living-Documentation)**
  — lebendige Projektdokumentation (Entscheidungen, offene Punkte, Risiken,
  Testnachweise) als HTML+Markdown.

Keiner davon ist Voraussetzung für den DEV-Skill — er funktioniert auch ganz
allein. Wo sie aber vorhanden sind, ergänzen sie sich: der DEV-Skill prüft
Stände, Tests und Deployments, das Todo hält offene Befunde fest, die
Living-Documentation dokumentiert Entscheidungen und Risiken dauerhaft, und
der Fragenkatalog klärt offene Design- und Projektfragen, bevor sie zu
stillschweigenden Annahmen werden.

Beim **allerersten** `/dev`-, `/dev-fast`- oder `/dev-changelog`-Lauf in
einem Projekt prüft der Skill aktiv, welche dieser Begleit-Skills bereits
installiert sind, und fragt bei fehlenden nach, ob sie mitinstalliert werden
sollen — siehe `dev/SKILL.md`, Abschnitt „Companion-Skill-Check". Bei jedem
weiteren Lauf im selben Projekt wird nicht erneut gefragt.

## Design-Qualität mit Hallmark sowie ECC und Superpowers

Für neue Webseiten und Oberflächen arbeitet der DEV-Skill mit [Hallmark](https://github.com/nutlope/hallmark) zusammen. Bestehende Themes, Markenrichtlinien und eine gesperrte `design.md` haben Vorrang; ein Audit oder Redesign erfolgt nur bei ausdrücklichem Auftrag.

Bei einer beauftragten Erstinstallation richtet der Skill außerdem [ECC Core](https://github.com/affaan-m/ECC) und [Superpowers](https://github.com/obra/superpowers) passend zum tatsächlich verwendeten Agenten ein. Vorhandene Installationen, Scope und Manager zuerst prüfen. Updates verwenden denselben Manager; Nutzeranpassungen und Projekt-Pins bleiben erhalten.

## Optionale Lernreferenz: Build your own X

[Build your own X](https://github.com/codecrafters-io/build-your-own-x) sammelt
Schritt-für-Schritt-Anleitungen zu technischen Grundlagen, beispielsweise
Datenbanken, Editoren, Webservern und Coding-Agenten.

Der DEV-Skill zieht passende Quellen nur bei grundlegenden Architekturfragen,
Verständnisproblemen oder ausdrücklich gewünschten Eigenentwicklungen heran.
Bei normalen WordPress-, Plugin- oder Shop-Anpassungen entsteht daraus kein
zusätzlicher Recherchelauf. Die Sammlung wird nicht automatisch installiert.

Vor einer Übernahme prüft der Agent die Originalquelle auf Aktualität, Lizenz,
Sicherheit und Eignung. Projektkonventionen, offizielle Dokumentation und geeignete
etablierte Komponenten haben Vorrang; Lernbeispiele werden nicht ungeprüft als
Produktionscode übernommen. Verwendete Quellen und ihr Einfluss auf eine
Entscheidung werden im vorhandenen Playbook oder Architekturentscheid festgehalten.

- [Regel im DEV-Skill](dev/SKILL.md#build-your-own-x-als-optionale-referenz)
- [Auswahl- und Prüfregeln](dev/references/BUILD-YOUR-OWN-X.md)

## Grundprinzipien

Der Skill folgt ein paar einfachen Prinzipien:

- Erst verstehen, dann ändern.
- Erst sichern, dann deployen.
- Erst prüfen, dann behaupten.
- Keine Secrets in Git, Logs, Screenshots oder Abschlussberichte.
- Keine produktiven Löschungen oder Zahlungen ohne klare Freigabe.
- Keine privaten Pfade oder Zugangsdaten in öffentliche Dokumentation.
- Abweichungen und Risiken lieber klar benennen als schönreden.

Diese Haltung ist mir wichtig, weil AI-Agenten sehr schnell sehr viel bewegen
können. Geschwindigkeit ist gut, Nachvollziehbarkeit ist wichtiger.

## Repository-Struktur

```text
DEV-Skill/
├── LICENSE
├── README.md
├── .gitignore
├── .github/
│   └── ISSUE_TEMPLATE/
├── .claude/
│   └── commands/
│       ├── dev.md
│       ├── dev-changelog.md
│       ├── dev-fast.md
│       └── fast-dev.md
├── .codex/
│   └── commands/
│       ├── dev.md
│       ├── dev-changelog.md
│       ├── dev-fast.md
│       └── fast-dev.md
├── fast-dev/                 ← Eigenständiger Begleit-Skill mit MIT-Lizenz
├── mgd-design-check/         ← Design-Prüfung mit Hallmark (/mgd-design-check)
└── dev/
    ├── SKILL.md
    └── agents/
        └── openai.yaml
```

`dev/SKILL.md` ist die eigentliche Skill-Datei. Dort steht die vollständige
Arbeitsanweisung für den Agenten.

`dev/agents/openai.yaml` enthält Metadaten für Agenten-Umgebungen, die ein
kurzes Anzeigeprofil oder einen Standard-Prompt erwarten (z. B. OpenAI-basierte
Tool-Registries). Die Datei ist optional und hat keinen Einfluss auf Claude Code
oder Codex.

`.claude/commands/dev.md`, `.codex/commands/dev.md`,
`.claude/commands/dev-changelog.md`, `.codex/commands/dev-changelog.md`,
`.claude/commands/dev-fast.md` und `.codex/commands/dev-fast.md` sind
Befehlsvorlagen; `fast-dev.md` ergänzt den eigenständigen Begleit-Skill.
Claude Code unterstützt eigene Slash-Commands. In Codex die installierten Skills
mit `$dev` beziehungsweise `$fast-dev` aufrufen; `.codex/commands` ist eine
Vorlage für Umgebungen, die eigene Commands unterstützen.

## Installation in ChatGPT Codex oder Codex Desktop

Klone das Repository und lege den `dev/`-Ordner in deinen Codex-Skill-Pfad:

```bash
git clone https://github.com/MichaelGahnDESIGN/MGD_DEV_SKILL.git ~/.codex/skills/MGD-DEV-Skill
cp -R ~/.codex/skills/MGD-DEV-Skill/dev ~/.codex/skills/dev
cp -R ~/.codex/skills/MGD-DEV-Skill/fast-dev ~/.codex/skills/fast-dev
mkdir -p ~/.codex/commands
cp ~/.codex/skills/MGD-DEV-Skill/.codex/commands/*.md ~/.codex/commands/
```

Manche Installationen nutzen stattdessen einen allgemeinen Agenten-Skill-Ordner:

```bash
mkdir -p ~/.agents/skills
cp -R ~/.codex/skills/MGD-DEV-Skill/dev ~/.agents/skills/dev
cp -R ~/.codex/skills/MGD-DEV-Skill/fast-dev ~/.agents/skills/fast-dev
```

**Updates:** Da das Repository geklont wurde, kannst du später einfach updaten:

```bash
cd ~/.codex/skills/MGD-DEV-Skill && git pull --ff-only && cp -R dev ~/.codex/skills/dev && cp -R fast-dev ~/.codex/skills/fast-dev && mkdir -p ~/.codex/commands && cp .codex/commands/*.md ~/.codex/commands/
```

## Installation in Claude Code

Klone das Repository und lege den `dev/`-Ordner in deinen Claude-Skill-Pfad:

```bash
git clone https://github.com/MichaelGahnDESIGN/MGD_DEV_SKILL.git ~/.claude/skills/MGD-DEV-Skill
cp -R ~/.claude/skills/MGD-DEV-Skill/dev ~/.claude/skills/dev
cp -R ~/.claude/skills/MGD-DEV-Skill/fast-dev ~/.claude/skills/fast-dev
mkdir -p ~/.claude/commands
cp ~/.claude/skills/MGD-DEV-Skill/.claude/commands/*.md ~/.claude/commands/
```

Danach kann Claude Code den Skill über das Frontmatter in `dev/SKILL.md`
erkennen.

**Updates:**

```bash
cd ~/.claude/skills/MGD-DEV-Skill && git pull --ff-only && cp -R dev ~/.claude/skills/dev && cp -R fast-dev ~/.claude/skills/fast-dev && mkdir -p ~/.claude/commands && cp .claude/commands/*.md ~/.claude/commands/
```

## Nutzung mit anderen AI-Agenten

Du kannst den Skill auch mit anderen Agenten nutzen, wenn sie Markdown-Regeln
oder Skill-Dateien laden können.

Allgemein reicht meistens:

1. Den Ordner `dev/` in den Skill-, Rules- oder Instructions-Bereich des Agents
   kopieren.
2. Prüfen, ob der Agent das Frontmatter in `SKILL.md` erkennt.
3. Einen Trigger wie `/dev`, `dev`, `release workflow`, `project sync`,
   `backup cleanup` oder `deployment readiness` verwenden.
4. Mit einer ungefährlichen Aufgabe testen, ob der Agent den Skill wirklich
   nutzt.

Wenn ein Agent kein eigenes Skill-System hat, kannst du den Inhalt von
`dev/SKILL.md` auch als Projektregel oder wiederverwendbare Arbeitsanweisung
einsetzen.

## Gute erste Testaufgaben

Ich würde den Skill zuerst mit lesenden oder risikoarmen Aufgaben testen.

Beispiele:

```text
/dev prüfe dieses Projekt nur lesend und erstelle einen Zustandsbericht.
```

```text
Nutze den DEV-Skill, aber führe keine Deployments und keine Löschungen aus.
Prüfe nur Git, Tests und Dokumentation.
```

```text
Bereite einen Release-Check vor. Keine Live-Änderungen ohne Rückfrage.
```

```text
/dev prüfe die GitHub-Seite und die README im Browser mit Playwright,
aber ändere keine Einstellungen und lade keine privaten Dateien hoch.
```

```text
/dev-changelog führe die CHANGELOG.md für die aktuellen Änderungen.
Nutze Git-Diff und Commits als Quelle, aber schreibe keine Secrets,
internen Serverpfade oder personenbezogenen Daten hinein.
```

```text
/dev-fast mir geht bald das Kontextfenster aus. Zerlege die Aufgabe in
den kleinsten deploybaren Teilschritt, prüfe nur das Nötigste und geh
sofort live, statt am Ende alles auf einmal zu sammeln.
```

Ein gut arbeitender Agent sollte dabei zuerst Projektregeln und Dokumentation
lesen, dann Git- und Projektstände prüfen, Tests vorschlagen oder ausführen und
Risiken klar benennen. Er sollte nicht sofort deployen, löschen oder produktive
Systeme verändern.

Bei `/dev-changelog` sollte der Agent fokussiert bleiben: Er sucht oder erstellt
eine `CHANGELOG.md`, hält das bestehende Format ein und schreibt Änderungen so,
dass Menschen sie verstehen und spätere Tools sie zuverlässig auslesen können.
Gute Kategorien sind zum Beispiel `Neu`, `Geändert`, `Behoben`, `Sicherheit`,
`Technisch` und `Dokumentation`.

## Ablauf im Skill

Der Skill führt den Agenten durch neun Bereiche:

1. Projektkontext und Regeln laden.
2. Lokale, entfernte und veröffentlichte Stände vergleichen.
3. Git, GitHub und Branches einordnen.
4. Tests, Builds und allgemeine Smoke-Checks ausführen.
5. Browser- und Playwright-Smokes sicher prüfen.
6. Deployments auf Dev/Staging und Live nur abgesichert angehen.
7. Cleanup und Backup-Retention vorsichtig behandeln.
8. Projektwissen und Wissensdokumentation aktualisieren.
9. Einen kurzen, nachvollziehbaren Abschlussbericht schreiben.

Der Zusatzbefehl `/dev-changelog` nutzt denselben Sicherheitsrahmen, startet
aber nur den Changelog-Assistenten. Er ist sinnvoll, wenn du nach einer Änderung
oder vor einem Release die sichtbaren Änderungen dokumentieren möchtest, ohne
gleich den vollständigen Release-, Backup- oder Deployment-Ablauf zu starten.

Der Zusatzbefehl `/dev-fast` nutzt denselben Sicherheitsrahmen, ist aber auf
Geschwindigkeit statt Gründlichkeit getrimmt: kleinste deploybare Teilschritte,
minimale Prüfung, sofortiges Commit + Deploy je Schritt. Sinnvoll, wenn nur
noch wenig Kontextfenster oder Nutzungslimit übrig ist und trotzdem etwas
Fertiges live gehen soll — nutze stattdessen `/dev`, wenn genug Budget für
einen vollständig geprüften Release da ist.

Die Reihenfolge ist wichtig. Sie soll verhindern, dass ein Agent zu früh löscht,
deployed oder Git-Stände überschreibt.

## Browser- und Playwright-Smokes

Browser-Smokes sind ein eigener Teil des Skills, weil viele Probleme erst im
sichtbaren Produkt auffallen: kaputte Navigation, falsche README, nicht geladene
Assets, Login-Probleme, Konsolenfehler oder nicht erreichbare Admin-Bereiche.

Der Agent soll zuerst prüfen, ob es im Projekt bereits Playwright-, Cypress- oder
E2E-Tests gibt. Vorhandene Tests sind besser als neu erfundene Klickpfade.

Wenn ein manueller Browser-Smoke sinnvoller ist, soll der Agent sichtbare
Erfolgssignale prüfen:

- lädt die Startseite ohne sichtbaren Fehler?
- funktioniert die zentrale Navigation?
- sind Dashboard, Listenansicht oder Kernmodul erreichbar?
- zeigt ein Formular erwartete Validierung, ohne echte Daten abzusenden?
- wird die README oder eine Release-Seite korrekt angezeigt?
- gibt es relevante Konsolen- oder Netzwerkfehler?

Screenshots, Logs und Browser-Ausgaben dürfen keine personenbezogenen Daten,
Sessiondaten, Tokens, Zahlungsdaten oder internen Admin-Details enthalten.
Produktive Zahlungen, Löschungen, E-Mail-Versandaktionen, Rechteänderungen oder
andere externe Nebenwirkungen brauchen eine klare Freigabe.

## Anpassung an eigene Projekte

Der Skill selbst soll allgemein bleiben. Projektspezifische Details gehören in
das jeweilige Projekt.

Gute Orte dafür sind zum Beispiel:

- `AGENTS.md`
- `CLAUDE.md`
- `GEMINI.md`
- `README.md`
- `docs/`
- Deployment-Runbooks
- Sicherheits- und Backup-Dokumentation

So kann derselbe DEV-Skill in unterschiedlichen Projekten funktionieren, während
jedes Projekt seine eigenen Pfade, Testbefehle, Server, Risiken und Freigaben
sauber dokumentiert.

## Weitere Dokumentation

Im [Wiki](https://github.com/MichaelGahnDESIGN/MGD_DEV_SKILL/wiki) findest du
zusätzliche Erklärungen und konkrete Workflows, zum Beispiel für
Backup-Verwaltung, Speicherplatz sparen, Release-Checks, Browser-Smokes und
Changelog-Pflege.

## Verwandte Projekte Von Michael Gahn DESIGN

Der DEV-Skill gehört zu einer kleinen Werkzeugfamilie für KI-gestützte
Projektarbeit. Die vollständige Liste mit Beschreibung und Zusammenspiel
steht weiter unten im Abschnitt „Verwandte MGD Projekte".

## Beiträge und Forks

Wenn du den Skill anpasst oder forkst, achte bitte darauf, dass er
projektneutral bleibt.

Bitte vermeide:

- feste Projektnamen;
- private Servernamen oder interne Pfade;
- echte Tokens, Zugangsdaten oder interne URLs;
- projektspezifische Testbefehle als allgemeine Pflicht;
- harte Löschbefehle;
- Live-Deployments ohne Backup- und Rückfalllogik.

Gute Erweiterungen sind willkommen, zum Beispiel:

- klarere Sicherheitsregeln;
- bessere Hinweise für verschiedene Tech-Stacks;
- zusätzliche vorsichtige Prüfschritte;
- bessere Abschlussberichte;
- kompatible Metadaten für weitere Agenten;
- Übersetzungen, solange die Sicherheitslogik erhalten bleibt.

## Datenschutz und sensible Daten

Dieser Skill ist für reale Projekte gedacht. Dadurch kann er in Umgebungen
auftauchen, in denen personenbezogene Daten, Zahlungsdaten, Authentifizierung,
Uploads, Logs oder Admin-Funktionen eine Rolle spielen.

Der Skill soll Agenten dazu bringen, solche Daten nicht unnötig zu lesen, nicht
in Ausgaben zu kopieren und nicht in Git oder externe Tools zu schreiben.

Trotzdem gilt: Wer diesen Skill nutzt, bleibt für die eigene Umgebung
verantwortlich. Besonders bei Kundendaten, Zahlungsdaten, medizinischen Daten,
rechtlich relevanten Logs oder Produktivdatenbanken sollten zusätzliche
Schutzmaßnahmen und menschliche Freigaben Pflicht sein.

## 🔄 Skills und ECC aktuell halten

`/skill-update` aus [MGD Todo](https://github.com/MichaelGahnDESIGN/MGD_Todo_SKILL) prüft globale Skill-Ordner und ausdrücklich ausgewählte Projekte. Er erkennt identische oder abweichende Kopien und schützt lokale Anpassungen sowie festgelegte Projektversionen. Unveränderte registrierte Kopien lassen sich mit Sicherung aktualisieren. Git-Checkouts und native Plugins wie ECC bleiben bei ihrem eigenen Updateverfahren.

ECC Core ergänzt Planung, Tests, Fehlersuche und Security-Review. Vor Einrichtung und Updates Agent, Scope und vorhandenen Manager prüfen; keine native Plugin-Installation mit einer vollständigen manuellen Kopie überlagern. Laufende Sitzungen können alte Anweisungen behalten. Ein normaler Webchat ohne lokalen Zugriff kann Deinen Rechner nicht durchsuchen.

[Anleitung, Konfiguration, Dublettenprüfung und ECC-Updates](https://github.com/MichaelGahnDESIGN/MGD_Todo_SKILL/blob/main/docs/skill-update.md)

<!-- MGD-RELATED:START -->
## Skill-Empfehlungen

Passt gut dazu:

| Skill | Befehl | Wofür |
|---|---|---|
| [MGD_Todo_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Todo_SKILL) | `/todo` | Aufgabenliste in einer HTML-Datei, dazu /board, /wissen, /fragenkatalog, /prozesse |
| [MGD_Backup_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Backup_SKILL) | `/backup` | Backups lokal, NAS und Cloud mit Prüfsummen |
| [MGD_ProjectClean_SKILL](https://github.com/MichaelGahnDESIGN/MGD_ProjectClean_SKILL) | `/projectclean` | Abschluss und Aufräumen: Version, Tests, Commit, Doku, Backup |
| [MGD_Autopilot_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Autopilot_SKILL) | `/autopilot` | Projektziele sicher unbeaufsichtigt abarbeiten |

## Verwandte MGD Projekte

<details><summary>Alle MGD-Skills und Werkzeuge anzeigen</summary>

| Projekt | Befehl | Wofür |
|---|---|---|
| [MGD_Todo_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Todo_SKILL) | `/todo` | Aufgabenliste in einer HTML-Datei, dazu /board, /wissen, /fragenkatalog, /prozesse |
| [MGD_Autopilot_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Autopilot_SKILL) | `/autopilot` | Projektziele sicher unbeaufsichtigt abarbeiten |
| [MGD_Backup_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Backup_SKILL) | `/backup` | Backups lokal, NAS und Cloud mit Prüfsummen |
| [MGD_AI-Thread](https://github.com/MichaelGahnDESIGN/MGD_AI-Thread) | `/thread` | Ehrliche Übergabe, bevor das Kontextfenster voll ist |
| [MGD_ProjectClean_SKILL](https://github.com/MichaelGahnDESIGN/MGD_ProjectClean_SKILL) | `/projectclean` | Abschluss und Aufräumen: Version, Tests, Commit, Doku, Backup |
| [MGD_Living-Documentation](https://github.com/MichaelGahnDESIGN/MGD_Living-Documentation) | `/doku` | Lebendige Dokumentation: keine Entscheidung geht verloren |
| [MGD_BugReport_SKILL](https://github.com/MichaelGahnDESIGN/MGD_BugReport_SKILL) | `/bugreport` | Handbuch für Bug-Reports, Feedback und QA in Apps |
| [MGD_AI-PlayTest_SKILL](https://github.com/MichaelGahnDESIGN/MGD_AI-PlayTest_SKILL) | `/playtest` | Test aus Nutzerperspektive für KI-gebaute Funktionen |
| [MGD_AI-Testaccount_SKILL](https://github.com/MichaelGahnDESIGN/MGD_AI-Testaccount_SKILL) | `/testaccount` | Testkonten per Plus-Adresse mit klaren Sicherheitsregeln |
| [MGD_Software-Updater_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Software-Updater_SKILL) | `/software-updater` | Update-Systeme planen und umsetzen |
| [MGD_Divi5-Dev_SKILL](https://github.com/MichaelGahnDESIGN/MGD_Divi5-Dev_SKILL) | `/divi` | WordPress und Divi 5: Animationen, Plugins, Child-Themes |
| [MGD_JTL-OPC_SKILL](https://github.com/MichaelGahnDESIGN/MGD_JTL-OPC_SKILL) | `/jtl-opc` | JTL-Shop-5-Seiten im OnPage Composer automatisch befüllen |
| [MGD-SEO](https://github.com/MichaelGahnDESIGN/MGD-SEO) | `/seo` | SEO-Skill mit lokalem Prüfkern |
| [MGD-Motion-Graphics-Video-Skill](https://github.com/MichaelGahnDESIGN/MGD-Motion-Graphics-Video-Skill) | `/mgd-video` | Reels, YouTube, Werbefilme und Animationen |
| [MGD-Foundry-VTT_Skill](https://github.com/MichaelGahnDESIGN/MGD-Foundry-VTT_Skill) | `/vttl-notizbuch` | Foundry VTT und D&D-Notizbücher |
| [MGD_AI-Basic-Projektordner_TOOL](https://github.com/MichaelGahnDESIGN/MGD_AI-Basic-Projektordner_TOOL) | `Vorlage` | Projektordner für ChatGPT Codex, Cowork und Claude Code |
| [MGD_Docker_Projektbuilder](https://github.com/MichaelGahnDESIGN/MGD_Docker_Projektbuilder) | `Generator` | Docker-Plattform-Gerüste aus sechs Fragen |
| [MGD_Claude-Codex_MCP](https://github.com/MichaelGahnDESIGN/MGD_Claude-Codex_MCP) | `MCP` | Lokales MCP für Aufgaben, Chat und Übergaben zwischen KI-Agenten |

</details>

Mit `/skill-update` (im Todo-Skill) prüfst du globale und projektbezogene Installationen und aktualisierst unveränderte registrierte Kopien mit Sicherung. Git-Checkouts und Plugins behalten ihren eigenen Updateweg.
<!-- MGD-RELATED:END -->

## Lizenz

Dieses Projekt steht unter der MIT-Lizenz.

Du kannst den Skill frei nutzen, kopieren, verändern und weitergeben, auch in
kommerziellen Projekten. Bitte lass dabei den Copyright- und Lizenzhinweis
erhalten.

Der vollständige Lizenztext steht in [`LICENSE`](LICENSE).

## 🔒 Lokal-only — Playtests, Backups & sensible Daten

Diese Daten dürfen **niemals** die lokale Maschine verlassen — weder nach GitHub noch nach Live/Deploy:

- **Playtests:** Play-Test-Branches (`PlayTest*`) und -Artefakte (`PlayTest/`, Protokolle, Screenshots) bleiben lokal.
- **Backups:** DB-Dumps, `*.sql`, `*.sql.gz`, `BACKUPS/` bleiben lokal — nie nach GitHub, nie in den Webroot/Live.
- **Sensible Daten:** `.env*` (außer `.env.example`), Tokens, API-Keys, Passwörter, `*.pem`, `*.key`, Zugangsdaten — niemals committen/pushen/deployen.
- **Push-Disziplin:** Nur den Hauptbranch (`main`) pushen, **niemals** `git push --all`/`--mirror`. `PlayTest*`-Branches werden nie gepusht.

Alle genannten Muster gehören in `.gitignore`. Technische Absicherung: der Pre-Push-Hook aus dem [MGD_DEV_SKILL](https://github.com/MichaelGahnDESIGN/MGD_DEV_SKILL) (`dev/hooks/pre-push`) blockiert solche Pushes hart — empfohlen, am besten global via `git config --global core.hooksPath ~/.git-hooks`.

---

## Impressum

Angaben gemäß § 5 DDG — Siehe [`IMPRESSUM.md`](IMPRESSUM.md).

<!-- MGD-USAGE-SUPPORT:START -->
> [!CAUTION]
> **Nutzung auf eigene Gefahr**
>
> Die Nutzung dieses Projekts erfolgt auf eigene Verantwortung. Prüfe Funktionen, Anleitungen und Ergebnisse für deinen konkreten Einsatzzweck und sichere betroffene Daten vor Änderungen. Tests und Beispiele können nicht alle Systemumgebungen und Anwendungsfälle abdecken.

> [!TIP]
> **Support durch Michael Gahn DESIGN**
>
> Unterstützung bei Einrichtung, individuellen Anpassungen und Fehleranalyse erhältst du bei [Michael Gahn DESIGN](https://michael-gahn.de/kontakt/) oder per E-Mail an [Anfrage@Michael-Gahn.de](mailto:Anfrage@Michael-Gahn.de). Der Support kann kostenpflichtig sein; Umfang und Kosten werden vorab abgestimmt.
<!-- MGD-USAGE-SUPPORT:END -->

<!-- MGD-LEGAL -->
---

## Lizenz

Dieses Projekt steht unter der [MIT-Lizenz](https://opensource.org/license/mit). Den vollständigen Text enthält die Datei [LICENSE](LICENSE).

## Impressum

**Angaben gemäß § 5 DDG (Digitale-Dienste-Gesetz)**

Michael Gahn DESIGN  
Michael Gahn  
Dr.-Theodor-Brugsch Str. 12  
08529 Plauen  
Sachsen  
Deutschland

Tel.: +49 (0) 151 59156639  
E-Mail: Anfrage@Michael-Gahn.de

Umsatzsteuer-Identifikationsnummer gemäß § 27 a Umsatzsteuergesetz:  
Steuernummer: 223/222/02451  
Ust-ID: DE288143343

Wir sind zur Teilnahme an einem Streitbeilegungsverfahren vor einer Verbraucherschlichtungsstelle weder verpflichtet noch bereit.

**Redaktionell verantwortlich:**

Michael Gahn DESIGN  
Michael Gahn  
Dr.-Theodor-Brugsch Str. 12  
08529 Plauen  
Sachsen  
Deutschland

Tel.: +49 (0) 151 59156639  
E-Mail: Anfrage@Michael-Gahn.de
<!-- /MGD-LEGAL -->

## Superpowers und Hallmark nutzen

`/dev` und `/fast-dev` können zwei fremde Skills als Hilfe nutzen. Beide sind
**freiwillig**. Ohne sie läuft alles wie bisher.

**1. Superpowers** ([obra/superpowers](https://github.com/obra/superpowers))
ist eine Arbeitsweise für den KI-Agenten: erst planen, Fehler wirklich
untersuchen, Tests schreiben, Ergebnis prüfen lassen. Wichtigste Regel:
**Erst beweisen, dann „fertig“ sagen.**

- Installieren in Claude Code: `/plugin install superpowers@claude-plugins-official`
- Der Agent nutzt es an festen Stellen (Planung, Fehlersuche, Tests, Review, Abschluss).
- Bei kleinen Änderungen (ein Tippfehler) bleibt es bei der Kurz-Prüfung.

**2. Hallmark** ([Nutlope/hallmark](https://github.com/Nutlope/hallmark))
gestaltet **neue** Webseiten so, dass sie nicht nach KI aussehen, und prüft
das Ergebnis mit einem Linter (Prüfprogramm).

- Installieren: `npx skills add nutlope/hallmark -g` (braucht Node 18 oder neuer)
- Der Agent ruft es nur bei **neuen** Seiten auf: `/hallmark <Beschreibung>`
- Bestehende Seiten, Themes oder ein vorhandenes `design.md` fasst er **nicht**
  von sich aus an. Nur wenn du ausdrücklich `/hallmark redesign <Pfad>` sagst.

**Eigener Befehl: `/mgd-design-check`** (Skill-Ordner `mgd-design-check`)

- `/mgd-design-check <Pfad oder URL>`: prüft ein Design und schreibt einen Bericht. Ändert nichts.
- `/mgd-design-check neu <Beschreibung>`: baut eine neue Seite mit Hallmark.
- `/mgd-design-check polish <Pfad>`: behebt nur die gefundenen KI-Merkmale.
- Fehlt `puppeteer-core` (das Prüfprogramm für den Browser), installiert der Befehl es von selbst: `npm i -g puppeteer-core`. Chrome muss auf dem Rechner sein.
- Fehlt Hallmark, fragt der Befehl vorher nach.
- Installation: den Ordner `mgd-design-check` zusätzlich zu `dev` und `fast-dev` in das Skills-Verzeichnis kopieren.

**Sicherheit:** Der Agent installiert nichts ungefragt (außer `puppeteer-core` für `/mgd-design-check`). Die Sicherheitsregeln
von `/dev` (Backups, Lokal-only, keine Secrets) gelten immer zuerst, auch wenn
Superpowers oder Hallmark etwas anderes vorschlagen.

## Schnell umsetzen mit `/fast-dev` · ab v1.4.0

Der zusätzliche [Fast-dev-Skill](fast-dev/SKILL.md) arbeitet ein kurzes Playbook
in kleinen nutzbaren Schritten ab: gezielt lesen, vorhandene Bausteine nutzen,
betroffene Funktion prüfen, kontrolliert deployen und direkt weiterarbeiten.
Keine vollständigen Testschleifen ohne Anlass; Sicherheitsgrenzen bleiben erhalten.

Installation: Den Ordner `fast-dev` zusätzlich zum Ordner `dev` in das Skills-Verzeichnis
des verwendeten Agenten kopieren. Codex: `$fast-dev`, Claude Code: `/fast-dev`.
`/dev-fast` ist der kompatible Alias desselben schnellen Ablaufs.


## Release-Versionen veröffentlichen · ab v1.4.0

`/dev` schließt einen beauftragten Release jetzt mit konsistenter Version,
Changelog, geprüftem Paket, neuem Tag und tatsächlichem GitHub-Release ab.
Der Agent prüft die Zuordnung zum freigegebenen Commit und lädt das Paket zur
Prüfsummenkontrolle erneut herunter. README und Wiki werden mitgepflegt.
Reine Release-Vorbereitung veröffentlicht nichts; ein Website-Deployment bleibt
an den eigenen Auftrag und Rückfallweg gebunden. Das gilt auch bei `/fast-dev`.

- [Release-Ablauf im Skill](dev/SKILL.md#6-release-version-und-github-release-erstellen)
- [Fast-dev im Wiki](https://github.com/MichaelGahnDESIGN/MGD_DEV_SKILL/wiki/Workflow-Fast-Dev)
- [Release-Erstellung im Wiki](https://github.com/MichaelGahnDESIGN/MGD_DEV_SKILL/wiki/Workflow-Release-Erstellen)
- [Release v1.4.0](https://github.com/MichaelGahnDESIGN/MGD_DEV_SKILL/releases/tag/v1.4.0)

Das Release-ZIP enthält `dev/`, `fast-dev/`, die Befehlsvorlagen und Lizenzen.
Installation in einem leeren Ziel durchführen; vorhandene lokale Anpassungen
vor einem manuellen Update sichern. Gleichnamige Fast-dev-Kopien aus mehreren
MGD-Repositories nur einmal als `fast-dev` installieren.
