# Glossary

## C

### CIP / SLTS

Die **[Civil Infrastructure Platform](https://www.cip-project.org/)** (Linux Foundation) pflegt **SLTS-Kernel** (*Super Long Term Support*) für Industrie-, Bahn- und Energieanwendungen, deren Geräte 10 bis über 25 Jahre laufen.

- **Abgrenzung zu LTS:** Die kernel.org-LTS-Reihen tragen 2 bis 6 Jahre; die Zusage wurde 2023 für neue Reihen verkürzt. CIP-SLTS-Reihen sind auf 10+ Jahre je Kernel ausgelegt, für 6.1 bis 2033 angekündigt.
- **Umfang:** CIP pflegt nicht den vollen Kernel, sondern eine definierte Teilmenge von Konfigurationen und Architekturen. Was außerhalb dieser Teilmenge liegt, ist nicht abgedeckt, das gehört vor der Basiswahl geprüft.
- **Userspace:** Die Referenzimplementierung **CIP Core** setzt auf Debian auf und wird über `isar-cip-core` gebaut, kombiniert also SLTS-Kernel mit [Debian LTS / ELTS](#debian-lts--elts).
- **Praxis:** Für Produkte mit 15+ Jahren Lebensdauer die naheliegende Basis, weil ein späterer Wechsel der Basis in Automotive und Medizintechnik meist nicht finanzierbar ist.

Siehe auch: [Referenz-Setup Yocto](./linux/Reference_Yocto.md), [Debian LTS / ELTS](#debian-lts--elts), [Wartungsklippe](#wartungsklippe)

### CISA KEV

Der **[KEV-Katalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)** (*Known Exploited Vulnerabilities*) der US-Behörde CISA listet Schwachstellen, für die eine **tatsächliche Ausnutzung in freier Wildbahn belegt** ist. Aufnahmekriterien sind eine zugewiesene CVE-ID, belastbare Evidenz aktiver Ausnutzung und eine verfügbare Gegenmaßnahme.

- **Charakter:** Keine Bewertung, sondern eine Beobachtungsliste: binär und faktenbasiert. Für US-Bundesbehörden gilt über die [BOD 22-01](https://www.cisa.gov/news-events/directives/bod-22-01-reducing-significant-risk-known-exploited-vulnerabilities) eine verbindliche Remediation-Frist; für alle anderen ist der Katalog eine freiwillige, aber sehr präzise Priorisierungsquelle.
- **Einordnung:** Der Katalog ist bewusst klein (Größenordnung ~1.300 Einträge) und deckt nur einen Bruchteil aller CVEs ab. Ein KEV-Treffer ist ein starkes Eskalationssignal, ein Nicht-Treffer aber **keine** Entwarnung, die Aufnahme erfolgt reaktiv, also nach Beobachtung der Ausnutzung.
- **Praxis:** Als Override-Regel im Triage-Prozess verwenden: KEV-Treffer in der [SBOM](./compliance/SBOM.md) eskalieren unabhängig vom [CVSS](#cvss-40)-Score. Vor der Eskalation trotzdem gegen [VEX](#vex--openvex) prüfen. Eine ausgenutzte Schwachstelle in einer nicht erreichbaren Komponente bleibt irrelevant.

Siehe auch: [EPSS](#epss), [SSVC](#ssvc), [Maintenance](./linux/Maintenance.md)

### CVSS 4.0

Das **[Common Vulnerability Scoring System](https://www.first.org/cvss/v4-0/)** in Version 4.0 (FIRST, veröffentlicht November 2023) bewertet die **technische Schwere** einer Schwachstelle auf einer Skala von 0,0 bis 10,0. Es misst damit den potenziellen Schaden, ausdrücklich **nicht** die Wahrscheinlichkeit einer Ausnutzung und nicht das Risiko im konkreten Einsatzkontext.

- **Metrikgruppen:** Base (**CVSS-B**), Threat (**CVSS-BT**), Environmental (**CVSS-BE**) und Supplemental. Die neue Nomenklatur soll klarstellen, dass ein nackter Base-Score ein unvollständiger Wert ist.
- **Neuerungen gegenüber 3.1:** Aufspaltung der Auswirkungen in *Vulnerable System* und *Subsequent System*, neue Metriken `Attack Requirements` (AT) und `User Interaction` (Passive/Active), Ersatz der Temporal- durch die Threat-Metrik mit `Exploit Maturity` (E), sowie Supplemental-Metriken wie `Safety` (S), `Automatable` (AU) und `Recovery` (R). Die Safety-Metrik ist für Automotive und Medizintechnik besonders relevant.
- **Grenzen in der Praxis:** Für Embedded Linux ist der Base-Score allein irreführend, weil er Kernel-Konfiguration, deaktivierte Subsysteme und fehlende Angriffspfade nicht kennt. Seit der Kernel eigene CNA ist, sind Schwellenwert-Policies („alles ab 7.0 muss gepatcht werden") mengenmäßig nicht mehr durchhaltbar.
- **Konsequenz:** CVSS als *eine* Eingangsgröße verwenden und mit [EPSS](#epss), [CISA KEV](#cisa-kev) und [SSVC](#ssvc) zu einer Priorisierung zusammenführen, nicht als alleiniges Steuerungsmaß.

Siehe auch: [Maintenance](./linux/Maintenance.md)

## D

### Debian LTS / ELTS

**[Debian LTS](https://wiki.debian.org/LTS)** verlängert die Sicherheitspflege eines Debian-Releases auf insgesamt fünf Jahre; **[ELTS](https://www.freexian.com/lts/extended/)** (*Extended LTS*, kommerziell durch Freexian) führt sie auf insgesamt zehn Jahre fort.

- **Warum das für Embedded zählt:** Eine Yocto-LTS-Linie trägt vier Jahre. Wo eine Produktlebensdauer von 15 bis 25 Jahren gefordert ist, ist die verfügbare Versorgungsdauer der Basis das begrenzende Element, nicht der eigene Prozess.
- **Der eigentliche Mehrwert ist nicht die Dauer, sondern die Triage.** Der [Debian Security Tracker](https://security-tracker.debian.org/tracker/) bewertet je Paket, Suite und CVE und berücksichtigt Backports. Für Yocto existiert keine vergleichbare Quelle, dort muss diese Arbeit vollständig selbst geleistet werden.
- **Grenze:** Die Bewertung stammt aus einer fremden Quelle mit eigenen Prioritäten und kennt den Produktkontext nicht. Ein `no-dsa` der Distribution ist keine produktbezogene Betroffenheitsaussage und ersetzt [VEX](#vex--openvex) nicht.
- **Einbindung ins Produkt:** über ISAR, ELBE oder debos als gebautes Image, nicht als installiertes und veränderliches System.

Siehe auch: [Referenz-Setup Yocto](./linux/Reference_Yocto.md), [CIP / SLTS](#cip--slts), [Grype](#grype)

## E

### EPSS

Das **[Exploit Prediction Scoring System](https://www.first.org/epss/)** (FIRST) schätzt datengetrieben die **Wahrscheinlichkeit, dass eine Schwachstelle innerhalb der nächsten 30 Tage ausgenutzt wird**. Es beantwortet damit die Frage, die [CVSS](#cvss-40) offen lässt.

- **Ausgabewerte:** Eine Wahrscheinlichkeit zwischen 0 und 1 sowie ein Perzentil-Rang relativ zu allen bewerteten CVEs. Das Modell (aktuell v4) wird **täglich** neu berechnet und speist sich aus Exploit-Code-Verfügbarkeit, Scanner-/Honeypot-Telemetrie und Schwachstellen-Metadaten.
- **Kernaussage:** Die Verteilung ist extrem schief, nur ein einstelliger Prozentsatz aller CVEs erreicht nennenswerte Werte. Eine Priorisierung nach EPSS deckt bei gleichem Aufwand deutlich mehr tatsächlich ausgenutzte Schwachstellen ab als eine Priorisierung nach CVSS-Schwellwert.
- **Grenzen:** EPSS ist eine globale Aussage über das Internet, kein Aussage über das konkrete Produkt. Ein Gerät ohne exponierte Netzwerkdienste ist von einem hohen EPSS-Wert unter Umständen gar nicht betroffen, diese Einordnung leistet erst [VEX](#vex--openvex) bzw. [SSVC](#ssvc).
- **Praxis:** Der Wert ist volatil und muss regelmäßig neu abgefragt werden; ein zum Release eingefrorener EPSS-Score ist wertlos. Sinnvoll als kontinuierlicher Feed gegen die SBOM-Datenbank.

Siehe auch: [CISA KEV](#cisa-kev), [Maintenance](./linux/Maintenance.md)

## G

### Grype

**[Grype](https://github.com/anchore/grype)** (Anchore, Apache-2.0) ist ein Schwachstellen-Scanner für Container-Images, Dateisysteme und [SBOMs](./compliance/SBOM.md), Gegenstück zum Katalogisierer **Syft**.

- **Stärke:** Distributionsspezifische Feeds mit Backport-Bewusstsein (Debian Security Tracker, Ubuntu CVE Tracker, Red Hat Security Data API, Alpine SecDB und weitere), dazu [EPSS](#epss) und [CISA KEV](#cisa-kev) eingebaut und [OpenVEX](#vex--openvex) als Eingabe.
- **Grenze für Yocto:** Es gibt keinen Yocto-Provider, und ein Yocto-Image trägt in der Regel keine Paketdatenbank. Ein Verzeichnis- oder Image-Scan liefert dort ein sauber aussehendes, aber unvollständiges Ergebnis. Verwertbar ist nur der Scan des Build-Zeit-SBOMs zusammen mit dem nach OpenVEX konvertierten VEX-Manifest.
- **Rolle:** Zweitscanner für den Cross-Check gegen `sbom-cve-check` sowie Werkzeug für die Applikationsschicht. Auf einer Debian-Basis kehrt sich das um, dort ist Grype das naheliegende Primärwerkzeug.
- **Praxis:** `db.auto-update: false` und explizites `grype db import`, sonst ist der Datenstand eines Ergebnisses unbekannt und der Lauf nicht wiederholbar.

Siehe auch: [Grype](./linux/Grype.md), [Referenz-Setup Yocto](./linux/Reference_Yocto.md), [Debian LTS / ELTS](#debian-lts--elts)

## H

### Homologation

**Homologation** (auch *Typgenehmigung* bzw. *Type Approval*) bezeichnet im Automotive-Umfeld den behördlichen Zulassungsprozess, in dem nachgewiesen wird, dass ein Fahrzeugtyp, ein System oder eine Komponente die gesetzlichen Anforderungen des jeweiligen Zielmarktes erfüllt. Erst nach erfolgreicher Homologation darf ein Fahrzeug in einem Markt in Verkehr gebracht werden.

- **Rechtsrahmen EU/UNECE:** In Europa erfolgt die Homologation über die EU-Gesamtfahrzeug-Typgenehmigung (*Whole Vehicle Type Approval*, [Verordnung (EU) 2018/858](https://eur-lex.europa.eu/legal-content/DE/TXT/?uri=CELEX%3A32018R0858)) sowie über die [UNECE-Regelungen](https://unece.org/transport/vehicle-regulations) (UN-R). Die Genehmigung wird von einer Typgenehmigungsbehörde (in Deutschland dem [KBA](https://www.kba.de/)) auf Basis von Prüfungen eines Technischen Dienstes erteilt.
- **Abweichende Verfahren:** In den USA gilt statt einer behördlichen Vorabgenehmigung die Selbstzertifizierung gegen die [FMVSS](https://www.nhtsa.gov/laws-regulations/fmvss) mit nachgelagerter Marktüberwachung durch die NHTSA. China (CCC), Japan und weitere Märkte haben eigene Verfahren.
- **Software-Relevanz:** Für software-definierte Fahrzeuge sind insbesondere [UN-R 155](https://unece.org/transport/documents/2021/03/standards/un-regulation-no-155-cyber-security-and-cyber-security) (Cyber Security Management System, CSMS) und [UN-R 156](https://unece.org/transport/documents/2021/03/standards/un-regulation-no-156-software-update-and-software-update) (Software Update Management System, SUMS) maßgeblich. Sie machen Prozesse für Cybersecurity und Over-the-Air-Updates zur Voraussetzung der Typgenehmigung, Änderungen an Fahrzeugsoftware können damit homologationsrelevant sein und eine erneute Genehmigung erfordern.
- **Abgrenzung:** Homologation ist ein regulatorischer Zulassungsnachweis gegenüber einer Behörde und damit zu unterscheiden von Prozessreife-Assessments (ASPICE) und Sicherheitsnormen wie [ISO 26262](./compliance/Standards.md), die zwar in die Argumentation einfließen, aber selbst keine Marktzulassung erteilen.

Siehe auch: [Standards](./compliance/Standards.md)

## I

### IPsec

**IPsec** sichert auf der IP-Schicht und ist damit für die Anwendung transparent. Es besteht aus den Paketformaten (**ESP**, historisch auch AH) und dem Schlüsselaustausch (**IKE**).

- **Betriebsarten:** *Transport-Mode* behält den originalen IP-Header und schützt nur die Nutzlast, geeignet zwischen zwei Endsystemen. *Tunnel-Mode* kapselt das gesamte Paket in einen neuen äußeren IP-Header und ist der Regelfall für Gateway-zu-Gateway und Remote-Access.
- **ESP** (Protokollnummer 50) leistet Vertraulichkeit, Integrität und Replay-Schutz, heute mit AEAD-Verfahren (AES-GCM, ChaCha20-Poly1305). **AH** sichert zusätzlich Teile des äußeren IP-Headers, ist dadurch mit NAT unvereinbar und in neuen Entwürfen nicht mehr in Gebrauch.
- **IKEv2** (RFC 7296) ist ein eigenständiges Protokoll, nicht eine Version 2 von IKEv1; **IKEv1 ist mit RFC 9395 (2023) für überholt erklärt**. Ältere Literatur, die ISAKMP-Phasen als aktuellen Stand beschreibt, ist an diesem Punkt veraltet.
- **NAT-Traversal:** ESP kennt keine Ports, deshalb wird hinter NAT auf UDP 4500 gekapselt (RFC 3948), mit Keepalives gegen den Ablauf des NAT-Mappings.
- **Linux:** Die SAs und Policies liegen im **XFRM**-Framework des Kernels (`ip xfrm state`, `ip xfrm policy`), die übliche Implementierung ist strongSwan mit `swanctl`.

Siehe auch: [VPN, IPsec und WireGuard](./linux/VPN_WireGuard.md), [WireGuard](#wireguard), [Zero Trust / ZTNA](#zero-trust--ztna)

## O

### OTA-Update

**Over-the-Air-Updates** sind der Auslieferungsweg, ohne den Schwachstellenmanagement wirkungslos bleibt: SBOM, VEX und Triage erzeugen Wissen, aber erst das Update verändert den Zustand eines Geräts im Feld.

- **Regulatorisch nicht optional:** CRA Anhang I Teil II verlangt Sicherheitsupdates unverzüglich, kostenlos und getrennt von Funktionsupdates; UN-R156 macht das SUMS zur Genehmigungsvoraussetzung; FDA §524B verlangt die Fähigkeit zur sicheren Auslieferung von Patches.
- **Verfahren:** A/B-Redundanz mit Bootloader-Umschaltung und Boot-Zähler ist der Embedded-Standard, weil atomar und rückrollbar. Paketbasierte Updates im laufenden System sind für Produktgeräte ungeeignet, weil der resultierende Zustand nicht mehr eindeutig ist.
- **Der Kanal ist selbst Angriffsfläche:** Signatur des Bundles gegen einen im Secure Boot verankerten Vertrauensanker, nicht nur TLS auf der Strecke; Anti-Rollback über einen monotonen Versionszähler; im Automotive-Umfeld **Uptane** als Sicherheitsmodell gegen Einfrieren und inkonsistente Versionsmengen.
- **Kennzahl:** Nicht „Fix verfügbar", sondern die Zeit von der Bewertung bis zur Abdeckung eines definierten Flottenanteils. Die Flotte konvergiert nie vollständig, deshalb sind dauerhaft mehrere Stände zu versorgen.
- **Ohne OTA** verschiebt sich die Antwort auf Schwachstellen fast sofort zu kompensierenden Maßnahmen, weil jeder Fix einen Serviceeinsatz bedeutet.

Siehe auch: [Referenz-Setup Yocto](./linux/Reference_Yocto.md), [Maintenance](./linux/Maintenance.md), [Wartungsklippe](#wartungsklippe)

## R

### RXSWIN

Die **Regulation X Software Identification Number** kennzeichnet nach **UN-R156** die typgenehmigungsrelevanten Softwarestände eines Fahrzeugs.

- **Funktion:** Sie macht maschinell prüfbar, welcher Softwarestand Teil der Typgenehmigung ist. Ändert ein Update einen genehmigungsrelevanten Parameter, ist die RXSWIN fortzuschreiben und die Typgenehmigung zu erweitern.
- **Der eigentliche Hebel für die Wartung:** Ein Update, das keinen genehmigungsrelevanten Parameter berührt, löst keine erneute Genehmigungshandlung aus. Daraus folgt die Entwurfsregel, genehmigungsrelevante Funktionen und Sicherheitswartung so zu trennen, dass ein Security-Release nie beides berührt.
- **Grenze der Freistellung:** Sie trägt für eng begrenzte Backports auf unveränderter Basis, nicht für einen Wechsel von Kernel-Reihe, Distributionslinie, Toolchain oder `libc`. Genau das macht Basiswechsel in der Wartungsphase praktisch unfinanzierbar.
- **Medizintechnik-Gegenstück:** die Abgrenzung der wesentlichen Änderung bzw. die FDA-Leitlinie dazu, wann eine Softwareänderung eine neue 510(k)-Einreichung auslöst.

Siehe auch: [Homologation](#homologation), [Referenz-Setup Yocto](./linux/Reference_Yocto.md), [OTA-Update](#ota-update)

## S

### SASE

**Secure Access Service Edge** (Begriff von Gartner, August 2019) bezeichnet die Zusammenführung von WAN- und Sicherheitsfunktionen zu einem einzigen, aus der Cloud erbrachten Dienst. Durchgesetzt wird nicht mehr im eigenen Rechenzentrum, sondern in den *Points of Presence* (PoP) des Anbieters nahe am Nutzer oder Standort; die Richtlinie hängt an der Identität, nicht am Netzanschluss.

- **Bestandteile:** netzseitig SD-WAN, Routing, WAN-Optimierung und QoS; sicherheitsseitig [SSE](#sse) mit SWG, CASB, [ZTNA](#zero-trust--ztna), FWaaS und DLP. Kurzformel: SASE = SSE + Netzwerkschicht.
- **Was ein Plattformvertrag ist:** kein Kauf einzelner Appliances, sondern ein Abonnement auf die Plattform eines Anbieters, in der Regel pro Nutzer und Jahr, mit modulweiser Freischaltung der Funktionen. Der Anbieter betreibt die Kontrollebene, die PoPs und die Regelverteilung; der Kunde konfiguriert Richtlinien. Laufzeiten von drei Jahren mit Mindestnutzerzahlen sind der Normalfall. Genau dieses Vertragsmodell ist der Grund, warum [ZTNA](#zero-trust--ztna) kaum noch einzeln beschafft wird: es kommt als Modul einer ohnehin gekauften Plattform mit.
- **Was der Vertrag mit einschließt:** den Datenpfad. Der Verkehr wird beim Anbieter terminiert und bei aktiver TLS-Inspektion auch entschlüsselt. Das macht Auftragsverarbeitung, PoP-Standorte, Protokollierungsumfang und Aufbewahrungsfristen zu Vertragsgegenständen und nicht zu Betriebsdetails; die Mitbestimmung ist wegen der Nutzungsprotokolle regelmäßig berührt.
- **Grenzen:** Bindung an einen Anbieter, weil Richtlinienmodell, Agent und Identitätsanbindung nicht portierbar sind; Verfügbarkeit der Plattform wird zum Single Point of Failure für den gesamten Anwendungszugriff; Abrechnung pro Nutzer passt nicht auf Maschinen und Anlagen.
- **Relevanz für Embedded und OT:** Für Geräte ohne Nutzer und ohne Anbieter-Agent gibt es meist keine tragfähige Lizenz- und Anbindungsform. Diese Verkehre bleiben beim L3-Tunnel ([IPsec](#ipsec), [WireGuard](#wireguard)) mit eigener Durchsetzung am Gateway, während der Nutzerzugriff über die Plattform läuft.

Siehe auch: [Zero Trust](./network/Zero_Trust.md), [Zero Trust und die NCP-Lösung](./network/Zero_Trust_NCP.md), [SSE](#sse), [Zero Trust / ZTNA](#zero-trust--ztna)

### SSE

**Security Service Edge** (Gartner, 2021) ist der Sicherheitsteil von [SASE](#sase) ohne dessen Netzwerkfunktionen. Der Begriff wurde nachgereicht, weil die meisten Beschaffungen Sicherheits- und WAN-Verträge nicht gemeinsam vergeben.

- **Kernfunktionen:** Secure Web Gateway (SWG) für den Internetverkehr, Cloud Access Security Broker (CASB) für SaaS-Nutzung und [ZTNA](#zero-trust--ztna) für den Zugriff auf interne Anwendungen. Reifere Plattformen ergänzen DLP, Remote Browser Isolation, FWaaS und Verhaltensanalyse.
- **Abgrenzung zu SASE:** SD-WAN, Transport und Standortanbindung bleiben beim bestehenden Netzanbieter. Das ist der übliche Einstieg, weil ein laufender WAN-Vertrag nicht vorzeitig abgelöst werden muss.
- **Vertraglich** gilt dasselbe wie bei SASE: Abonnement pro Nutzer, modulweise Freischaltung, Datenpfad und Protokollierung beim Anbieter. Ein späterer Ausbau zu SASE ist beim selben Anbieter ein Modulzukauf, bei einem Wechsel dagegen eine Neuimplementierung.
- **Einordnung:** SSE ist eine Produktkategorie der Analystenwelt, keine Architektur. Sie liefert Durchsetzungspunkte, aber nicht das Modell nach [SP 800-207](#zero-trust--ztna); Identitätsverwaltung, Gerätezustandsbewertung und kontinuierliche Auswertung sind weiterhin selbst zu stellen.

Siehe auch: [Zero Trust](./network/Zero_Trust.md), [SASE](#sase), [Zero Trust / ZTNA](#zero-trust--ztna)

### SSVC

**[Stakeholder-Specific Vulnerability Categorization](https://www.cisa.gov/stakeholder-specific-vulnerability-categorization-ssvc)** (CERT/CC und CISA) ersetzt den numerischen Score durch einen **Entscheidungsbaum**, der zu einer Handlungsempfehlung statt zu einer Zahl führt. SSVC ist damit kein Bewertungs-, sondern ein Priorisierungsverfahren.

- **Ergebniskategorien** (CISA-Baum): `Track`, `Track*`, `Attend`, `Act`. Jede Kategorie ist mit einer erwarteten Reaktionszeit hinterlegt.
- **Entscheidungspunkte:** *Exploitation* (gespeist aus [CISA KEV](#cisa-kev) und Exploit-Verfügbarkeit), *Automatable*, *Technical Impact* und *Mission & Well-being Impact*. Die Bäume sind stakeholder-spezifisch: Hersteller (*Supplier*), Betreiber (*Deployer*) und Koordinator bewerten dieselbe CVE unterschiedlich.
- **Vorteil für Embedded:** Der Baum macht produktspezifische Annahmen (kein Multi-User-Betrieb, deaktivierte Subsysteme, keine Netzexposition) zu **dokumentierten Entscheidungspunkten**. Genau das ist die auditfähige, risikobasierte Begründung, die eine reine CVSS-Schwellwert-Policy nicht liefern kann.
- **Praxis:** Der Baum wird einmal produktspezifisch festgelegt und dann konsistent angewendet; die Nachvollziehbarkeit der Entscheidung ist gegenüber Prüfern der eigentliche Nutzen. [CVSS](#cvss-40), [EPSS](#epss) und KEV liefern die Eingangswerte, SSVC die Entscheidung.

Siehe auch: [Maintenance](./linux/Maintenance.md)

## V

### VEX / OpenVEX

**VEX** (*Vulnerability Exploitability eXchange*) ist ein maschinenlesbares Sicherheitsstatement, mit dem ein Hersteller zu einer konkreten Schwachstelle in einer konkreten Produktversion angibt, **ob das Produkt tatsächlich betroffen ist**. VEX ergänzt die [SBOM](./compliance/SBOM.md): Die SBOM sagt, *was* enthalten ist, VEX sagt, *was davon ausnutzbar ist*. Damit werden die typischen Falsch-Positiven reduziert, die entstehen, wenn Scanner allein anhand von Paketversionen (purl/CPE) gegen CVE-Datenbanken matchen, etwa bei Backports, Vendor-Patches oder nicht einkompilierten Codepfaden.

- **Statuswerte:** `not_affected`, `affected`, `fixed`, `under_investigation`.
- **Begründungen** (nur bei `not_affected` erforderlich): `component_not_present`, `vulnerable_code_not_present`, `vulnerable_code_not_in_execute_path`, `vulnerable_code_cannot_be_controlled_by_adversary`, `inline_mitigations_already_exist`.
- **Formate:**
  - [CSAF 2.0](https://oasis-open.github.io/csaf-documentation/) VEX-Profil (OASIS): das umfassendste Format, in Deutschland vom BSI favorisiert.
  - [CycloneDX](https://cyclonedx.org/capabilities/vex/) VEX: kann in die SBOM eingebettet oder als eigenständiges Dokument geführt werden.
  - **[OpenVEX](https://github.com/openvex/spec)** (OpenSSF): bewusst minimales, JSON-LD-basiertes Format, das ausschließlich die VEX-Kernaussage abbildet und keine Advisory-Struktur mitbringt. Dokumente sind klein, versioniert (`@id`, `version`, `timestamp`), gut aus dem Build heraus generierbar und werden von Werkzeugen wie `vexctl`, Trivy und Grype gelesen. In der Praxis das pragmatische Format für automatisch erzeugte Aussagen, während CSAF für die formale Kommunikation nach außen dient.
- **Herkunft:** Ursprünglich aus der NTIA-SBOM-Initiative, fortgeführt durch die [CISA VEX Working Group](https://www.cisa.gov/resources-tools/resources/minimum-requirements-vulnerability-exploitability-exchange-vex).
- **Regulatorischer Bezug:** Der [Cyber Resilience Act](./compliance/SBOM.md) schreibt VEX nicht namentlich vor, setzt aber Schwachstellenbewertung und kurze Meldefristen (24 h/72 h/14 Tage ab 11.09.2026) voraus. Ohne vorbereitete VEX-Aussagen ist das bei Embedded-Images mit 1.000+ Paketen kaum zu halten. Die BSI TR-03183-2 adressiert VEX explizit als Begleitdokument zur SBOM.
- **Praxis:** VEX-Aussagen sind versions- und produktspezifisch und müssen pro Release neu erzeugt bzw. fortgeschrieben werden; ein einmal erstelltes VEX-Dokument veraltet mit jedem Build.
- **Abgrenzung:** VEX beantwortet die Frage *„betrifft mich das?"* und ist damit die produktspezifische Ergänzung zu den generischen Größen [CVSS 4.0](#cvss-40) (Schwere), [EPSS](#epss) (Ausnutzungswahrscheinlichkeit) und [CISA KEV](#cisa-kev) (belegte Ausnutzung); die Entscheidung daraus trifft [SSVC](#ssvc).

Siehe auch: [SBOM](./compliance/SBOM.md), [Maintenance](./linux/Maintenance.md)

## W

### Wartungsklippe

Die **Wartungsklippe** bezeichnet den Zustand, in dem ein Sicherheitsfix auf der eingefrorenen Basis nicht mehr rückportierbar ist und ein Upgrade gleichzeitig ausscheidet.

- **Warum sie entsteht:** In Automotive und Medizintechnik ist ein Wechsel der Distributionslinie oder Kernel-Reihe in der Wartungsphase meist ausgeschlossen, wegen der Zulassungskosten (siehe [RXSWIN](#rxswin)), wegen Hardwaregrenzen (Zeitbudget systemkritischer Funktionen, feste Flash-Slot-Größen) und weil ein Hardwaretausch im Feld nur bei teuren Kleinserien wirtschaftlich ist. Die Basis bleibt damit über die gesamte Produktlebensdauer eingefroren.
- **Verlauf:** Die Rückportierbarkeit sinkt mit dem Alter der Basis und mit wachsendem Abstand zum Upstream-Stand. Ein großer Downstream-Patchbestand beschleunigt das erheblich.
- **Frühindikatoren:** Patch-Bestand je Rezept, Abstand zur Flash-Slot-Grenze, Abstand zum validierten Zeitbudget.
- **Umgang:** Nicht als Ausnahme behandeln, sondern als geplanten Zustand. Ab der Mitte des Lebenszyklus ist die Antwort auf eine Schwachstelle überwiegend eine kompensierende Maßnahme (Funktion abschalten, Schnittstelle sperren, Gerät netzseitig isolieren oder segmentieren) mit dokumentierter Risikoakzeptanz, nicht ein Patch. Das gehört gegenüber Kunden und Prüfern von Anfang an so vertreten.

Siehe auch: [Referenz-Setup Yocto](./linux/Reference_Yocto.md), [CIP / SLTS](#cip--slts), [OTA-Update](#ota-update), [SSVC](#ssvc)

### WireGuard

**[WireGuard](https://www.wireguard.com/)** ist ein VPN-Protokoll auf der IP-Schicht, seit Linux 5.6 im Mainline-Kernel, mit einem bewusst reduzierten Entwurf.

- **Keine Krypto-Agilität:** Curve25519, ChaCha20-Poly1305, BLAKE2s, HKDF und SipHash sind fest verdrahtet. Das eliminiert Downgrade-Angriffe und Aushandlungsfehler, verhindert aber die Nutzung vorhandener AES-Beschleuniger und kollidiert mit Vorgaben, die bestimmte zertifizierte Verfahren fordern.
- **Handshake** nach Noise_IKpsk2, mit optionalem Pre-Shared Key als Härtung. Roaming ist eingebaut, die äußere Adresse wird aus dem letzten gültig authentisierten Paket übernommen.
- **Cryptokey Routing:** Die `AllowedIPs` eines Peers sind zugleich Routing- und Zugriffsentscheidung. Das hält die Konfiguration klein, verlagert aber jede feinere Zugriffssteuerung nach außen.
- **Kein PKI-Modell:** Peers werden über rohe öffentliche Schlüssel identifiziert, ohne Zertifikate, Sperrlisten oder Ablauf. Ein kompromittierter Schlüssel wird nur dadurch entfernt, dass er aus der Peer-Liste jedes Gegenübers verschwindet. Für Flotten mit Lebenszyklusverwaltung ist das der entscheidende Nachteil gegenüber [IPsec](#ipsec).
- **Einsatzentscheidung:** WireGuard, wo beide Enden unter eigener Kontrolle stehen und Durchsatz auf schwacher Hardware zählt; IPsec, wo Fremdgegenstellen, Zertifikatslebenszyklus oder regulatorische Vorgaben im Spiel sind.

Siehe auch: [VPN, IPsec und WireGuard](./linux/VPN_WireGuard.md), [IPsec](#ipsec)

## Z

### Zero Trust / ZTNA

**[NIST SP 800-207](https://csrc.nist.gov/pubs/sp/800/207/final)** „Zero Trust Architecture" (August 2020) beschreibt kein Produkt, sondern ein Architekturprinzip: Vertrauen wird nicht aus der Netzposition abgeleitet, jede Zugriffsentscheidung ist einzeln, kontextabhängig und für die kleinstmögliche Ressource zu treffen.

- **Kernkomponenten:** *Policy Engine* (trifft die Entscheidung), *Policy Administrator* (setzt sie um), beide zusammen der *Policy Decision Point*, sowie der *Policy Enforcement Point* im Datenpfad.
- **Umsetzungsansätze:** identitätsgetriebene Steuerung, Mikrosegmentierung, netzbasierte Ansätze mit Software Defined Perimeter. **SP 800-207A** (2023) überträgt das Modell auf cloud-native Anwendungen in Multi-Cloud-Umgebungen.
- **ZTNA ist kein NIST-Begriff.** Er stammt aus der Analystenwelt und bezeichnet eine Produktkategorie, die einen Teil des Modells umsetzt: vermittelten Zugriff auf einzelne Anwendungen. Ein gekauftes ZTNA-Gateway erfüllt SP 800-207 nicht, weil Identitätsverwaltung, Gerätezustandsbewertung, Protokollierung und kontinuierliche Auswertung dazugehören.
- **Abgrenzung zum VPN:** Ein VPN gewährt Netzzugang für die Dauer der Tunnelsitzung, ZTNA Zugriff auf eine benannte Anwendung mit Neubewertung je Anfrage. **Verdrängt** wird damit das Remote-Access-VPN als pauschaler Netzzugang. **Nicht ersetzt** werden Transportschutz und Site-to-Site: Zwei Standorte, Maschinennetze und Geräte ohne Identitätsmodell brauchen weiterhin einen L3-Tunnel.
- **Für Embedded und OT** ist die realistische Zielarchitektur kombiniert: L3-Tunnel als Transport, Geräteidentität aus der PKI als Authentisierungsgrundlage, feingranulare Autorisierung am Gateway statt am Netzrand, Mikrosegmentierung statt eines flachen Anlagennetzes hinter dem Tunnelendpunkt.

Siehe auch: [Zero Trust](./network/Zero_Trust.md), [VPN, IPsec und WireGuard](./linux/VPN_WireGuard.md), [IPsec](#ipsec), [SASE](#sase), [SSE](#sse), [Wartungsklippe](#wartungsklippe)
