# Open Source Software (OSS) Qualifikation

## „Qualifikation" hat zwei Bedeutungen

1. **Funktionale Sicherheit**: Nachweis, dass die Software für einen Sicherheitsintegritätslevel (SIL/ASIL/DAL/Klasse) geeignet ist
2. **Werkzeugqualifizierung**: Nachweis, dass Compiler, Testtools und Buildsystem keine unentdeckten Fehler einbringen

Beide sind bei Embedded Linux die eigentlichen Knackpunkte, weil Linux nicht nach einem Sicherheitsstandard entwickelt wurde.

## Rechtsrahmen

Die Standards selbst sind meist kein Gesetz, sie wirken über die **Konformitätsvermutung** in den jeweiligen Produktrichtlinien:

- **Maschinenverordnung (EU) 2023/1230** (gilt ab 20.01.2027): Sicherheitsfunktionen mit Software, Anhang III
- **MDR/IVDR**: Software-Lifecycle als Teil der grundlegenden Anforderungen
- **EU-Typgenehmigung / UN-Regelungen**: Fahrzeuge
- **EASA Part 21 / CS-25**: Luftfahrt, DO-178C über AMC
- **TSI / EU-Interoperabilitätsrichtlinie**: Bahn
- **FDA 21 CFR 820 (jetzt QMSR)** und Premarket-Guidance zu Off-the-Shelf-Software: USA, Medizin

## Normen nach Branche

| Norm                                                     | Branche                                         | Level-Schema |
| -------------------------------------------------------- | ----------------------------------------------- | ------------ |
| **IEC 61508-3**                                          | Generisch / Prozess / Basis für alle anderen    | SIL 1–4      |
| **ISO 26262** (Teil 6, 8, 11)                            | Automotive                                      | ASIL A–D     |
| **IEC 62304**                                            | Medizintechnik                                  | Klasse A/B/C |
| **DO-178C + DO-330, DO-278A**                            | Luftfahrt                                       | DAL A–E      |
| **EN 50716:2023**                                        | Bahn, ersetzt EN 50128 und EN 50657             | SIL 0–4      |
| **IEC 61511**                                            | Prozessindustrie (Anwenderseite)                | SIL 1–3      |
| **ISO 13849-1 / IEC 62061**                              | Maschinenbau, SRASW                             | PL a–e / SIL |
| **ISO 25119**                                            | Land- und Forstmaschinen                        | AgPL         |
| **IEC 60880 / 62138**                                    | Kerntechnik                                     | Kat. A–C     |
| **Automotive SPICE, ISO/IEC 33020**                      | Automotive, Prozessreife                        | CL 0–5       |
| **MISRA C:2023, AUTOSAR C++14 / MISRA C++:2023, CERT C** | Coding-Standards, von allen obigen referenziert | –            |

**Aktuelle Bewegung:** IEC 62304 Edition 2 wird für August 2026 erwartet und ersetzt die drei Sicherheitsklassen A/B/C durch zwei „Software Process Rigor Levels". EN 62304:2006+A1:2015 bleibt aber die unter MDR/IVDR harmonisierte Fassung; Edition 2 braucht eine eigene Harmonisierung, und Regulierer benötigen erfahrungsgemäß zwei bis drei Jahre für die formale Anerkennung.

## Der entscheidende Mechanismus: vorentwickelte Software

Kein Standard verlangt, dass Sie Linux selbst nach SIL entwickeln. Alle kennen einen Pfad für zugekaufte/bestehende Software:

