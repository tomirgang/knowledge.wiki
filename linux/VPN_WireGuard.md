# VPN, IPsec und WireGuard

## Einordnung

Ein VPN stellt eine Verbindung her, die ein entferntes Netz so erscheinen lässt, als wäre es direkt angeschlossen, üblicherweise über einen authentisierten und verschlüsselten Tunnel durch ein nicht vertrauenswürdiges Transportnetz. Die Unterscheidung nach der Schicht, auf der getunnelt wird, trägt die gesamte Bewertung:

| Ebene | Vertreter                                | Was geschützt wird         | Sichtbarkeit für die Anwendung |
| ----- | ---------------------------------------- | -------------------------- | ------------------------------ |
| L2    | L2TP, EVPN, MACsec (nur Link)            | Ethernet-Frames            | transparent                    |
| L3    | IPsec, WireGuard                         | IP-Pakete                  | transparent, Kernel-Datenpfad  |
| L4/L5 | TLS-VPN (OpenVPN, DTLS-basierte Clients) | Bytestrom im Tunnel        | Userspace-Prozess im Datenpfad |
| L7    | ZTNA-Proxy, Reverse Proxy mit mTLS       | einzelne Anwendungssitzung | Anwendung ist Teil des Modells |

Die klassische Zweiteilung nach Topologie ist Site-to-Site (Tunnel zwischen zwei Standort-Gateways) und Remote-Access (Endgerät gegen Konzentrator). Beide Muster sind protokollunabhängig, siehe *Technik der IP-Netze*, Abschnitt 13.4 „Virtual Private Networks (VPN)", S. 787.

## IPsec

IPsec sichert auf der IP-Schicht und ist damit für die Anwendung unsichtbar. Es besteht aus zwei getrennten Teilen: den Paketformaten (AH, ESP) und dem Schlüsselaustausch (IKE), siehe *Computer Networks*, Abschnitt 8.6.1 „IPsec", S. 815.

### Security Association und Policy

Grundlage ist die **Security Association (SA)**, eine unidirektionale, per SPI (Security Parameter Index) identifizierte Vereinbarung über Algorithmen, Schlüssel und Lebensdauer. Eine bidirektionale Verbindung besteht immer aus mindestens zwei SAs. Getrennt davon liegt die **Security Policy**, die festlegt, welcher Verkehr (Selektoren: Quell-/Zielnetz, Protokoll, Port) über welche SA zu behandeln ist, ob er verworfen oder ungeschützt weitergeleitet wird.

Unter Linux liegt beides im **XFRM**-Framework des Kernels, nicht im Interface-Modell:

```sh
ip xfrm state                # aktive SAs mit SPI, Algorithmen, Replay-Fenster
ip xfrm policy               # Selektoren und Richtung (in/out/fwd)
ip -s xfrm state             # Paket-/Byte-Zähler, nützlich zur Fehlersuche
```

Das erklärt die häufigste Fehlerquelle: Verkehr verschwindet, weil eine Policy greift, für die keine passende SA existiert. Ein `tcpdump` auf dem physischen Interface zeigt dann ESP-Pakete oder gar nichts, nicht den Klartext. Mit `xfrm`-Interfaces (`ip link add ipsec0 type xfrm dev eth0 if_id 42`) lässt sich der Tunnel in ein Routing-sichtbares Interface überführen, was Firewall-Regeln und Routing erheblich vereinfacht und die früher übliche Krücke aus VTI-Interfaces ersetzt.

### Transport-Mode und Tunnel-Mode

Beide Betriebsarten unterscheiden sich darin, ob der ursprüngliche IP-Header erhalten bleibt oder gekapselt wird, siehe *Technik der IP-Netze*, Abschnitt 6.4.6 „IPsec-basierte Virtuelle Private Netze", S. 378.

