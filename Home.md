# Dokumentation – Local AI Developer Agent

Einstieg in die Dokumentation. Stand: Meilenstein M10 (Version 0.10.0).

Der Local AI Developer Agent ist ein lokaler Entwicklungsagent mit fünf Rollen (Planner, Coder, Tester, Debugger,
Reviewer). Die Modelle laufen über Ollama oder Edge0 auf deinem Rechner oder im LAN. **Jeder** Werkzeugaufruf braucht deine
ausdrückliche Freigabe, ausgeführt wird nur in einer Offline-VM ohne Netzwerkkarte.

## Wo anfangen?

| Du willst … | Lies |
|---|---|
| verstehen, was das System macht und wie es aufgebaut ist | [Architektur](Architektur) |
| es aus den fertigen Paketen installieren (MSI, MSIX, .deb) | [Installation](Installation) |
| es auf einem Windows-PC einrichten | [Inbetriebnahme auf einem neuen Rechner](Inbetriebnahme-Windows) | (aus dem Repository)
| es auf einem Linux-Host einrichten | [Prüfanleitung M10, Abschnitt 0](Pruefung-M10#0-einrichtung) |
| damit arbeiten (Chat, Freigaben, Übernahme, Not-Aus) | [Bedienung](Bedienung) |
| eine Einstellung nachschlagen | [Konfiguration](Konfiguration) |
| Edge0 statt (oder neben) Ollama nutzen – Installation ohne Internetzugang | [Edge0](Edge0) |
| wissen, welche Werkzeuge die Agenten haben und was sie dürfen | [Werkzeuge und Rechte](Werkzeuge-und-Rechte) |
| Toolchains (Compiler, Testframeworks) für die VM anlegen | [Toolchains](Toolchains) |
| Protokolle, Sicherung, Störungen | [Betrieb](Betrieb) |
| am Code mitarbeiten | [Entwicklung](Entwicklung) |
| einen Begriff nachschlagen | [Glossar](Glossar) |

## Übersicht aller Dokumente

### Grundlagen

- [Projektspezifikation](Projektspezifikation) – verbindliche Anforderungen (R01–R18),
  Sicherheitsinvarianten, Prüffälle SEC-01–24, Abnahmekriterien AC01–17, Runbook. Ältere Fassung im
  [Archiv](Archiv-Projektspezifikation-v1.0).
- [Umsetzungsplan](Umsetzungsplan) – Entscheidungen D1–D13, Meilensteine M1–M10 mit dem jeweils umgesetzten Stand,
  Risiken.
- [Anforderungen → Tests](Anforderungen-und-Tests) – welcher automatische Test welche
  Sicherheitsanforderung belegt.

### Handbuch

- [Architektur](Architektur) – Komponenten, Prozesse, Vertrauensgrenzen, Datenflüsse.
- [Bedienung](Bedienung) – Arbeitsablauf aus Sicht des Nutzers.
- [Konfiguration](Konfiguration) – `config/localai.json`, `config/models.json`, Projektdateien.
- [Werkzeuge und Rechte](Werkzeuge-und-Rechte) – Toolkatalog, Ordnerrechte, Sammelfreigaben, Agentenaktionen.
- [Betrieb](Betrieb) – Datenordner, Protokolle, Sicherung, Audit-Prüfung, Fehlerbilder.
- [Entwicklung](Entwicklung) – Repository, Bauen, Testen, Codegenerierung, Pipe-Protokoll, Erweitern.
- [Glossar](Glossar)

### Einrichtung

- [Installation aus den Paketen](Installation) – MSI, MSIX, Debian-Paket, eigene Konfiguration, Pakete bauen
- [Inbetriebnahme auf einem neuen Rechner (Windows)](Inbetriebnahme-Windows)
- [Edge0 als Modellserver](Edge0) – bauen, Modell holen, Firewall-Sperre, offline starten, in LocalAI eintragen
- [Toolchains für die Sandbox-VM](Toolchains)

### Prüfanleitungen je Meilenstein

Jede Prüfanleitung beschreibt, was der Meilenstein neu bringt, wie man ihn auf echter Hardware prüft und welche
Ergebnisse erwartet werden. Für die Einrichtung eines Teilbereichs sind sie weiterhin die genaueste Quelle.

| Meilenstein | Inhalt | Anleitung |
|---|---|---|
| M1 | Freigabe-Kern: Verträge, Approval Broker, Audit, Freigabe-Oberfläche | [pruefung-M1.md](Pruefung-M1) |
| M2a | Projektordner mit Rechten, Snapshot, Sandbox-Worker (dev-local) | [pruefung-M2a.md](Pruefung-M2a) |
| M2b | Offline-Hyper-V-VM: Aufbau, Copy-VMFile, Transfer-VHDX | [pruefung-M2b.md](Pruefung-M2b) |
| M2c | Toolchain-System (Registrierung, Installation beim VM-Aufbau) | [pruefung-M2c.md](Pruefung-M2c) |
| M3 | Orchestrator, Model Gateway, Kalibrierung, fünf Rollen, Live-Aktivität | [pruefung-M3.md](Pruefung-M3) |
| M4 | Patch.Apply, Build/Test in der VM, Repo.Index | [pruefung-M4.md](Pruefung-M4) |
| M5 | C++, PowerShell, Batch, HDevelop | [pruefung-M5.md](Pruefung-M5) |
| M6 | Web.Fetch mit Content Gate, Übernahme, Not-Aus, Fortsetzen | [pruefung-M6.md](Pruefung-M6) |
| M7 | Abnahme: Versionsmanifest, Audit-Prüfung, Diagnose, Sicherung, Abnahmebericht | `scripts/abnahme.ps1` (siehe [Betrieb](Betrieb#abnahmebericht)) |
| M8 | Linux-Gast (Debian 13), mehrere VMs, Start bei Bedarf | [pruefung-M8.md](Pruefung-M8) |
| M9 | Eigenes Betriebssystem in QEMU booten und debuggen | [pruefung-M9.md](Pruefung-M9) |
| M10 | Linux-Host mit QEMU und Avalonia-Oberfläche | [pruefung-M10.md](Pruefung-M10) |
| Erweiterung | Prüfprogramme der Testumgebung erstellen und simulieren (Toolchain `testumgebung`) | [testumgebung.md](https://github.com/bugtesterdani/LocalAI-Developer-Agent/blob/main/docs/testumgebung.md) |

## Sprache und Konventionen der Dokumentation

- Dokumentation und Oberfläche sind Deutsch, die Prompts der Agenten Englisch (R16).
- Pfade sind relativ zur Repository-Wurzel angegeben. Windows-Pfade mit `\`, Linux-Pfade mit `/`.
- „Datenordner“ meint den Datenordner des Brokers: `%LOCALAPPDATA%\LocalAi\broker` unter Windows,
  `~/.local/share/LocalAi/broker` unter Linux.
