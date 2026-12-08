# Roboterbasierte CNC-Maschinenbeschickungszelle

**Siemens S7-1500 · TIA Portal V21 · WinCC Unified · SCL · S7-PLCSIM**

[![Read in English](https://img.shields.io/badge/%F0%9F%87%AC%F0%9F%87%A7-English-1f6feb?style=for-the-badge)](README.md)

[![Version](https://img.shields.io/badge/Version-v1.2.0%20Kandidat-blue)](RELEASE_NOTES_v1.2.md) ![Umfang](https://img.shields.io/badge/Umfang-Softwaresimulation-informational) ![Hardware](https://img.shields.io/badge/Reale%20Anlage-nicht%20getestet-lightgrey)

Eine **softwarebasierte Simulation einer roboterunterstützten CNC-Maschinenbeschickungszelle** mit einer Siemens S7-1500 und vier Bedienbildern in WinCC Unified. Eine übergeordnete, zustandsbasierte Ablaufsteuerung koordiniert das virtuelle Be- und Entladen sowie die simulierte CNC-Bearbeitung. Sie erfasst Produktionszahlen und unterstützt das kontrollierte Anhalten, gezielte Fehlereinbringung und die vom Bediener ausgelöste Fehlerbehebung.

> **Technischer Geltungsbereich:** Roboter und CNC-Maschine werden durch Simulations-Funktionsbausteine nachgebildet. Das Repository dokumentiert SPS-/HMI-Entwicklung und funktionale Tests in einer Softwareumgebung. Es stellt **weder eine sicherheitsgerichtete Steuerung noch eine in Betrieb genommene Industrieanlage** dar. Eine formale FAT/SAT-Prüfung sowie die Validierung an realer Roboter- oder CNC-Hardware wurden nicht durchgeführt.

## HMI — vier implementierte Bedienbilder

| Produktionsübersicht | Automatische Produktion |
|:---:|:---:|
| [![Produktionsübersicht](assets/v1.2/hmi/hmi-01-production-overview.webp)](assets/v1.2/hmi/hmi-01-production-overview.webp) | [![Automatische Produktion](assets/v1.2/hmi/hmi-02-automatic-production.webp)](assets/v1.2/hmi/hmi-02-automatic-production.webp) |
| Bereit / Beschäftigt / Störung, Gesamtzähler, manueller Start und Fehlerquittierung | Betriebsart, Sollstückzahl, Chargenzähler und kontrolliertes Anhalten |

| Roboterüberwachung | CNC-Diagnose |
|:---:|:---:|
| [![Roboterüberwachung](assets/v1.2/hmi/hmi-03-robot-monitoring.webp)](assets/v1.2/hmi/hmi-03-robot-monitoring.webp) | [![CNC-Diagnose](assets/v1.2/hmi/hmi-04-cnc-diagnostics.webp)](assets/v1.2/hmi/hmi-04-cnc-diagnostics.webp) |
| Zustands- und Auftragsrückmeldungen, Handshake- und Störungsanzeigen | Maschinenstatus, numerische Fehlercodes und Bearbeitungsabschluss |

Weiterführend: [HMI-Dokumentation](hmi/README.md) und [vollständiger Bildnachweis mit 21 Screenshots](assets/v1.2/README.md) (jeweils englischsprachige Detaildokumentation).

## Nachgewiesene Simulationsfunktionen

- **Übergeordnete Ablaufsteuerung:** `FB_CellController` koordiniert das simulierte Be- und Entladen sowie die CNC-Bearbeitung über getrennte Schnittstellen- und Simulationsbausteine.
- **Automatische Chargenfertigung:** Betriebsartenwahl, konfigurierbare Soll-Gutstückzahl, Gesamt- und Chargenzähler sowie die Rückmeldung `TargetReached`.
- **Kontrollierter Produktionsstopp:** `StopAfterCycle` lässt den aktuell simulierten Zyklus abschließen und verhindert die automatische Einleitung des nächsten Zyklus. Über `Clear Stop` wird die Stoppanforderung zurückgesetzt.
- **Fehlerbehandlung:** Eine gezielte CNC-Bearbeitungsstörung mit Fehlercode **106** wird als Zellfehler **402** weitergemeldet. Die automatische Produktion stoppt; anschließend ist eine durch den Bediener eingeleitete Rücksetzung bzw. Wiederherstellung möglich.
- **Bedienoberfläche:** Vier WinCC-Unified-Bilder mit SPS-gekoppelten numerischen Diagnosewerten, Zustandsanzeigen und Bedienbefehlen. Der Farbwechsel der Schaltfläche „START CYCLE“ in Abhängigkeit von `Busy` wurde im Runtime-Test nachgewiesen.

## Systemarchitektur

```mermaid
flowchart TB
  HMI["WinCC Unified PC Runtime<br/>Vier Bedienbilder"] <-->|"SPS-Variablen"| CELL["S7-1500 / FB_CellController<br/>Chargen, Zustände, Störungen"]
  CELL <--> RI["FB_RobotInterface"]
  RI <--> ROB["FB_RobotSimulator"]
  CELL <--> CI["FB_CNCController"]
  CI <--> CNC["FB_CNCSimulator"]
  SIM["DB_SimControl<br/>Fehlereinbringung nur für Tests"] --> CNC
```

**Grenze der Simulation:** Roboterbewegungen und CNC-Prozess werden ausschließlich softwareseitig modelliert. `DB_CNCIO.Command.RobotClear` ist eine **manuell gesetzte Freigabebedingung für die Simulation** und **keine sicherheitsgerichtete Freigabe oder Verriegelung**. Weitere Informationen: [Systemarchitektur](docs/architecture/V1_2_ARCHITECTURE.md) und [Steuerungs- und Signaldokumentation](docs/architecture/CONTROL_AND_SIGNALS.md).

## Verifizierte Funktionstests — 8. Dezember 2026

| Testfall | Beobachtetes Ergebnis | Nachweis |
|---|---|---|
| Neuer Automatikauftrag mit Sollmenge 3 | Gesamt-Gutstückzahl **3 → 6**, Chargenzähler **0 → 3**; Sollmenge erreicht, Automatik stoppt | [Beobachtungstabelle](assets/v1.2/validation/batch-target-complete.png) |
| Stop After Cycle bei Sollmenge 10 | Ein weiteres Teil fertiggestellt; Gesamtzähler **6 → 7**, Charge **1/10**; Stopp unterhalb der Sollmenge | [Testergebnis](assets/v1.2/validation/stop-after-cycle-result.png) |
| Simulierter CNC-Fehler | CNC-Fehlercode **106**, Zellfehler **402**, übergeordneter Zustand **900** | [CNC-Diagnose](assets/v1.2/validation/fault-cnc-diagnostics.webp) |
| Fehlerquittierung und Wiederherstellung | Fehlerzustände und -codes zurückgesetzt; Zelle wieder bereit; Gutstückzahl unverändert, Ausschusszähler **1** | [Wiederherstellung](assets/v1.2/validation/fault-reset-recovery-watch-table.png) |
| Einzelner manueller Zyklus | Gutstückzahl **7 → 8**; Start-Schaltfläche **blau → grün → blau**; Zelle wieder bereit | [Während des Zyklus](assets/v1.2/validation/manual-cycle-running-start-green.webp) · [Nach Abschluss](assets/v1.2/validation/manual-cycle-finished-overview.webp) |

Die SPS-/HMI-Kompilierung und die Live-Kommunikation über Variablen wurden in der lokalen Simulationsumgebung beobachtet. Die Ergebnisse sind **dokumentierte Funktionsbeobachtungen**, keine instrumentierte Zeitmessung, Sicherheitsvalidierung oder unabhängig durchgeführte Abnahme. Siehe [vollständige Testmatrix](docs/validation/V1_2_VALIDATION.md) und [Nachweis- und Freigabecheckliste](docs/validation/V1_2_EVIDENCE_AND_RELEASE.md).

## Eingesetzte Technologien

| Bereich | Werkzeuge und Komponenten |
|---|---|
| SPS-Steuerung | Siemens S7-1500, CPU 1516-3 PN/DP, SCL, TIA Portal V21 Update 1 |
| Lokale SPS-Simulation | Standard-S7-PLCSIM V21 |
| Visualisierung | WinCC Unified PC Engineering/Runtime V21 Update 1 |
| Virtuelle Anlage | SPS-Funktionsbausteine für Roboter- und CNC-Simulation, keine realen Maschinen |
| Verifikation | Beobachtungstabelle `WT_HMI_Test`, HMI Runtime, softwarebasierte Fehlereinbringung |

Frühere Entwicklungstests für v1.1 wurden mit **S7-PLCSIM Advanced V8 Update 1** durchgeführt. Diese Testumgebung ist von der lokalen Standard-S7-PLCSIM-V21-Umgebung für v1.2 zu unterscheiden.

## Repository-Struktur und Herkunft der Artefakte

| Verzeichnis | Inhalt |
|---|---|
| [`hmi/`](hmi/README.md) | Beschreibung der Bedienbilder |
| [`plc/`](plc/README.md) | SPS-Bausteine sowie versionsbezogene Quelltext- und Referenzstände |
| [`assets/v1.2/`](assets/v1.2/README.md) | Vier HMI-Screenshots, 17 Test-/Konfigurationsnachweise, SHA-256-Prüfsummenliste |
| [`docs/architecture/`](docs/architecture/README.md) | Systemarchitektur und Signalzuständigkeiten |
| [`docs/validation/`](docs/validation/README.md) | v1.2-Testergebnisse, Nachweise und Grenzen |
| [`docs/setup/`](docs/setup/README.md) | Anforderungen und Anleitung zum Nachstellen der Simulation |
| [`docs/releases/`](docs/releases/README.md) | Versionshistorie und Prüfung des Projektarchivs |
| [`tia-archive/`](tia-archive/README.md) | Umgang mit dem privaten Siemens-Projektarchiv |

**Quelltextnachweis:** In `plc/baseline_v1.0/` befindet sich der veröffentlichte externe SCL-Quelltextstand von v1.0. Unter `plc/exported/PLC_CNC_Cell_v1.1_Complete_Source_Export.scl` liegt ein kombinierter SCL-Export der v1.1-Entwicklung vor. **Es ist nicht nachgewiesen, dass dieser Export dem in v1.2 getesteten SPS-Programm vollständig entspricht.** Ein eigenständiger, maßgeblicher v1.2-Export wurde bislang nicht erstellt. Das bereitgestellte finale Projektarchiv `.zap21` hat die Offline-ZIP-Strukturprüfung bestanden, wurde jedoch **nicht unabhängig in TIA Portal wiederhergestellt und kompiliert**. Siehe [Archivprüfung](docs/releases/V1_2_ARCHIVE_AUDIT.md).

## Simulation nachstellen und prüfen

Die [Anleitung zur v1.2-Simulation](docs/setup/REPRODUCE_V1_2.md) enthält Voraussetzungen und einen begrenzten, bestmöglichen Ablauf für eine erneute lokale Prüfung. Eine Wiederherstellung in einer frischen Umgebung wurde **noch nicht unabhängig nachgewiesen**. Vor jeglicher Verwendung außerhalb dieser virtuellen Zelle sind unter anderem Schutzfunktionen, Schnittstellen, Inbetriebnahmebedingungen, Lizenzfragen und maschinenspezifische Sicherheitsanforderungen separat zu bewerten.

## Versionshistorie

- **v1.0.0:** Veröffentlichter Ausgangsstand der virtuellen Roboter-/CNC-Zelle — [GitHub-Release](https://github.com/Prathap20/siemens-s7-1500-robotic-cnc-cell/releases/tag/v1.0.0).
- **v1.1:** Entwicklungsstand mit automatischer Chargenfertigung und zwei HMI-Bildern; ältere Nachweise und Quelltexte bleiben erhalten.
- **v1.2.0 (Release-Kandidat):** Vier HMI-Bilder und lokale funktionale Softwaresimulation; Versionskennzeichnung vor der endgültigen Veröffentlichung.

[Changelog](CHANGELOG.md) · [Versionshinweise v1.2](RELEASE_NOTES_v1.2.md) · [Dokumentationsübersicht](docs/README.md) · [Roadmap](docs/ROADMAP.md)

*Siemens-Markenbezeichnungen werden ausschließlich zur Identifikation der verwendeten Werkzeuge genannt. Eine Unterstützung oder Freigabe durch Siemens wird nicht behauptet.*
