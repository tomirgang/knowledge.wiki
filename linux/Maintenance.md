# OSS and Linux Maintenance

## Rechtliche Pflichten

**EU Cyber Resilience Act** ist der zentrale Rahmen. Anhang I Teil II enthält die acht Prozesse der Schwachstellenbehandlung, Artikel 13 Abs. 8 legt einen Unterstützungszeitraum von mindestens fünf Jahren fest, und Artikel 14 regelt die Meldung aktiv ausgenutzter Schwachstellen ab dem 11. September 2026. Konkret verlangt Anhang I Teil II: Schwachstellen identifizieren und dokumentieren (→ SBOM), unverzüglich beheben, regelmäßig testen, Informationen über behobene Schwachstellen veröffentlichen, eine Coordinated-Vulnerability-Disclosure-Policy betreiben, Kontaktkanäle bereitstellen und Sicherheitsupdates kostenlos und getrennt von Funktionsupdates ausliefern.

**Weitere Rechtsakte:**

- **NIS2**: Schwachstellenmanagement als Risikomanagement-Pflicht beim Betreiber; Rechtsgrundlage der EUVD
- **FDA §524B + Postmarket-Guidance**: Laufende Überwachung der SBOM-Komponenten ist Teil des gesetzlich geforderten Cybersecurity-Plans
- **UN-R155 (CSMS) / R156 (SUMS)**: Fahrzeug-Typgenehmigung: Monitoring über den gesamten Lebenszyklus, inkl. Feldüberwachung
- **UK PSTI Act**: Consumer-IoT: verpflichtete Angabe der Security-Update-Dauer
- **US EO 14028 / FAR-Klauseln**: Behördenlieferungen

## Normen und technische Richtlinien

| Standard                                | Rolle                                                                                                                                                                              |
| --------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **ISO/IEC 29147 / 30111**               | Vulnerability Disclosure bzw. Handling – die Basisnormen, auf die fast alles verweist                                                                                              |
| **IEC 62443-4-1** (DM-1…DM-6), **-2-3** | Defect Management und Patch-Management im Industrieumfeld                                                                                                                          |
| **IEC 81001-5-1**                       | Medizin: Lifecycle inkl. Post-Market-Überwachung von Drittkomponenten                                                                                                              |
| **ISO/SAE 21434 + ISO 24089**           | Automotive: Cybersecurity Monitoring und Software-Updates                                                                                                                          |
| **BSI TR-03183-3**                      | „Vulnerability Reports and Notifications", seit August 2025 in Version 1.0.0                                                                                                       |
| **EN 40000-1-3** (Entwurf)              | Spezifiziert die Prozesse der Schwachstellenbehandlung von der Identifikation über die koordinierte Offenlegung bis zur Update-Verteilung und bildet Anhang I Teil II technisch ab |
| **CSAF 2.0 (OASIS)**                    | Maschinenlesbares Advisory-Format; TR-03183-3 setzt es faktisch voraus                                                                                                             |
| **VEX / OpenVEX**                       | Aussagen zur tatsächlichen Betroffenheit, für Embedded Linux praktisch unverzichtbar                                                                                               |
| **CVSS 4.0, EPSS, SSVC, CISA KEV**      | Priorisierung statt reiner Score-Schwellen                                                                                                                                         |

**Wichtiger Status-Hinweis:** Stand Ende Juli 2026 ist keine einzige harmonisierte CRA-Norm im EU-Amtsblatt zitiert. IEC 62443 begründet ausdrücklich keine Konformitätsvermutung, bis zur Listung muss direkt gegen Anhang I nachgewiesen werden.

## Datenquellen-Landschaft (2026 im Umbruch)

- **CVE/NVD**: weiterhin Referenz, aber nach der Finanzierungskrise im April 2025 unter Beobachtung
- **EUVD (ENISA)**: seit Mai 2025 operativ, ergänzend zu CVE, direkt an NIS2-Pflichten angebunden; seit November 2025 ist ENISA zusätzlich CVE Root für europäische Einrichtungen
- **Distro-/Vendor-Tracker** (Debian, Yocto, Red Hat): für Embedded meist präziser als die NVD, da sie Backports berücksichtigen
- **OSV.dev**: gut für Sprach-Ökosysteme in Applikationsschichten

## Branchenrelevanz

- **Maschinenbau/IIoT/OT:** CRA + IEC 62443-4-1/-2-3, NIS2 auf Betreiberseite
- **Medizintechnik:** FDA-Postmarket + MDR-Vigilanz + IEC 81001-5-1. Hier gelten die strengsten Nachweispflichten über 10+ Jahre Produktlebensdauer
- **Automotive:** R155/R156, ISO 21434/24089, Monitoring ist Genehmigungsvoraussetzung, nicht optional
- **Energie/KRITIS/Bahn:** NIS2, IEC 62443, EN 50701
- **Consumer-IoT:** CRA, RED/EN 18031, UK PSTI
- **Luftfahrt:** DO-326A/ED-202A-Familie mit eigenem Continued-Airworthiness-Prozess

## Herausforderung bei Embedded Linux

Seit der Kernel selbst CNA ist, ist die reine CVE-Zählung als Steuerungsgröße gescheitert. Im Juli 2026 veröffentlichte das Kernel-Team 432 CVEs in weniger als 48 Stunden, Folge der Praxis, praktisch jedem sicherheitsrelevanten Bugfix eine CVE zuzuweisen. Ein Container-Escape ist für einen Cloud-Anbieter existenziell und für ein Embedded-Gerät irrelevant, das flache Scoring verdeckt genau das.

Praktische Konsequenzen:

- **Von CVE-Triage auf Update-Kadenz umstellen:** Aktueller Stable-/LTS-Kernel plus Filterung nach tatsächlich relevanten Subsystemen ist tragfähiger als das Bewerten jeder einzelnen CVE. Ein Prozess, der pro CVE ein Ticket erzeugt, kollabiert.
- **Auditfähigkeit sichern:** Compliance-Vorgaben, die eine Reaktion auf jede CVE oberhalb eines CVSS-Schwellwerts fordern, sind unter dem neuen CNA-Modell nicht mehr durchhaltbar, das gehört mit Prüfern und Kunden vorab geklärt, mit dokumentierter risikobasierter Begründung (Kernel-Config, deaktivierte Subsysteme, kein Multi-User-Betrieb, keine unprivilegierten Namespaces).
- **False Positives durch Backports:** Vendor- und LTS-Kernel tragen Fixes, die die Versionsnummer nicht widerspiegelt. Ohne VEX und Distro-Tracker entsteht ein systematisch falsches Lagebild.
- **Yocto-Werkzeuge nutzen:** `cve-check` bzw. `vex.bbclass`, CVE-Status-Flags in Rezepten (`CVE_STATUS`) und die Bindung an eine LTS-Release-Linie (Scarthgap/Walnascar) statt ad-hoc-Layer.
- **EOL ist das größte Einzelrisiko:** Ein BSP mit 5.4-Kernel oder eine abgekündigte SoC-Vendor-Distribution macht den CRA-Supportzeitraum von fünf Jahren technisch unerfüllbar. Diese Frage gehört in die Bauteilauswahl, nicht in die Wartung.
- **Meldefähigkeit vorbereiten:** SBOM-Datenbank, CSAF-Publikation über `security.txt`, benannter PSIRT-Kontakt und Zugang zur CRA Single Reporting Platform, die 24-Stunden-Frist lässt keinen Raum für Recherche.