- **Transport-Mode:** Der originale IP-Header bleibt stehen, geschützt wird nur die Nutzlast. Einsatz zwischen zwei Endsystemen, die selbst IPsec sprechen, etwa Host-zu-Host innerhalb eines Standorts oder als innere Sicherung eines bereits bestehenden Tunnels. Overhead ist geringer, aber die Adressen liegen offen und Routing auf fremde Netze ist nicht möglich.
- **Tunnel-Mode:** Das komplette Originalpaket wird gekapselt und ein neuer äußerer IP-Header erzeugt. Das ist der Regelfall für Gateway-zu-Gateway und Remote-Access, weil nur so ein Security Gateway Verkehr für dahinterliegende Netze schützen kann und die inneren Adressen verborgen bleiben.

Für Embedded-Geräte mit begrenztem MTU-Budget ist der Unterschied praktisch relevant: Tunnel-Mode kostet zusätzlich einen vollen IP-Header (20 bzw. 40 Byte), zusammen mit ESP-Header, IV, Padding und ICV. Ohne MSS-Clamping oder Path-MTU-Behandlung entstehen Fragmentierung und schwer zu diagnostizierende Ausfälle bei großen Paketen.

### ESP und der Status von AH

- **ESP** (Encapsulating Security Payload, IP-Protokollnummer 50) leistet Vertraulichkeit, Integrität, Authentizität der Nutzlast und Replay-Schutz. Aktueller Stand sind AEAD-Verfahren, insbesondere **AES-GCM** und **ChaCha20-Poly1305**, die Verschlüsselung und Integritätssicherung in einem Schritt erledigen und die älteren Kombinationen aus CBC plus HMAC ablösen, siehe *Technik der IP-Netze*, Abschnitt 6.4, S. 380.
- **AH** (Authentication Header, Protokollnummer 51) sichert zusätzlich Teile des äußeren IP-Headers, bietet aber keine Verschlüsselung. Genau diese Header-Abdeckung macht AH mit NAT unvereinbar. In neuen Entwürfen wird AH nicht mehr verwendet; wo reine Integrität ohne Vertraulichkeit gefordert ist, wird ESP mit NULL-Verschlüsselung eingesetzt.

**Anmerkung zum Modellwissen:** Ältere Darstellungen behandeln AH und ESP als gleichrangige Optionen. Das entspricht nicht mehr der Praxis. Ebenso ist ChaCha20-Poly1305 für ESP (RFC 7634) auf Geräten ohne AES-Hardwarebeschleunigung deutlich schneller und damit die naheliegende Wahl für kleine SoCs, während auf ARMv8 mit Crypto Extensions AES-GCM überlegen ist.

Für Durchsatz auf Embedded-Plattformen zählt die Hardwareanbindung mehr als die Algorithmuswahl. Linux unterstützt **Crypto Offload** (nur die Chiffre in Hardware) und **Packet Offload** (die vollständige ESP-Verarbeitung in der NIC), konfiguriert über `ip xfrm state ... offload dev <if> dir <in|out>`. Ohne Offload dominiert bei symmetrischen Verfahren die Kopier- und Interrupt-Last, nicht die Krypto-Rechenzeit.

### IKEv2

IKE handelt die SA-Parameter aus, weil eine statische Eintragung von Verfahren und Schlüsseln in nennenswerten Installationen nicht handhabbar ist, siehe *Technik der IP-Netze*, Abschnitt „Internet Key Exchange", S. 373. IKE läuft über **UDP 500**, ohne bestehende SA vorauszusetzen.

IKEv2 (RFC 7296) ist ein eigenständiges Protokoll, keine Version 2 von IKEv1, und arbeitet mit vier Austauschtypen:

| Austausch         | Zweck                                                                   |
| ----------------- | ----------------------------------------------------------------------- |
| `IKE_SA_INIT`     | Aushandlung der Krypto-Suite, Diffie-Hellman, Nonces, NAT-Erkennung     |
| `IKE_AUTH`        | gegenseitige Authentisierung (Zertifikat, PSK oder EAP), erste Child-SA |
| `CREATE_CHILD_SA` | weitere Child-SAs und Rekeying, ohne die IKE-SA neu aufzubauen          |
| `INFORMATIONAL`   | Löschen, Fehler, Liveness (Dead Peer Detection), MOBIKE-Updates         |