- **IEC 61508-3, Abschn. 7.4.2.12** + **Route 3S** („proven in use", 61508-7 Anhang D): Betriebsbewährung mit statistischem Nachweis
- **ISO 26262-8, Kap. 12**: Qualifikation von Softwarekomponenten; **Kap. 13** proven in use; **SEooC** nach Teil 10
- **IEC 62304, SOUP**: Software of Unknown Provenance: Anforderungen spezifizieren, Anomalienliste des Herstellers auswerten, Risiken bewerten
- **DO-178C, Abschn. 12.1**: Previous Development Assurance; in der Praxis kaum je für Linux gangbar
- **Werkzeuge:** IEC 61508-3 Abschn. 7.4.4 (T1/T2/T3), ISO 26262-8 Kap. 11 (TCL/TD), DO-330 (TQL 1–5)

## Realität bei Embedded Linux

**Was erreichbar ist:** Red Hat In-Vehicle Operating System hat die Zertifizierung als Safety Element out-of-Context gegen ISO 26262 Edition 2 auf ASIL-B erreicht, nach vorherigen Meilensteinen bei der Mathematikbibliothek und beim Mixed-Criticality-Nachweis, also dem Betrieb von ASIL-B- und QM-Anwendungen auf einem SoC und einem Betriebssystem. Elektrobits hypervisor-basierte Erweiterung adressiert ebenfalls ASIL B/SIL 2, dort enthält die Safety-Partition selbst ein Linux, aufgesetzt auf einem TÜV-bewerteten ASIL-B-Hypervisor mit deterministischem Scheduling, Hardware-Virtualisierung und Speicherschutz.

**Was nicht erreichbar ist:** ASIL C/D, SIL 3/4, DAL A–C mit Linux als sicherheitsverantwortlicher Komponente. Selbst bei niedrigeren Integritätsleveln wie SIL 2 oder ASIL B bleiben Zertifizierungshürden bestehen, weil Qualitäts-, Sicherheits- und Testanforderungen auch für wiederverwendeten Fremdcode gelten.

**Übliche Architekturmuster:**

- **Safety Island / getrennter MCU:** Sicherheitsfunktion auf einem separat zertifizierten Mikrocontroller (z. B. Cortex-R mit FreeRTOS/SAFERTOS), Linux nur QM
- **Partitionierung per Hypervisor** (PikeOS, EB corbos/L4Re, Xen, Jailhouse) mit nachgewiesener Freedom from Interference
- **External Monitor / Watchdog-Pattern:** Linux rechnet, ein einfacher zertifizierter Kanal prüft und schaltet ab, oft der pragmatischste Weg
- **Linux in der Safety-Partition** nur bis ASIL B/SIL 2 und nur mit eingefrorenem Kernel-Feature-Set

**Praktische Fallstricke:**

- **Kernel-Konfiguration ist Teil des Nachweises.** Ein zertifizierter Claim gilt für eine exakte `.config`, Toolchain-Version und Patch-Menge. Jede Änderung an `CONFIG_*` kann den Nachweis brechen.
- **Strukturelle Codeabdeckung** (MC/DC, Zweigabdeckung) ist im Kernel praktisch nicht erreichbar, deshalb argumentiert man über Nutzungsprofil, Fehlerbehandlung und Absicherung außerhalb.
- **Toolchain:** GCC/Clang sind nicht qualifiziert. Für höhere Level braucht es qualifizierte Compiler oder Output-Verifikation; bis SIL 2/ASIL B genügt oft der Nachweis über Testabdeckung und Compiler-Bugtracking.
- **Konfigurationsmanagement:** Reproducible Builds, gepinnte Layer-Revisionen und Yocto-Manifeste sind der Nachweis, dass das ausgelieferte Binary dem qualifizierten Stand entspricht, das ist bei Audits häufiger ein Problem als der Kernel selbst.
- **Echtzeit ≠ Safety:** PREEMPT_RT (seit 6.12 im Mainline) liefert Determinismus, aber keinerlei Sicherheitsnachweis.
- **Community-Arbeit:** Das ELISA-Projekt der Linux Foundation erarbeitet gemeinsame Werkzeuge und Prozesse, mit denen Unternehmen belegen können, dass ein konkretes Linux-System die Sicherheitsanforderungen erfüllt, und arbeitet dazu mit Zertifizierungsstellen und Normungsgremien mehrerer Branchen zusammen. Nutzbar als Argumentationsgerüst, nicht als Zertifikat.

## Branchenrelevanz kompakt

- **Automotive:** ISO 26262 + ASPICE, reifster Markt für zertifiziertes Linux (SDV/HPC)
- **Medizintechnik:** IEC 62304 SOUP-Pfad, Linux ist hier vergleichsweise unproblematisch, da Klasse B meist ausreicht
- **Maschinenbau/Industrie:** IEC 61508 / ISO 13849, Linux typischerweise QM, Sicherheit auf separater Steuerung
- **Bahn:** EN 50716, SIL 2 mit Linux machbar, SIL 4 nicht
- **Luftfahrt:** DO-178C, Linux praktisch nur in nicht-zertifizierten Domänen (IFE, Wartung)
- **Prozessindustrie/Nuklear:** IEC 61511 / IEC 60880, Linux außerhalb der Sicherheitsfunktion

**Kernaussage für die Planung:** Die Frage ist nicht „Wie zertifiziere ich Linux?", sondern „Wie schneide ich die Architektur so, dass Linux nicht sicherheitsverantwortlich ist?".
