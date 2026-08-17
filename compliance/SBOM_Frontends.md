# Open-Source-Frontends für SBOM und VEX

Werkzeuge mit einer für menschliche Benutzer gedachten Oberfläche, ergänzend zu den Kommandozeilenwerkzeugen aus [SBOM](./SBOM.md) und [Grype](../linux/Grype.md). Stand August 2026.

## Die drei Kategorien

Der Begriff „Frontend" meint hier drei sehr unterschiedliche Dinge, und die Verwechslung ist die häufigste Ursache für Fehlentscheidungen:

| Kategorie           | Zweck                                                                                   | Betrieb                              |
| ------------------- | --------------------------------------------------------------------------------------- | ------------------------------------ |
| **Plattform**       | Bestand über viele Produkte und Jahre, Triage-Workflow, Richtlinien, Benachrichtigungen | Server, Datenbank, Betrieb, Backup   |
| **Autorenwerkzeug** | Erstellen und Pflegen von Advisories und VEX-Dokumenten                                 | Web-Anwendung, meist im eigenen Netz |
| **Betrachter**      | Eine Datei ansehen, prüfen, konvertieren                                                | läuft im Browser, kein Server        |

## 1. Plattformen mit Triage-Workflow

| Werkzeug                                                                                                                    | SBOM-Eingabe                    | VEX                               | Reifegrad (08/2026)                   |
| --------------------------------------------------------------------------------------------------------------------------- | ------------------------------- | --------------------------------- | ------------------------------------- |
| [OWASP Dependency-Track](https://dependencytrack.org/)                                                                      | **nur CycloneDX**               | Import und Export von VEX und VDR | v4.14, ~4.100 Sterne, sehr aktiv      |
| [Trustify](https://github.com/guacsec/trustify)                                                                             | **CycloneDX und SPDX**          | CSAF/VEX, dazu OSV, CVE, GHSA     | jung, ~66 Sterne, aktiv               |
| [GUAC](https://github.com/guacsec/guac)                                                                                     | breit                           | über Graph-Anfragen               | ~1.500 Sterne, API- und CLI-zentriert |
| [Eclipse SW360](https://github.com/eclipse-sw360/sw360)                                                                     | Komponenten- und Lizenzfokus    | schwach                           | etabliert, ~250 Sterne                |
| [DejaCode](https://github.com/aboutcode-org/dejacode) mit [VulnerableCode](https://github.com/aboutcode-org/vulnerablecode) | Produkt- und Komponentenkatalog | über VulnerableCode               | aktiv, kleinere Community             |

### Dependency-Track

Der De-facto-Standard und das einzige Werkzeug der Liste mit einem ausgereiften, für Menschen gebauten Triage-Ablauf.

- **Oberfläche:** Portfolio- und Projekthierarchie, Abhängigkeitsgraph, Kennzahlen-Dashboard, eigenes [Frontend-Projekt](https://github.com/DependencyTrack/frontend).
- **Triage:** Jeder Befund bekommt Analysis State, Justification und einen dauerhaften Prüfpfad. Die Justification-Werte entsprechen den CycloneDX-VEX-Begründungen (`code_not_present`, `code_not_reachable`, `requires_configuration`, `requires_dependency`, `requires_environment`, `protected_by_compiler`, `protected_at_runtime`, `protected_at_perimeter`, `protected_by_mitigating_control`). Die Zustände sind an VEX angelehnt, aber nicht deckungsgleich.
- **Datenquellen:** NVD, OSV, GitHub Advisories, Sonatype OSS Index, Snyk, Trivy, VulnDB, dazu [EPSS](../Glossary.md#epss) zur Priorisierung.
- **Richtlinien:** Policy-Engine global und je Projekt, für Sicherheit, Lizenz und betriebliche Vorgaben.
- **Anbindung:** API-first mit OpenAPI, Benachrichtigungen über Slack, Teams, Mattermost, Webhooks, E-Mail und Jira, Integrationen mit DefectDojo, Fortify SSC und weiteren.

**Zwei Einschränkungen, die im Yocto-Kontext entscheiden:**

- **Der SBOM-Import ist CycloneDX-only.** SPDX wird nur für Lizenz-IDs verwendet. Das aus `create-spdx` erzeugte SPDX 3.0 (siehe [Reference Yocto](../linux/Reference_Yocto.md), Abschnitt 4) muss also konvertiert werden, und die Konvertierung ist verlustbehaftet, gerade bei den Feldern, die für die Triage zählen.
- **VEX-Import und -Export haben bekannte Kanten.** Der Export trägt den aktuellen Zustand, nicht aber den vollständigen Prüfpfad mit Kommentaren. Beim Import bleibt eine Justification stehen, wenn der Zustand auf `exploitable` wechselt, obwohl dazu keine Begründung passt. Handhabbar, aber keine Grundlage für eine blind übernommene Nachweisführung.

### Trustify

Technisch die passendere Antwort für den Yocto-Fall, weil es **SPDX und CycloneDX nativ liest** und CSAF/VEX als eigene Dokumentklasse führt statt als Anhängsel. Es exponiert einen Korrelationsgraphen aus Schwachstelle, Komponente, Produkt und VEX und bringt eine Web-Oberfläche mit.

Einordnung der Herkunft, weil die Namenslage verwirrend ist:

- Das ursprüngliche Projekt **Trustification** (Bombastic, Vexination, V11y) ist **archiviert** und verweist auf Trustify.
- Trustify liegt inzwischen in der **`guacsec`-Organisation**, also derselben wie GUAC.
- Es ist zugleich der Upstream von **Red Hat Trusted Profile Analyzer**.

Der Preis ist der Reifegrad. Für ein Werkzeug, das über einen langen Produktlebenszyklus eine Nachweisrolle tragen soll, ist die Projektgröße ein reales Risiko.

### GUAC

Trotz des Namens kein Frontend, sondern eine Graphdatenbank für Lieferkettenmetadaten. Die Bedienung läuft über CLI, API und GraphQL; der [GUAC Visualizer](https://github.com/guacsec/guac-visualizer) ist ein kleines Nebenprojekt. Als Analyse-Backend stark, als Oberfläche für Nicht-Spezialisten nicht geeignet.

### SW360, DejaCode und VulnerableCode

**Eclipse SW360** ist eine Komponenten- und Lizenzverwaltung mit Web-Oberfläche und Freigabe-Workflows, mit Anbindung an FOSSology. Sein Schwerpunkt liegt bei der Lizenz-Compliance und der Komponentenfreigabe, also bei dem, was in [OSS Qualification](./OSS_Qualification.md) beschrieben ist, nicht bei VEX.

**DejaCode** und **VulnerableCode** (beide AboutCode) decken Produkt- und Komponentenkatalog beziehungsweise Schwachstellendaten mit jeweils eigener Web-Oberfläche und REST-API ab. Kleinere Community, aber saubere Datenmodelle.

## 2. Autorenwerkzeuge für VEX und Advisories

Für den Weg nach außen, also CSAF-Advisories nach BSI TR-03183-3, ist ein Editor das passende Werkzeug, keine Plattform.

- **[Secvisogram](https://github.com/secvisogram/secvisogram)** ist ein Web-Editor für CSAF 2.0 und 2.1 einschließlich VEX-Profil, mit Formularmodus und Live-Validierung. Vom BSI gefördert, es existiert eine [gehostete Instanz](https://secvisogram.github.io/); der Betrieb im eigenen Netz ist für Produktivdaten der Regelfall. Das ist das Werkzeug für die Rolle „formale Kommunikation nach außen" aus [Reference Yocto](../linux/Reference_Yocto.md), Abschnitt 5.3.
- **[vexctl](https://github.com/openvex/vexctl)** deckt OpenVEX ab, ist aber reine Kommandozeile. Es ist der Konvertierer und Attestierer, nicht die Oberfläche.
- Eine laufend gepflegte Übersicht weiterer CSAF-Werkzeuge führt [csaf.io](https://www.csaf.io/tools/).

## 3. Betrachter im Browser, ohne Server

Für den häufigen Fall „ein zugeliefertes SBOM soll schnell angesehen werden" ist eine Plattform überdimensioniert. Diese Werkzeuge laufen vollständig clientseitig, die Datei verlässt den Rechner nicht.

| Werkzeug                                                              | Formate                         | Besonderheit                                                                                                                |
| --------------------------------------------------------------------- | ------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| [SBOM Lens](https://sbom-lens.everbright-it.de/)                      | SPDX, CycloneDX                 | Apache-2.0, eigene VEX-Spalte aus OpenVEX- und CSAF-2.0-Dokumenten. Der einzige Betrachter, der VEX tatsächlich mit anzeigt |
| [SUSE/Rancher SBOM Viewer](https://apps.rancher.io/sbom-viewer)       | SPDX, CycloneDX                 | vollständig offline, Darstellung clientseitig                                                                               |
| [CycloneDX Web Tool](https://github.com/CycloneDX/cyclonedx-web-tool) | CycloneDX                       | offizielles Werkzeug, Validierung und Konvertierung                                                                         |
| [SPDX Online Tools](https://spdx.dev/use/spdx-tools/)                 | SPDX                            | Validieren, Konvertieren, Vergleichen                                                                                       |
| [SBOMViewer](https://github.com/NavneetHegde/SBOMViewer)              | CycloneDX 1.6/1.7, SPDX 2.2/2.3 | Blazor WebAssembly, OSV.dev-Anbindung                                                                                       |

## Einordnung für das Referenz-Setup

Für die Kombination aus Yocto-SPDX, CSAF-Pflicht und langem Wartungshorizont:

| Aufgabe                                 | Werkzeug         | Bedingung                                                           |
| --------------------------------------- | ---------------- | ------------------------------------------------------------------- |
| Triage-Oberfläche über das Portfolio    | Dependency-Track | Konvertierungsschritt SPDX nach CycloneDX in die Pipeline aufnehmen |
| Alternative mit nativem SPDX            | Trustify         | Reifegrad-Risiko bewusst tragen, Ausstiegspfad definieren           |
| Advisory-Erstellung nach außen          | Secvisogram      | unabhängig von der Plattformentscheidung                            |
| Schnelle Sichtprüfung eines Fremd-SBOMs | SBOM Lens        | kein Betrieb nötig                                                  |

Der Konvertierungsschritt nach CycloneDX ist kein Zusatzaufwand, der allein für Dependency-Track entsteht: Er wird laut [Reference Yocto](../linux/Reference_Yocto.md), Abschnitt 4, ohnehin für Kunden gebraucht, die SPDX 2.2 erwarten, und laut [Grype](../linux/Grype.md) möglicherweise auch für den Zweitscanner.

## Die wichtigste Regel

**Ein Frontend ist eine Ansicht, keine Quelle der Wahrheit.**

Sobald Triage-Entscheidungen ausschließlich in der Datenbank der Plattform stehen, existiert eine zweite Wahrheit neben `CVE_STATUS` in Git. Das ist derselbe Fehler, den [Grype](../linux/Grype.md) für `ignore`-Regeln beschreibt, nur mit größerer Reichweite. Die Konsequenzen:

- **Die Entscheidung gehört versioniert ins Repository.** Die Plattform bekommt sie über VEX geliefert und gibt sie über VEX zurück. Der Import- und Exportpfad muss deshalb beidseitig funktionieren und getestet sein, sonst driftet der Bestand auseinander.
- **Keine Werkzeuginstanz überlebt einen langen Produktlebenszyklus.** Registry, Git und die dort liegenden SPDX-, CSAF- und OpenVEX-Dokumente sind der Nachweisbestand, die Plattform ist austauschbar. Diese Reihenfolge muss beim Aufsetzen festgelegt werden, nicht beim ersten Werkzeugwechsel.
- **Datenhaltung auf Langlebigkeit prüfen.** Was sich nicht vollständig in offene Formate exportieren lässt, ist mit dem Werkzeug verloren.
- **Der Betrieb ist Teil der Rechnung.** Server, Datenbank, Backup, Zugriffsverwaltung und Aktualisierung der Plattform selbst sind über Jahre ein eigener Aufwandsposten, der bei der Werkzeugwahl regelmäßig unterschätzt wird.

## Quellen

- [OWASP Dependency-Track](https://dependencytrack.org/), [Dokumentation](https://docs.dependencytrack.org/), [Frontend-Repository](https://github.com/DependencyTrack/frontend)
- [Trustify](https://github.com/guacsec/trustify) (Nachfolger des archivierten [Trustification](https://github.com/trustification/trustification))
- [GUAC](https://github.com/guacsec/guac) und [GUAC Visualizer](https://github.com/guacsec/guac-visualizer)
- [Eclipse SW360](https://github.com/eclipse-sw360/sw360)
- [DejaCode](https://github.com/aboutcode-org/dejacode), [VulnerableCode](https://github.com/aboutcode-org/vulnerablecode)
- [Secvisogram](https://github.com/secvisogram/secvisogram), [CSAF Open Source Tools](https://www.csaf.io/tools/)
- [openvex/vexctl](https://github.com/openvex/vexctl)
- [CycloneDX Tool Center](https://cyclonedx.org/tool-center/), [SPDX Tools](https://spdx.dev/use/spdx-tools/)

Siehe auch: [SBOM](./SBOM.md), [Referenz-Setup Yocto](../linux/Reference_Yocto.md), [Grype](../linux/Grype.md), [Maintenance](../linux/Maintenance.md), [VEX / OpenVEX](../Glossary.md#vex--openvex)