Wesentliche Eigenschaften gegenüber IKEv1:

- Zwei Nachrichtenpaare statt der Main-/Aggressive-Mode-Varianten, dadurch weniger Zustandsraum und weniger Interop-Fallstricke.
- **EAP** integriert, damit Anbindung an RADIUS und bestehende Nutzerverzeichnisse für Remote-Access.
- **MOBIKE** (RFC 4555) erlaubt den Wechsel der äußeren IP-Adresse ohne Neuaufbau, relevant für mobile Geräte mit Netzwechsel zwischen Mobilfunk und WLAN.
- Zuverlässige Liveness-Prüfung und Rekeying, dadurch stabiles Verhalten hinter Zustandstabellen mit kurzen Timeouts.
- **IKEv1 ist mit RFC 9395 (2023) formal für überholt erklärt.** Ältere Literatur, die ISAKMP-Phasen als aktuellen Stand beschreibt, ist an diesem Punkt veraltet. Neuinstallationen verwenden ausschließlich IKEv2.

Unter Linux ist **strongSwan** mit `swanctl` die übliche Implementierung, Alternative ist **Libreswan**. Das ältere `ipsec.conf`/starter-Modell in strongSwan gilt als abgelöst, `swanctl.conf` plus `vici` ist der aktuelle Weg. Minimalbeispiel für einen zertifikatsbasierten Tunnel:

```conf
connections {
  gw {
    version = 2
    local_addrs  = 10.0.0.1
    remote_addrs = 198.51.100.7
    proposals = aes256gcm16-prfsha384-ecp384
    local  { auth = pubkey; certs = device.pem; id = device01.example.net }
    remote { auth = pubkey; id = gw.example.net }
    children {
      net {
        local_ts  = 10.1.0.0/16
        remote_ts = 10.2.0.0/16
        esp_proposals = aes256gcm16-ecp384
        start_action = trap
        dpd_action = restart
      }
    }
  }
}
```

`start_action = trap` legt die Policy an, ohne den Tunnel sofort aufzubauen: Die erste passende Paketzustellung löst den Aufbau aus. Für unbeaufsichtigte Geräte ist `start` mit `dpd_action = restart` meist robuster.

### NAT-Traversal

ESP ist ein eigenes IP-Protokoll ohne Ports. Ein NAT-Gateway kann Sitzungen deshalb nicht anhand von Portnummern unterscheiden, und jede Änderung der IP-Adressen bricht bei AH die Integritätsprüfung. Die Lösung ist die Kapselung von ESP in UDP auf **Port 4500** (RFC 3948), anwendbar sowohl im Transport- als auch im Tunnel-Mode, siehe *Technik der IP-Netze*, Abschnitt 6.4.7 „NAT-Traversal bei IPsec", S. 383.

Ablauf in IKEv2:

1. Beide Seiten senden im `IKE_SA_INIT` die Notify-Payloads `NAT_DETECTION_SOURCE_IP` und `NAT_DETECTION_DESTINATION_IP`, jeweils ein Hash über SPIs, IP und Port.
2. Weicht der empfangene Hash von der lokalen Berechnung ab, liegt dazwischen ein NAT.
3. Beide Seiten wechseln auf UDP 4500 und kapseln ab dort sowohl IKE- als auch ESP-Verkehr.
4. **NAT-Keepalives** (ein einzelnes 0xFF-Byte, Standardintervall 20 Sekunden) halten das Mapping offen, weil UDP-Einträge in NAT-Tabellen kurzlebig sind.

