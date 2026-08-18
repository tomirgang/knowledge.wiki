# Zero Trust

## Grundlagen

Referenz ist NIST SP 800-207 (2020). Kernannahme: Netzstandort begründet kein Vertrauen. Jeder Zugriff auf eine einzelne Ressource wird pro Anfrage autorisiert, auf Basis von Identität, Geräteposture, Kontext und Risikosignalen.

Logische Aufteilung:

- **PDP (Policy Decision Point)**: Policy Engine plus Policy Administrator, trifft die Entscheidung
- **PEP (Policy Enforcement Point)**: setzt sie im Datenpfad durch (Proxy, Sidecar, Agent, Gateway)
- Trennung von Control Plane und Data Plane
- Eingangsdaten: IdP, MDM/EDR, CMDB, Threat Intel, SIEM

Praktische Umsetzungsvarianten laut NIST: Enhanced Identity Governance, Mikrosegmentierung, Software Defined Perimeter. Diese unterscheiden sich darin, wo der PEP sitzt.

## Technische Bausteine

- **Identität**: OIDC/SAML, phishingresistente Faktoren (FIDO2/WebAuthn, Passkeys), Conditional Access
- **Workload-Identität**: mTLS mit kurzlebigen Zertifikaten, SPIFFE/SPIRE, Service Mesh (Istio, Linkerd)
- **Geräteposture**: Attestierung über TPM, Secure Boot, Patchstand, EDR-Status; im Embedded-Umfeld über Measured Boot
- **Segmentierung**: identitätsbasierte L7-Policies statt VLAN und IP-ACL, host- oder sidecarbasiert
- **Kontinuierliche Bewertung**: Session-Revocation, CAEP/Shared Signals statt statischer Token-Lebensdauer
- **Telemetrie**: vollständige Zugriffsprotokollierung als Voraussetzung, nicht als Zusatz

## Nutzerseite

ZTNA ersetzt das klassische VPN-Modell "einmal authentisieren, dann Netzzugang". Der Zugriff wird pro Anfrage gegen Identität, Geräteposture, Standort und Verhalten geprüft, ohne das Gesamtnetz freizugeben.

Zwei Zugangsformen: Agent auf dem verwalteten Gerät, oder clientloser Browserzugang für nicht verwaltete Geräte. Verbindungsaufbau erfolgt bei Cloud-Anbietern typischerweise über Inside-out-Connectors, sodass auf Anwendungsseite keine eingehenden Firewall-Ports geöffnet werden.

Reibungspunkte in der Praxis: Latenz durch zentrale Inspektion, wiederholte Re-Authentisierung, gesperrte Geräte wegen Postureverstößen, Bruch bei Nicht-HTTP-Protokollen und Legacy-Client-Server-Anwendungen.

## Aktuelle Lösungslandschaft

