# Roboterbasierte CNC-Maschinenbeschickungszelle

**Siemens S7-1500 · TIA Portal V21 · WinCC Unified · SCL · S7-PLCSIM**

[![Read in English](https://img.shields.io/badge/%F0%9F%87%AC%F0%9F%87%A7-English-1f6feb?style=for-the-badge)](README.md)

[![Version](https://img.shields.io/badge/Version-v1.2.0-blue)](RELEASE_NOTES_v1.2.md) ![Umfang](https://img.shields.io/badge/Umfang-Softwaresimulation-informational) ![Hardware](https://img.shields.io/badge/Reale%20Anlage-nicht%20getestet-lightgrey)

Eine **softwarebasierte Simulation einer roboterunterstützten CNC-Maschinenbeschickungszelle** mit einer Siemens S7-1500 und vier Bedienbildern in WinCC Unified. Eine übergeordnete, zustandsbasierte Ablaufsteuerung koordiniert das virtuelle Be- und Entladen sowie die simulierte CNC-Bearbeitung. Sie erfasst Produktionszahlen und unterstützt das kontrollierte Anhalten, gezielte Fehlereinbringung und die vom Bediener ausgelöste Fehlerbehebung.

> **Technischer Geltungsbereich:** Roboter und CNC-Maschine werden durch Simulations-Funktionsbausteine nachgebildet. Das Repository dokumentiert SPS-/HMI-Entwicklung und funktionale Tests in einer Softwareumgebung. Es stellt **weder eine sicherheitsgerichtete Steuerung noch eine in Betrieb genommene Industrieanlage** dar. Eine formale FAT/SAT-Prüfung sowie die Validierung an realer Roboter- oder CNC-Hardware wurden nicht durchgeführt.

## Projekt auf einen Blick

| Technischer Bereich | Umsetzung und Nachweise |
|---|---|
| Zellsteuerung | Zustandsautomat `FB_CellController` mit Hand-/Automatikbetrieb, Störungsmeldung und Teilezählern |
| Roboterkoordination | `FB_RobotInterface` mit Anforderung, Annahme, Busy, JobDone und Quittierung; Auftrags- und Sequenznummern sowie Zeitüberwachung |
| CNC-Koordination | `FB_CNCController` steuert simulierte Tür-, Spannfutter-, Be-/Entlade- und Bearbeitungsschritte |
| Automatikfertigung | Übernommene Soll-Gutstückzahl, Gesamt-/Chargenzähler, Sollmengenabschluss und Stop After Cycle |
| Fehlerbehandlung | Simulierter CNC-Fehler **106**, Zellfehler **402**, Bediener-Reset sowie Ausräumen und Zählen eines Schlechtteils |
| Visualisierung | Vier WinCC-Unified-Bilder für Produktion, Automatik, Roboter und CNC-Diagnose |
| Prüfnachweise | Lokale S7-PLCSIM-V21-/WinCC-Unified-Tests mit 21 ausgewählten Screenshots und Prüfsummen |

**Unterscheidung zwischen Quelltext und Test:** Die nachfolgenden detaillierten SPS-Abläufe stützen sich auf den im Repository enthaltenen **kombinierten v1.1-SCL-Export**. Die vier HMI-Bilder und die genannten Produktions- und Fehlerergebnisse sind durch **v1.2-Runtime- und Beobachtungstabellen-Screenshots** dokumentiert. Eine vollständige Übereinstimmung des v1.1-Exports mit dem zuletzt in die simulierte SPS geladenen v1.2-Programm ist **nicht nachgewiesen**.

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

### Wesentliche SPS-Funktionsbausteine

| Baustein | Aufgabe |
|---|---|
| `FB_CellController` | Übergeordnete Zellzustände, virtuelle Be-/Entladeaufträge, Automatikchargen, Teilezählung und Wiederherstellung |
| `FB_RobotInterface` | Auftragsbezogener Roboter-Handshake mit Sequenznummern, Quittierung und Zeitüberwachung |
| `FB_RobotSimulator` | Simulation der Roboterbereitschaft, Auftragsannahme, Ausführung, Fertigmeldung und sicheren Positionsrückmeldung |
| `FB_CNCController` | CNC-Tür/Spannfutter, Be- und Entladeablauf, Bearbeitungsabschluss und Ausschussentnahme |
| `FB_CNCSimulator` | Virtuelle Tür, Spannfutter, Werkstückpräsenz, Bearbeitungszeiten und gezielte Störungseinbringung |

Die Zellsteuerung ist von den virtuellen Anlagenmodellen getrennt. Zustandsübergänge werden von Rückmeldungen abhängig gemacht, statt eine sofortige Ausführung der Befehle anzunehmen. Der historische SCL-Code enthält Zeitüberwachungen für Schnittstellen- und Wiederherstellungszustände.

## Ablauf der CNC-Maschinenbeschickung

Der folgende vereinfachte Ablauf basiert auf dem **v1.1-SCL-Code** (`FB_CellController` und `FB_CNCController`), nicht auf gemessenen realen Roboterbewegungen. Roboterauftrag **10** steht für Beladen, Auftrag **20** für Entladen.

```mermaid
flowchart TD
    A["IDLE / Bereit"] --> B{"Startflanke und virtuelle<br/>Teilsysteme bereit?"}
    B -->|Nein| X["Zellstörung / Start abgelehnt"]
    B -->|Ja| C["CNC-Ablauf anstoßen"]
    C --> D["CNC-Tür öffnen / Beladen anfordern"]
    D --> E{"Tür offen, Spannfutter gelöst,<br/>Roboter bereit?"}
    E -->|Nein / Zeitüberwachung| X
    E -->|Ja| F["Roboterauftrag 10: Beladen"]
    F --> G["LoadComplete an CNC-Steuerung"]
    G --> H["Spannen, Tür schließen,<br/>Bearbeitung simulieren"]
    H --> I{"Bearbeitung<br/>fehlerfrei abgeschlossen?"}
    I -->|Störung| X
    I -->|Ja| J["Tür öffnen / Spannfutter lösen"]
    J --> K["Roboterauftrag 20: Entladen"]
    K --> L["UnloadComplete / CNC Done"]
    L --> M["Gesamt-Gutstückzähler erhöhen"]
    M --> N{"Automatik aktiv, Soll nicht<br/>erreicht, kein Stopp?"}
    N -->|Ja| O["Nächste Zyklusbereitschaft prüfen"]
    O --> C
    N -->|Nein| P["IDLE / Bereit"]
    X --> Q["Bedienergeführte Wiederherstellung"]
```

Das Diagramm abstrahiert interne Zwischenzustände und Zeitüberwachungen. Eine reale Maschine benötigt gesondert ausgelegte und geprüfte Schutzeinrichtungen; das Simulationssignal `RobotClear` ist dafür nicht geeignet.

## SPS–Roboter-Handshakes und Auftragsquittierung

Der im Repository vorhandene v1.1-Baustein `FB_RobotInterface` verwendet eine Auftragssequenz mit Quittierung statt nur eines unbestätigten Befehlsimpulses. Vor dem Zustandswechsel wird geprüft, ob `AcceptedSequenceID` mit `SequenceID` übereinstimmt.

```mermaid
sequenceDiagram
    participant CELL as FB_CellController
    participant IF as FB_RobotInterface
    participant ROB as FB_RobotSimulator
    CELL->>IF: StartJob + RequestedJobID (10 oder 20)
    IF->>ROB: JobRequest + JobID + SequenceID
    ROB-->>IF: JobAccepted + AcceptedSequenceID
    Note over IF: Sequenznummer vergleichen
    IF->>ROB: JobRequest zurücknehmen / Ausführung freigeben
    ROB-->>IF: Busy
    ROB-->>IF: JobDone + AcceptedSequenceID
    IF->>ROB: DoneAck
    ROB-->>IF: JobDone = FALSE
    ROB-->>IF: Ready
    IF-->>CELL: Done
```

**Schnittstellenüberwachung:** Annahme, Busy-Rückmeldung, Ausführung, Rücknahme von `JobDone` und Wiederherstellung von Ready werden separat zeitüberwacht. Bei abweichender Quittungs-Sequenznummer sieht der v1.1-Quelltext den Roboter-Schnittstellenfehler **206** vor. Der dargestellte Handshake ist ein **Softwaremodell**, keine sicherheitsgerichtete Roboterschnittstelle und kein unabhängig geprüfter herstellerspezifischer Feldbus.

## Automatische Chargenfertigung und Teilezählung

Die Steuerung trennt den übergeordneten Gutstück-Gesamtzähler vom Zähler des aktuellen Produktionsauftrags:

```text
PartsCompleted = CycleCounter
BatchGoodParts = CycleCounter - BatchStartGood
TargetReached = (LatchedTarget > 0) AND (BatchGoodParts >= LatchedTarget)
```

Beim Start einer **neu angenommenen Automatikcharge** wird `BatchStartGood` auf den aktuellen `CycleCounter` gesetzt und `LatchedTarget` mit der vorgegebenen Sollstückzahl belegt. So beginnt der Chargenzähler wieder bei null, während der Gesamtzähler erhalten bleibt.

`StopAfterCycle` fordert einen Stopp **nach Abschluss des laufenden gültigen Zyklus** an. Beim Erreichen der Sollmenge, nach Stop After Cycle oder bei Abschaltung der Automatik wird kein weiterer automatischer Zyklus eingeleitet. Der v1.1-Code enthält außerdem `ResumePending` für einen ausdrücklich neu gestarteten unterbrochenen Auftrag. Ein Fehlerreset löst **keinen unbeaufsichtigten automatischen Wiederanlauf** aus.

## Fehlererkennung, Wiederherstellung und Ausschussbehandlung

Im virtuellen Bearbeitungszustand **50** kann `FB_CNCSimulator` eine Störung auslösen, wenn `DB_SimControl.EnableFaultInjection` und `InjectMachiningFault` gesetzt sind. Der CNC-Simulator meldet daraufhin Fehler **106**; die Zellsteuerung meldet Fehler **402** und kann den Störzustand **900** einnehmen.

```mermaid
flowchart TD
    A["Virtuelle CNC-Bearbeitung läuft"] --> B{"Fehlereinbringung in<br/>Bearbeitungszustand 50 aktiv?"}
    B -->|Nein| C["Normaler Zyklusabschluss"]
    B -->|Ja| D["CNC-Fehler 106 / Zellfehler 402"]
    D --> E["Automatikablauf angehalten"]
    E --> F{"Fehlerbits rückgesetzt<br/>und Bediener-RESET?"}
    F -->|Nein| E
    F -->|Ja| G["CNC-Ausschussentnahme anfordern"]
    G --> H["Zustand zum Entladen herstellen"]
    H --> I["Roboterauftrag 20: Schlechtteil entladen"]
    I --> J{"CNC und Roboter bestätigen<br/>entferntes Werkstück?"}
    J -->|Ja| K["Ausschusszähler +1; Gutstückzahl unverändert"]
    K --> L["Fehler löschen / Zurück zu Bereit"]
    J -->|Störung / Timeout| M["Wiederherstellungsfehler"]
```

Im v1.1-SCL-Code sind dafür eigene Wiederherstellungszustände **960–967** samt Übergangsbedingungen und Zeitüberwachungen vorhanden. Der Ausschusszähler wird erst nach Bestätigung der virtuellen Teileentnahme erhöht; das fehlgeschlagene Werkstück wird **nicht** als Gutteil gebucht. Für andere Störungen bzw. eine leere Maschine ist ein separater Reset-Pfad vorgesehen.

| Fehler / Zustand | Bedeutung im vorhandenen Simulationsquelltext |
|---|---|
| CNC **106** | Eingebrachter Bearbeitungsfehler |
| Zellfehler **402** | An die Zellsteuerung weitergemeldeter CNC-Fehler |
| Zellzustand **900** | Zellstörung / Bedienereingriff erforderlich |
| Zellzustände **960–967** | Wiederherstellung und Ausschussentnahme nach Bearbeitungsfehler |
| Roboter-Schnittstellenfehler **206** | Quittierte Sequenznummer stimmt nicht mit der Anforderung überein |

In den abschließenden v1.2-Screenshots wurden **106**, **402**, **900** und die anschließende erfolgreiche Wiederherstellung beobachtet. Die weiteren Details beschreiben den v1.1-SCL-Entwurf und dürfen **nicht als gesondert erneut geprüfte v1.2-Funktionen** verstanden werden.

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
- **v1.2.0:** Vier HMI-Bilder und funktional geprüfte lokale Softwaresimulation (keine Inbetriebnahme an einer realen Anlage).

[Changelog](CHANGELOG.md) · [Versionshinweise v1.2](RELEASE_NOTES_v1.2.md) · [Dokumentationsübersicht](docs/README.md) · [Roadmap](docs/ROADMAP.md)

*Siemens-Markenbezeichnungen werden ausschließlich zur Identifikation der verwendeten Werkzeuge genannt. Eine Unterstützung oder Freigabe durch Siemens wird nicht behauptet.*