Praktische Konsequenzen: Firewalls müssen UDP 500 und UDP 4500 durchlassen, das Freischalten von Protokoll 50 allein reicht hinter NAT nicht. Zwei Endgeräte hinter demselben NAT-Gerät benötigen eine Unterscheidung über die IKE-Identität, nicht über die Adresse. Der UDP-Header kostet weitere 8 Byte MTU. Bei Carrier-Grade NAT (siehe *Technik der IP-Netze*, Abschnitt 6.3.7, S. 365) ist der eingehende Verbindungsaufbau grundsätzlich nicht möglich, das Gerät im Feld muss also immer der Initiator sein.

## Abgrenzung: TLS-VPN und WireGuard

### TLS-VPN

TLS-VPNs tunneln auf Transport- oder Sitzungsschicht. OpenVPN verwendet einen TLS-Kontrollkanal für Authentisierung und Schlüsselaustausch und einen eigenen Datenkanal über UDP oder TCP; kommerzielle Clients nutzen häufig DTLS für Daten und HTTPS als Fallback. Der Hauptvorteil ist die Durchdringung restriktiver Netze, weil der Verkehr über TCP 443 wie gewöhnlicher Web-Verkehr aussieht und keine Sonderfreigaben braucht. Die einfachere Client-Seite gilt als zweites Argument, siehe *Hacking*, Abschnitt „Tipp: Einsatz von SSL/TLS", S. 200.

Der Preis ist der Datenpfad im Userspace: Jedes Paket durchläuft `tun`-Interface, Kontextwechsel und Userspace-Kryptographie. OpenVPN 2.6 mildert das mit **DCO** (Data Channel Offload), das die Datenverarbeitung in ein Kernelmodul verlagert. TCP-in-TCP (OpenVPN über TCP mit TCP im Tunnel) führt zu konkurrierenden Retransmit-Timern und brechendem Durchsatz unter Verlust, deshalb ist UDP vorzuziehen, wo möglich.

### WireGuard

WireGuard ist seit Linux 5.6 im Mainline-Kernel und verfolgt einen bewusst reduzierten Ansatz:

- **Keine Krypto-Agilität.** Fest verdrahtet sind Curve25519, ChaCha20-Poly1305, BLAKE2s, HKDF und SipHash. Ein Algorithmuswechsel bedeutet einen Protokollwechsel. Das eliminiert Downgrade-Angriffe und Aushandlungsfehler, verhindert aber auch die Nutzung vorhandener Hardwarebeschleuniger für AES und erschwert Vorgaben, die zertifizierte Verfahren fordern.
- **Handshake nach Noise_IKpsk2**, ein Ein-Runden-Handshake mit 1,5 RTT statt eines mehrstufigen Aushandlungsprotokolls. Optionaler Pre-Shared Key als zusätzliche Schicht, gedacht als Härtung gegen künftige quantenbasierte Angriffe auf Curve25519.
- **Cryptokey Routing.** Die `AllowedIPs` eines Peers sind gleichzeitig Routing- und Zugriffsentscheidung: eingehende Pakete werden verworfen, wenn die innere Quelladresse nicht zum Schlüssel des Absenders passt. Authentisierung und Routing fallen zusammen, was die Konfiguration klein hält, aber jede feinere Zugriffssteuerung nach außen verlagert.
- **Ein UDP-Port, zustandsarm.** Kein Antwortverhalten auf unauthentisierte Pakete, dadurch faktisch unsichtbar für Portscans. Roaming ist eingebaut: Die äußere Adresse eines Peers wird aus dem letzten gültig authentisierten Paket übernommen.
- **Kein PKI-Modell.** Peers werden über rohe öffentliche Schlüssel identifiziert. Es gibt keine Zertifikate, keine Sperrlisten und keinen Ablauf. Ein kompromittierter Schlüssel wird ausschließlich dadurch entfernt, dass er aus der Peer-Liste jedes Gegenübers verschwindet.

```sh
# Schlüsselerzeugung
wg genkey | tee privatekey | wg pubkey > publickey

# Zustand prüfen, inkl. letztem Handshake und Transfervolumen
wg show
```

