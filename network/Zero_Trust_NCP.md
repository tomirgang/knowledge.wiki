# Zero Trust und die NCP-Lösung

## Einordnung

Zero Trust ist ein Architekturprinzip, kein Produkt. Diese Seite fasst das Modell zusammen und ordnet die Produkte der NCP engineering GmbH darin ein. Die protokollnahe Vertiefung zu IPsec, IKEv2, PKI und der Abgrenzung ZTNA gegen VPN steht in [VPN, IPsec und WireGuard](../linux/VPN_WireGuard.md); die Kurzdefinition im [Glossary](../Glossary.md#zero-trust--ztna).

## Zero Trust

### Grundidee

Das Perimetermodell teilt Netze in „innen, vertrauenswürdig" und „außen, nicht vertrauenswürdig". Wer den Perimeter passiert hat, etwa über einen VPN-Tunnel, bewegt sich weitgehend frei. Genau diese laterale Bewegung nach einem kompromittierten Endgerät ist der Hebel der meisten Angriffsketten.

Zero Trust ersetzt die Ortsannahme durch eine Prüfannahme: kein implizites Vertrauen aus Netzposition, IP-Adresse oder erfolgreichem Tunnelaufbau. Jeder Zugriff auf jede Ressource wird einzeln autorisiert, anhand von Identität, Gerätezustand und Kontext.

### NIST SP 800-207

Maßgeblich ist [NIST SP 800-207](https://csrc.nist.gov/pubs/sp/800/207/final) „Zero Trust Architecture" (August 2020) mit sieben Grundsätzen, verkürzt:

1. Jede Datenquelle und jeder Dienst ist eine Ressource.
2. Kommunikation wird unabhängig vom Netzstandort abgesichert.
3. Zugriff wird pro Sitzung gewährt, nicht dauerhaft.
4. Zugriffsentscheidungen erfolgen dynamisch nach Richtlinie, einschließlich Identität, Geräteattributen und Verhaltensmerkmalen.
5. Der Zustand aller eigenen und assoziierten Geräte wird überwacht.
6. Authentifizierung und Autorisierung sind dynamisch und werden vor jedem Zugriff durchgesetzt.
7. Telemetriedaten werden gesammelt und fließen in die Richtlinien zurück.

Architektonisch trennt SP 800-207 in **Policy Engine** (Entscheidung), **Policy Administrator** (Umsetzung der Entscheidung) und **Policy Enforcement Point** (Durchsetzung im Datenpfad). Der PEP liegt zwischen Subjekt und Ressource; Datenverkehr fließt erst nach positiver Entscheidung.

### ZTNA und Abgrenzung zum VPN

**ZTNA** (Zero Trust Network Access) ist die Produktkategorie für den Fernzugriff, ein Analystenbegriff und kein NIST-Begriff.

| Merkmal        | Klassisches VPN                | ZTNA                                              |
| -------------- | ------------------------------ | ------------------------------------------------- |
| Granularität   | Netzsegment, Routen, IP-Bereich | einzelne Anwendung oder Ressource                 |
| Sichtbarkeit   | Client sieht erreichbare Netze | Ressourcen ohne Autorisierung unsichtbar          |
| Vertrauensdauer | Lebensdauer des Tunnels        | pro Sitzung, teils pro Anfrage neu bewertet       |
| Gerätezustand  | optional, meist nur beim Aufbau | fortlaufender Eingangswert der Entscheidung       |
| Topologie      | Client zieht sich ins Netz     | Broker vermittelt, Ressource verbindet ausgehend  |

Zwei Bauformen sind verbreitet:

- **service-initiiert:** Ein Connector in der Ressourcenzone baut eine ausgehende Verbindung zum Broker auf. Es sind keine eingehenden Ports nötig.
- **endpoint-initiiert:** Ein Agent auf dem Endgerät verbindet zum Broker. Näher am VPN-Modell.

Bekannte Umsetzung in der Praxis ist Googles BeyondCorp: kein Perimeter, Zugriff ausschließlich über Gerätezertifikat, Nutzeridentität und einen Access-Proxy.

### Einordnung in SASE und SSE

**SASE** verbindet Netzwerkfunktionen (SD-WAN) mit Sicherheitsfunktionen aus der Cloud. **SSE** ist der Sicherheitsteil davon, typischerweise ZTNA plus Secure Web Gateway plus CASB. ZTNA ist damit ein Baustein, nicht das Ganze.

### Grenzen und häufige Fehler

- Zero Trust ist nicht kaufbar. Jeder Anbieter, der „Zero Trust" als Produktnamen führt, deckt einen Ausschnitt ab.
- Die Qualität hängt an der Identitätsinfrastruktur. Ohne saubere Verzeichnisdaten, MFA und Gerätezertifikate fehlen der Policy Engine belastbare Eingangsdaten.
- Der Broker wird zum zentralen Angriffsziel und zum Single Point of Failure. Kompromittierung der Policy Engine hebt das Modell auf.
- Protokolle, die nicht anwendungsbewusst vermittelt werden können (SMB, proprietäre Industrieprotokolle, Multicast, aktive Rückkanäle), erzwingen weiterhin Netzwerktunnel und damit Ausnahmen.
- Migrationen scheitern regelmäßig an fehlender Ressourceninventarisierung. Ohne Wissen darüber, welche Anwendungen existieren und wer sie legitim braucht, lassen sich keine Regeln formulieren.

## NCP

### Hersteller

NCP engineering GmbH, Nürnberg, mit Nordamerika-Sitz in Clearwater, Florida, entwickelt seit über 35 Jahren Software für gesicherte Fernzugriffe. Technischer Kern ist ein vollständig eigenentwickelter IPsec-Stack mit zentraler Verwaltung. Zero Trust ist bei NCP eine Erweiterung dieses VPN-Kerns, keine Neuentwicklung nach dem Broker-Modell.

### Produktbausteine

| Bereich       | Komponente                                     | Rolle                                                                   |
| ------------- | ---------------------------------------------- | ----------------------------------------------------------------------- |
| Client        | NCP Secure Enterprise Client                   | zentral verwalteter Client für Windows, macOS, Linux, iOS, Android      |
| Client        | NCP Secure Entry Client                        | Einzelplatzvariante ohne zentrales Management                           |
| Client        | NCP Exclusive Remote Access Client             | Betrieb an Gateways anderer Hersteller                                  |
| Client        | NCP Authenticator App                          | zweiter Faktor                                                          |
| Gateway       | NCP Secure Enterprise VPN Server               | IPsec-Gateway, auch virtualisiert und in Hochverfügbarkeit              |
| Management    | NCP Secure Enterprise Management (SEM)         | zentrale Komponente mit RADIUS-Server und eigener Zertifikatsverwaltung |
| Authentisierung | NCP Advanced Authentication                  | MFA, im Lieferumfang unter anderem SMS-basiert                          |
| VS-NfD        | NCP VS GovNet Connector, NCP Secure VPN GovNet Box | zugelassene Software- bzw. Hardwarelösung für Verschlusssachen      |

Der Betrieb erfolgt in eigenen Rechenzentren oder in IaaS-Umgebungen. Eine anbieterbetriebene PoP-Infrastruktur wie bei Cloud-SSE-Anbietern existiert nicht.

### Zero-Trust-relevante Funktionen

- **Geräteauthentifizierung** über Maschinenzertifikate, damit private oder unbekannte Geräte keinen Zugang erhalten.
- **Endpoint Policy Enforcement:** Prüfung von Virenschutz, Betriebssystemstand, laufenden Diensten und Zertifikaten vor Zugriffsgewährung, mit Quarantänezustand bei Verstoß.
- **Mehrfaktor-Authentifizierung** über NCP Advanced Authentication, dazu Benutzerzertifikate.
- **Dynamische Personal Firewall** auf dem Endgerät, zentral vorgegeben und für den Nutzer nicht abschaltbar, mit Friendly Net Detection zur Unterscheidung vertrauenswürdiger und fremder Netze.
- **Granulare Zugriffsregeln** pro Nutzergruppe und Nutzer über SEM, rollenbasiert über frei definierbare Gruppen.
- **VPN Path Finder:** Fallback des IPsec-Verkehrs auf TCP/443, wenn restriktive Fremdnetze IKE oder ESP blockieren.
- **Automatisierte Verteilung** von Konfiguration, Zertifikaten und Client-Updates über eine Konsole.

### Behördenzulassungen

NCP verfügt über BSI-Zulassungen für Verschlusssachen. Relevant sind der **NCP VS GovNet Connector** (Software für Windows) und die **NCP Secure VPN GovNet Box** (Hardware), zugelassen für VS-NUR FÜR DEN DIENSTGEBRAUCH sowie für RESTREINT UE/EU RESTRICTED und NATO RESTRICTED. Das ist ein Alleinstellungsmerkmal gegenüber den großen Cloud-ZTNA-Anbietern, deren Betriebsmodell für diese Einstufungen nicht zugelassen ist.

### Bewertung gegen SP 800-207

| Grundsatz                                  | Umsetzung bei NCP                                                                          |
| ------------------------------------------ | ------------------------------------------------------------------------------------------ |
| Absicherung unabhängig vom Netzstandort    | erfüllt, IPsec-Tunnel plus zentral erzwungene Endgeräte-Firewall                            |
| starke Identität für Nutzer und Gerät      | erfüllt, Maschinen- und Benutzerzertifikate aus eigener PKI, MFA                            |
| Gerätezustand als Entscheidungsgrundlage   | teilweise, Endpoint Policy Check ist verbindungsbezogen, keine laufende Neubewertung        |
| Zugriff pro Sitzung auf kleinste Ressource | nicht erfüllt, Durchsetzung auf Netzebene über Firewallregeln und Routen                    |
| Ressourcen ohne Autorisierung unsichtbar   | nicht erfüllt, kein anwendungsbewusster Broker pro Ressource                                |
| dynamische Autorisierung vor jedem Zugriff | teilweise, Prüfung im Wesentlichen beim Verbindungsaufbau                                   |
| Telemetrie und Rückkopplung in die Policy  | teilweise, zentrale Protokollierung vorhanden, keine adaptive Risikobewertung               |

Weitere Einschränkungen: Der Ansatz ist agentbasiert und endpoint-initiiert. Nicht verwaltete Geräte, Zugriffe Dritter und reine Browserzugriffe ohne Client sind schlecht abgedeckt. Latenz und Skalierung hängen an der eigenen Gateway-Infrastruktur.

### Einsatzprofil

**Passend** für Organisationen mit verwaltetem Gerätebestand, Anforderung an Datenhoheit oder VS-Einstufung, heterogenen Client-Betriebssystemen und Bedarf an einem gehärteten, zertifizierten IPsec-Stack.

**Nicht ausreichend** für anwendungsgranularen Zugriff nicht verwalteter Geräte, Auftragnehmer und SaaS-Landschaften. Dafür ist zusätzlich ein SSE-Baustein nötig.

Für Embedded und OT bleibt die realistische Zielarchitektur kombiniert: L3-Tunnel als Transport, Geräteidentität aus der PKI als Authentisierungsgrundlage, feingranulare Autorisierung am Gateway statt am Netzrand, Mikrosegmentierung statt eines flachen Anlagennetzes hinter dem Tunnelendpunkt.

## Belegerlage

Die Wissensdatenbank enthält zu Zero Trust, ZTNA und NCP kein Dokument. Belegt sind nur die zugrunde liegenden IPsec- und VPN-Grundlagen, auf denen die NCP-Produkte aufsetzen:

- *Technik der IP-Netze*, Badach/Hoffmann, 5. Auflage 2022: Abschnitt 6.4 „IP Security Protocol (IPsec)", S. 380 (AEAD-Verfahren AES-GCM und ChaCha20-Poly1305), Abschnitt 13.4 „Virtual Private Networks (VPN)", S. 787 ff.
- *Hacking*, Amberg/Schmid, 2020: Abschnitt 4.3.1 „Virtual Private Networks (VPN)", S. 137 ff., „Transportmodus versus Tunnelmodus", S. 199.

Alles Übrige beruht auf Modellwissen und auf einer Prüfung der Herstellerangaben:

- [Zero Trust Security from NCP](https://www.ncp-e.com/en/solutions/zero-trust)
- [NCP Remote Access VPN, Übersicht](https://www.ncp-e.com/en)
- [NCP Remote Access VPN Management](https://www.ncp-e.com/en/products/centrally-managed-vpn-solution/management)
- [NCP Clients für Windows, macOS, Linux, iOS und Android](https://www.ncp-e.com/en/products/centrally-managed-vpn-solution/managed-clients)
- [NCP Cloud VPN](https://www.ncp-e.com/en/solutions/cloud-vpn)
- [NCP engineering GmbH, Profil](https://www.nik-nbg.de/netzwerk/mitglieder/ncp-engineering-gmbh/)

Stand der Prüfung: 18.08.2026.

Siehe auch: [RADIUS](./RADIUS.md), [VPN, IPsec und WireGuard](../linux/VPN_WireGuard.md), [Glossary](../Glossary.md)