Standalone-ZTNA verliert an Bedeutung, über 80 Prozent der neuen Einführungen laufen über [SASE](../Glossary.md#sase)- oder [SSE](../Glossary.md#sse)-Plattformverträge. SSE bündelt Secure Web Gateway, ZTNA und CASB, reifere Plattformen ergänzen DLP, Browser Isolation, FWaaS und Verhaltensanalyse.

Anbieterlage: Zscaler, Netskope und Palo Alto wurden im Gartner SSE Magic Quadrant als Leader geführt. Weitere relevante Optionen sind Cloudflare Access, Cisco Secure Access mit Duo-Integration und Fortinet Universal ZTNA. Cloud-only-Lieferung schließt souveräne, klassifizierte oder air-gapped Umgebungen aus, dort bleiben On-Premises-Plattformen nötig.

Trends 2026: Auflösung der Trennung zwischen Remote-ZTNA und Campus-NAC ("Universal ZTNA"), KI-gestützte Policy-Vorschläge aus beobachtetem Verhalten, wachsender Anteil browserbasierter Zugänge. VPN-Koexistenz bleibt bei Legacy-Anwendungen bestehen.

## Implementierungsseite

Maßgeblich ist NIST SP 1800-35, final seit 10.06.2025. Es entstand über vier Jahre mit 24 Industriepartnern und enthält 19 Beispielimplementierungen aus kommerziell verfügbaren Produkten, gegliedert nach einem Crawl-Walk-Run-Modell. Die Vollfassung dokumentiert Integrationen, Konfigurationen und Mappings auf CSF und SP 800-53r5.

Übliche Reihenfolge:

1. Inventar von Nutzern, Geräten, Anwendungen, Datenflüssen
2. IdP konsolidieren, phishingresistente MFA, Abschaffung lokaler Konten
3. Geräteregistrierung und Postureprüfung
4. Erste Anwendungen hinter ZTNA-PEP, VPN parallel betreiben
5. Ost-West-Segmentierung, zunächst im Monitor-Modus
6. Policies aus beobachtetem Verkehr ableiten, dann erzwingen

Häufige Fehlerquellen: Policies auf IP statt Identität, fehlende Abdeckung von Maschinen- und Dienstkonten, Bruch bei Nicht-Web-Protokollen (SSH, RDP, SMB, industrielle Protokolle), Cloud-PoP als neuer zentraler Ausfall- und Inspektionspunkt, sowie TLS-Aufbrechen mit eigener Root-CA, dessen Risiken in *Hacking* (Amberg/Schmid), S. 746, beschrieben sind.

Verbindliche Fristen existieren im US-Umfeld (CISA, DoD FY2027); in der EU wirkt NIS2 indirekt über Zugriffskontroll- und Segmentierungsanforderungen.

## Wissensdatenbank

Kein Treffer. Auch bei Suche nach neueren Titeln liefert `find_documents` nichts zum Thema; die höchstbewerteten Ergebnisse sind ein ISO-27001-Artikel (2023) und FDA-Leitlinien Medizingeräte (2026), beide ohne Zero-Trust-Bezug. `list_sources` schlug mit einem Ausführungsfehler fehl. Die Bibliothek enthält damit keinen Titel zu diesem Thema, unabhängig vom Jahr.

## Bücher

**Neuer als 2024**

- *Zero Trust in Resilient Cloud and Network Architectures*, Cisco Press, 19.05.2025, Reihe Networking Technology. Netzwerk- und Cloud-Architekturperspektive, herstellernah an Cisco-Technologien.
- *Zero Trust Sicherheit: Ein Leitfaden für Unternehmen*, Garbis/Chapman, Springer Fachmedien 2025. Einschränkung: Übersetzung von *Zero Trust Security* (Apress 2021), der Inhaltsstand entspricht 2021 und liegt vor SP 1800-35 und vor der SSE-Konsolidierung. Das Erscheinungsjahr ist irreführend.
- *Zero-Trust Learning: Applications in Modern Network Security*, Apple Academic Press, 23.09.2025. Akademischer Sammelband, kein Implementierungsleitfaden.
- *Implementing Zero Trust* (Rajput, 02/2025) und *Zero Trust For The Modern Enterprise* (10/2025) sind im Selbstverlag erschienen, ohne Fachlektorat und ohne belastbare Rezensionslage.

**Referenz**

- *Zero Trust Networks*, 2. Auflage, Gibson/Rais/Morillo/Barth, O'Reilly, erschienen Februar 2024. Behandelt Trust Engine, Policy Engine, kontextbewusste Agenten, die Migration von einem perimeterbasierten Netz in Produktion, Fallstudien sowie die Architekturen und Frameworks von NIST, CISA und DoD. Weiterhin das inhaltlich stärkste Buch zum Thema; nach 2024 ist kein gleichwertiger Ersatz erschienen.

## Primärdokumente

Für den aktuellen Stand sind Standarddokumente den Büchern voraus:

- **NIST SP 1800-35**, final 10.06.2025. Vollfassung als Webversion unter pages.nist.gov/zero-trust-architecture, mit 19 Beispielaufbauten und Konfigurationsdetails.
- **NIST SP 800-207** (2020), begriffliche Basis, weiterhin gültig.
- **DoD Zero Trust Overlays** (Juni 2024), Abbildung der ZT-Fähigkeiten auf SP 800-53-Controls, brauchbar als Prüfkatalog.
- **CISA Zero Trust Maturity Model v2** (2023), fünf Säulen mit Reifegraden, geeignet für Standortbestimmung.
- **GSA Zero Trust Architecture Technology Book** (03/2025), inklusive Buyer's Guide, beschaffungsorientiert und US-spezifisch.