Für den dauerhaften Betrieb ist `systemd-networkd` mit `.netdev`/`.network` gegenüber `wg-quick` vorzuziehen, weil `wg-quick` ein Shell-Skript mit eigenem Routing-Verhalten ist. Hinter NAT braucht die initiierende Seite `PersistentKeepalive = 25`, sonst schließt das NAT-Mapping und der Rückweg geht verloren.

### Vergleich

| Kriterium                | IPsec/IKEv2                            | WireGuard                                        | TLS-VPN                        |
| ------------------------ | -------------------------------------- | ------------------------------------------------ | ------------------------------ |
| Schicht                  | L3, Kernel (XFRM)                      | L3, Kernel                                       | L4, Userspace (bzw. DCO)       |
| Codebasis                | groß, historisch gewachsen             | klein, wenige tausend Zeilen                     | mittel bis groß                |
| Krypto-Agilität          | vollständig aushandelbar               | keine                                            | über TLS-Ciphersuites          |
| Authentisierung          | X.509, PSK, EAP/RADIUS                 | rohe öffentliche Schlüssel                       | X.509, häufig plus MFA         |
| Identitätsverwaltung     | PKI, Sperrung, Ablauf                  | manuelle Peer-Listen                             | PKI, Sperrung, Ablauf          |
| NAT                      | UDP-4500-Kapselung nötig               | nativ UDP, Roaming eingebaut                     | unauffällig, notfalls TCP 443  |
| Roaming                  | über MOBIKE                            | eingebaut                                        | Reconnect                      |
| Interoperabilität        | herstellerübergreifend etabliert       | homogen, kaum Appliance-Support                  | oft implementierungsspezifisch |
| Zulassung/Zertifizierung | breit anerkannt (BSI, Common Criteria) | Verfahrensfestlegung kollidiert oft mit Vorgaben | anerkannt, je nach Produkt     |

Als Entscheidungsregel: IPsec, wo Fremdgegenstellen, Zertifikatslebenszyklus oder regulatorische Vorgaben im Spiel sind. WireGuard, wo beide Enden unter eigener Kontrolle stehen, Durchsatz auf schwacher Hardware zählt und die Schlüsselverteilung ohnehin durch ein übergeordnetes Verwaltungssystem erfolgt. TLS-VPN, wo der Netzpfad restriktiv ist und das Gerät ausgehend zu einem Konzentrator sprechen muss.

## PKI und Zertifikats-Rollout

### Zertifikatsaufbau

X.509-Zertifikate tragen im Feld `Usage` die vorgesehene Verwendung. Stammzertifikate setzen `CA=true` und dienen ausschließlich dem Signieren weiterer Zertifikate, siehe *Technik der IP-Netze*, Abschnitt 2.7.4 „X.509-Einsatzgebiete", S. 103, samt Übersicht der Erweiterungen in Tab. 2.7-2, S. 104.

Für IPsec relevante Details:

- **`subjectAltName`** trägt die IKE-Identität. Der Abgleich erfolgt gegen `leftid`/`remote id`, nicht gegen den Common Name. Der CN ist für die Prüfung faktisch bedeutungslos, wird aber immer noch als Identität konfiguriert und erzeugt dann schwer zu findende Fehlschläge.
- **`extendedKeyUsage`** mit `id-kp-ipsecIKE` (OID 1.3.6.1.5.5.7.3.17) ist möglich, wird von Implementierungen aber unterschiedlich streng geprüft. Ein Zertifikat mit einem EKU, das die IKE-Nutzung nicht einschließt, kann abgewiesen werden.
- **Schlüsselgröße und Verfahren:** ECDSA auf P-256 oder P-384 statt RSA, weil die kürzeren Signaturen den IKE-Austausch klein halten und die Rechenzeit auf schwachen Geräten drastisch sinkt.

### Hierarchie

Praktikabler Aufbau ist eine zweistufige Hierarchie: eine **Offline-Root-CA**, deren Schlüssel physisch getrennt aufbewahrt und nur zum Signieren der Zwischenzertifikate herausgeholt wird, darunter eine oder mehrere **Issuing CAs** je Zweck (Geräte, Gateways, Personen). Eine gemeinsame CA für Geräte und für Backend-Dienste zwingt jede Kompromittierung zur vollständigen Neuausrollung.

Kein Schlüssel darf unbegrenzt gelten, und die Zertifikatslaufzeit ist durch die Laufzeit des CA-Schlüssels und des zertifizierten Schlüssels nach oben begrenzt, siehe *Cryptography Engineering*, Abschnitt 18.3.2 „Expiration", S. 278. Für Embedded-Produkte ergibt sich daraus der zentrale Konflikt: Gerätelebensdauer von zehn bis fünfzehn Jahren steht gegen Zertifikatslaufzeiten, die deutlich kürzer sein sollten. Wer das durch sehr lange Laufzeiten auflöst, verlagert das Problem nur auf den Zeitpunkt, an dem der Root-Schlüssel abläuft und kein Gerät im Feld ihn mehr ersetzen kann.

### Ausrollverfahren

| Verfahren                                          | Einordnung                                                                                                                                                                                       |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Manuell** (CSR, Signieren, Kopieren)             | nur für Gateways und Kleinserien; skaliert nicht und hinterlässt keine Erneuerungsfähigkeit                                                                                                      |
| **SCEP**                                           | weit verbreitet, aber schwaches Modell für die initiale Authentisierung (geteiltes Challenge-Passwort); nur mit Bedacht einsetzen                                                                |
| **EST** (RFC 7030)                                 | über HTTPS, sauberes Reenrollment mit dem bestehenden Zertifikat; guter Standardweg                                                                                                              |
| **CMPv2** (RFC 4210, Lightweight-Profil RFC 9483)  | mächtig, in Telekommunikation und Industrie etabliert, entsprechend aufwendig                                                                                                                    |
| **ACME** (RFC 8555)                                | vollautomatisch, für interne CAs (z. B. `step-ca`, `smallstep`) gut nutzbar                                                                                                                      |
| **BRSKI** (RFC 8995) mit **IDevID** (IEEE 802.1AR) | die eigentlich richtige Antwort für Embedded: herstellerseitig eingebrachtes Geräteidentitätszertifikat als Vertrauensanker für den automatisierten Bezug des betrieblichen Zertifikats (LDevID) |

Das entscheidende Prinzip: **Der private Schlüssel wird auf dem Gerät erzeugt und verlässt es nie.** Wo ein Secure Element, eine TPM oder eine HSE vorhanden ist, wird er dort erzeugt und nicht exportierbar gehalten; nur der CSR verlässt das Gerät. Zentral erzeugte und dann verteilte Schlüssel machen die Verteilinfrastruktur zum lohnendsten Angriffsziel der gesamten Anlage.

### Sperrung und Vertrauensanker

- **CRL und OCSP** funktionieren nur, wenn das Gerät die Prüfstelle erreichen kann. Ein Gerät, das den Sperrstatus über einen Kanal prüfen soll, den es erst nach erfolgreichem VPN-Aufbau erreicht, prüft nichts. Für solche Fälle sind kurze Zertifikatslaufzeiten mit automatischer Erneuerung die praktikablere Antwort als eine Sperrinfrastruktur.
- **Zeit ist eine Sicherheitsvoraussetzung.** Ohne gepufferte Echtzeituhr oder gesicherte Zeitsynchronisation ist jede Gültigkeitsprüfung wertlos, und Geräte scheitern nach Stromausfall reproduzierbar beim Verbindungsaufbau, weil ihre Uhr vor dem `notBefore` des eigenen Zertifikats liegt.
- **Erneuerung des Vertrauensankers.** Der Root-Store auf dem Gerät muss aktualisierbar sein, und zwar über einen vom VPN unabhängigen Weg. Ein Ablauf des Root-Zertifikats in einem Feldbestand ohne diesen Weg ist ein nicht behebbarer Ausfall.

## NIST SP 800-207 und die Abgrenzung zu ZTNA

**Hinweis zur Belegerlage:** Die Wissensdatenbank enthält zu Zero Trust und NIST SP 800-207 keine Fundstelle. Die vorhandenen Security-Titel behandeln Perimeter- und Firewall-Architekturen (*Security Engineering*, Kapitel 21.4) sowie Vertrauensgrenzen im Bedrohungsmodell (*Threat Modeling*, „Entry Points", S. 53), nicht aber das Zero-Trust-Modell. Der folgende Abschnitt beruht auf Modellwissen.

### Was SP 800-207 festlegt

NIST SP 800-207 „Zero Trust Architecture" (August 2020) beschreibt keinen Produkttyp, sondern ein Architekturprinzip: Vertrauen wird nicht aus der Netzposition abgeleitet. Der Standort im Netz ist kein Zugriffsargument mehr, jede Zugriffsentscheidung ist einzeln, kontextabhängig und für die kleinstmögliche Ressource zu treffen.

Kernkomponenten:

| Komponente                         | Rolle                                                                          |
| ---------------------------------- | ------------------------------------------------------------------------------ |
| **Policy Engine (PE)**             | trifft die Zugriffsentscheidung auf Basis von Richtlinie und externen Signalen |
| **Policy Administrator (PA)**      | setzt die Entscheidung um, richtet die Sitzung ein oder beendet sie            |
| **Policy Decision Point (PDP)**    | PE und PA zusammen                                                             |
| **Policy Enforcement Point (PEP)** | steht im Datenpfad, öffnet und schließt die Verbindung zur Ressource           |

Die sieben Grundsätze des Dokuments in Kurzform: alle Datenquellen und Dienste sind Ressourcen; jede Kommunikation wird unabhängig vom Netzort gesichert; Zugriff wird je Sitzung gewährt; die Entscheidung ist dynamisch und berücksichtigt Identität, Gerätezustand und Verhalten; die Integrität aller eigenen Werte wird laufend überwacht; Authentisierung und Autorisierung sind vor jedem Zugriff durchzusetzen; und die Organisation sammelt so viel Zustandsinformation wie möglich, um die Richtlinie zu verbessern.

SP 800-207 nennt drei Umsetzungsansätze: identitätsgetriebene Steuerung (Enhanced Identity Governance), Mikrosegmentierung und netzbasierte Ansätze mit Software Defined Perimeter. Die Ergänzung **SP 800-207A** (2023) überträgt das Modell auf cloud-native Anwendungen in Multi-Cloud-Umgebungen und stellt identitätsbasierte Segmentierung in den Mittelpunkt.

### Abgrenzung zu ZTNA

**ZTNA ist kein NIST-Begriff.** Er stammt aus der Analystenwelt (Gartner) und bezeichnet eine Produktkategorie, die einen Teil von SP 800-207 umsetzt, nämlich den vermittelten Zugriff auf einzelne Anwendungen. Ein ZTNA-Produkt ist ein PEP mit angeschlossenem PDP; eine Zero-Trust-Architektur nach SP 800-207 umfasst zusätzlich Identitätsverwaltung, Gerätezustandsbewertung, Datenklassifizierung, Protokollierung und die kontinuierliche Auswertung, aus der die Richtlinie gespeist wird. Ein gekauftes ZTNA-Gateway erfüllt SP 800-207 nicht.

Unterschied im Zugriffsmodell:

|                             | Klassisches VPN                            | ZTNA                                  |
| --------------------------- | ------------------------------------------ | ------------------------------------- |
| Ergebnis der Anmeldung      | Netzzugang, Routen auf Zielnetze           | Zugriff auf eine benannte Anwendung   |
| Vertrauensdauer             | für die Dauer der Tunnelsitzung            | je Anfrage neu bewertet               |
| Laterale Bewegung           | möglich, sobald der Tunnel steht           | strukturell unterbunden               |
| Sichtbarkeit der Ressourcen | alles im gerouteten Netz                   | nur explizit freigegebene Anwendungen |
| Gerätezustand               | typischerweise nicht Teil der Entscheidung | fester Eingangswert                   |
| Durchsetzungspunkt          | Konzentrator am Netzrand                   | Broker vor der Anwendung              |

Die verbreitete Formulierung, ZTNA ersetze das VPN, verkürzt zu stark. Zutreffend ist:

- **Verdrängt** wird das Remote-Access-VPN als Mittel des pauschalen Netzzugangs für Mitarbeitergeräte auf Web- und API-Anwendungen. Genau dort liegt der Zugewinn, weil das Kernproblem des klassischen VPN die laterale Bewegung nach einem kompromittierten Endgerät ist.
- **Nicht ersetzt** wird der Transportschutz. ZTNA-Broker sprechen intern selbst mTLS oder tunneln; die kryptographische Absicherung verschwindet nicht, sie wandert eine Schicht nach oben und wird pro Anwendung geführt.
- **Nicht ersetzt** wird Site-to-Site. Zwei Standorte, Maschinennetze, Feldbus-Gateways und Geräte, die kein Identitätsmodell und keinen Anwendungsbroker kennen, brauchen weiterhin einen L3-Tunnel. Für sie liefert IPsec oder WireGuard die verschlüsselte Strecke, und die Zero-Trust-Anteile werden über Segmentierung und Gerätezertifikate am Gateway umgesetzt.

Für Embedded und OT ist damit die realistische Zielarchitektur eine kombinierte: L3-Tunnel als Transport, Geräteidentität aus der PKI als Authentisierungsgrundlage, feingranulare Autorisierung am Gateway oder Broker statt am Netzrand, und Mikrosegmentierung statt eines flachen Anlagennetzes hinter dem Tunnelendpunkt. Die Zertifikatsinfrastruktur aus dem vorigen Abschnitt ist dabei die Voraussetzung, nicht ein Nebenaspekt: Ohne belastbare Geräteidentität mit Sperr- und Erneuerungsfähigkeit ist jede Zero-Trust-Aussage über ein Gerät unbegründet.

## Quellen aus der Wissensdatenbank

- *Technik der IP-Netze*, Badach/Hoffmann, 5. Auflage 2022: Abschnitt 6.4 „IP Security Protocol (IPsec)", S. 373 ff. (IKE), S. 378 (Transport-/Tunnel-Mode), S. 380 (AEAD-Verfahren), Abschnitt 6.4.7 „NAT-Traversal bei IPsec", S. 383, Abschnitt 6.3.7 „Carrier-Grade NAT", S. 365, Abschnitt 2.7.4 „X.509-Einsatzgebiete", S. 103 f., Abschnitt 13.4 „Virtual Private Networks (VPN)", S. 787 ff.
- *Computer Networks*, Tanenbaum/Wetherall, 5th ed. 2011: Abschnitt 8.6.1 „IPsec", S. 815 f.
- *Hacking*, Amberg/Schmid, 2020: „Hinweis: Eigenschaften von VPN", S. 198, „Einsatz von SSL/TLS", S. 200.
- *Cryptography Engineering*, Ferguson/Schneier/Kohno, 2010: Abschnitt 18.3.2 „Expiration", S. 278.
- *UNIX and Linux System Administration Handbook*, 5th ed. 2018: „Virtual private networks", S. 409 und Abschnitt 27.9, S. 1030.
- *Linux in Action*, Clinton 2018: Abschnitt 10.1 „Building an OpenVPN tunnel", S. 204 ff.

Nicht in der Wissensdatenbank abgedeckt und daher aus Modellwissen ergänzt: WireGuard, IKEv2-Details nach RFC 7296 und RFC 9395, BRSKI/EST/CMPv2, NIST SP 800-207 und die ZTNA-Produktkategorie.

Siehe auch: [Maintenance](./Maintenance.md), [Glossary](../Glossary.md)
