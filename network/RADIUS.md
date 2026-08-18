# RADIUS

## Definition

RADIUS (Remote Authentication Dial-In User Service) ist ein Protokoll zur Übermittlung von Authentisierungs- und Autorisierungsinformationen zwischen einem **AAA-Server** und einem **Network Access Server (NAS)**. Es arbeitet nach dem Client/Server-Konzept über UDP und ist für IPv4 in RFC 2865 definiert, für IPv6 in RFC 3162, siehe *Technik der IP-Netze*, Abschnitt 6.6 „Einsatz des Protokolls RADIUS", S. 390.

Ein RADIUS-Server ist die zentrale Instanz, die drei Fragen beantwortet, siehe *Technik der IP-Netze*, Abschnitt 6.6.1, S. 391:

| Funktion            | Frage               | Inhalt                                                                |
| ------------------- | ------------------- | --------------------------------------------------------------------- |
| **Authentisierung** | Wer ist das?        | Prüfung der Identität, Voraussetzung für alles Weitere                |
| **Autorisierung**   | Was darf er?        | benutzerabhängige Einschränkung des Netzzugriffs über Benutzerprofile |
| **Accounting**      | Was hat er gemacht? | Erfassung von Verbrauch und Verbindungen                              |

Der entscheidende Architekturgedanke ist die Trennung: In großen Netzen ist die Zahl der Benutzer so groß, dass AAA zentralisiert und vom NAS abgelöst wird. Der NAS kennt keine Benutzerdaten, er fragt den AAA-Server. Das erhöht über redundante Server die Zuverlässigkeit und erlaubt es, viele Zugangspunkte gegen eine einzige Benutzerdatenbank zu betreiben.

Bewährt hat sich, die Benutzerdaten nicht im AAA-Server selbst zu halten, sondern in einer Backend-Datenbank wie LDAP. Dem AAA-Server verbleiben Protokollverarbeitung und Accounting-Erfassung, deren Daten auch als KPI für Service Level Agreements dienen.

## Einsatzfelder

Die Buchdarstellung beschreibt RADIUS im RAS- und Einwahlkontext. Das ist historisch korrekt, aber nicht mehr der Hauptanwendungsfall. Heute dominieren:

- **802.1X** in LAN und WLAN. Der Switch oder Access Point ist der Authenticator, der RADIUS-Server der Authentication Server, das Endgerät der Supplicant. Zwischen Supplicant und Authenticator läuft EAPOL, dahinter RADIUS. Über das Attribut `Tunnel-Private-Group-ID` (RFC 3580) weist der Server dynamisch ein VLAN zu.
- **WPA2/WPA3-Enterprise**, technisch derselbe 802.1X-Mechanismus.
- **VPN-Gateways**, die Benutzerauthentisierung und MFA an RADIUS delegieren. Dort sitzt auch der in NCP Secure Enterprise Management integrierte RADIUS-Server, siehe [Zero Trust und die NCP-Lösung](./Zero_Trust_NCP.md).
- **Administrativer Zugang zu Netzwerkgeräten**, wofür TACACS+ meist besser passt.

## Technische Eckdaten

**Ports**

| Zweck                                     | Port      | Referenz  |
| ----------------------------------------- | --------- | --------- |
| Authentisierung                           | UDP 1812  | RFC 2865  |
| Accounting                                | UDP 1813  | RFC 2866  |
| Change of Authorization, Disconnect       | UDP 3799  | RFC 5176  |
| Altbestand vor der IANA-Zuteilung         | UDP 1645/1646 |       |

**Nachrichtentypen:** `Access-Request`, `Access-Accept`, `Access-Reject`, `Access-Challenge` sowie `Accounting-Request` und `Accounting-Response`. `Access-Challenge` ist der Mechanismus, über den mehrstufige Verfahren wie EAP oder ein zweiter Faktor abgewickelt werden.

**Authentisierungsverfahren:** PAP, CHAP, MS-CHAPv2 sowie EAP in seinen Varianten (EAP-TLS mit Client-Zertifikat, PEAP, EAP-TTLS).

**Attribute:** Der Protokollkern ist bewusst klein. Die Funktionalität steckt in Attribut-Wert-Paaren, erweiterbar über herstellerspezifische Attribute (Vendor-Specific Attributes, VSA).

## Sicherheitslage

**Korrektur zur Buchaussage:** *Technik der IP-Netze* schreibt auf S. 390, die Daten würden zwischen Client und Server „in der Regel verschlüsselt übertragen". Das trifft so nicht zu. Klassisches RADIUS über UDP schützt **nur das Attribut `User-Password`**, und zwar über ein MD5-basiertes Verschleierungsverfahren mit dem Shared Secret. Alle übrigen Attribute, darunter Benutzername, NAS-IP-Adresse, zugewiesene VLAN-ID und Accounting-Daten, laufen im Klartext. Auch der Integritätsschutz der Antwort beruht auf MD5.

Genau dieses MD5-Fundament ist die zentrale Schwäche. Der Angriff **Blast-RADIUS** (CVE-2024-3596, Juli 2024) nutzt eine Chosen-Prefix-Kollision gegen den MD5-basierten Response Authenticator und erlaubt einem On-Path-Angreifer, ein `Access-Reject` in ein `Access-Accept` zu fälschen. Betroffen sind alle Austausche ohne EAP, bei denen der Client das Attribut `Message-Authenticator` nicht mitsendet, da dieses bislang nur bei EAP zwingend war.

Gegenmaßnahmen, absteigend nach Wirksamkeit:

1. **TLS-Transport.** RadSec (RADIUS over TLS, RFC 6614) beziehungsweise RADIUS over DTLS (RFC 7360). Beide sind formal noch Experimental; überarbeitete Fassungen sind als `draft-ietf-radext-radiusdtls-bis` in Arbeit.
2. **`Message-Authenticator` erzwingen**, also verpflichtendes Senden und Prüfen auf beiden Seiten. Das ist der von den Herstellern ausgerollte kurzfristige Fix.
3. **Transportnetz absichern.** RADIUS-Verkehr nie über nicht vertrauenswürdige Strecken führen.

Die IETF-Arbeitsgruppe RADEXT arbeitet an `draft-ietf-radext-deprecating-radius` (Stand März 2026 in Version 09), das RADIUS über UDP und TCP außerhalb abgesicherter Netze für abgekündigt erklärt und TLS-basierte Transporte vorschreibt. Das ist noch kein RFC, aber die klare Richtung.

## Abgrenzung

| Protokoll    | Transport        | Verschlüsselung            | Typischer Einsatz                                          |
| ------------ | ---------------- | -------------------------- | ---------------------------------------------------------- |
| **RADIUS**   | UDP 1812/1813    | nur Passwortattribut       | Netzzugang, 802.1X, WLAN, VPN                              |
| **TACACS+**  | TCP 49           | gesamter Nachrichtenkörper | Administration von Netzwerkgeräten, Kommando-Autorisierung |
| **Diameter** | TCP/SCTP mit TLS | vollständig                | Mobilfunk-Kernnetze, formal RADIUS-Nachfolger (RFC 6733)   |

Diameter war als Ablösung gedacht, hat RADIUS im Unternehmensumfeld aber nicht verdrängt. TACACS+ trennt Authentisierung, Autorisierung und Accounting sauber und eignet sich deshalb für die feingranulare Kommando-Autorisierung, für die RADIUS nicht gebaut ist.

## Implementierungen

- **FreeRADIUS:** Standard unter Linux, deckt praktisch alle Szenarien ab
- **Microsoft NPS:** verbreitet in Active-Directory-Umgebungen
- **hostapd:** minimaler integrierter RADIUS-Server, brauchbar für kleine Aufbauten und Embedded-Systeme
- **Produktintegrationen:** NCP Secure Enterprise Management, Cisco ISE, packetfence und andere NAC-Lösungen setzen auf einen eigenen oder eingebetteten RADIUS-Kern auf

## Belegerlage

Aus der Wissensdatenbank belegt:

- *Technik der IP-Netze*, Badach/Hoffmann, 5. Auflage 2022: Abschnitt 6.6 „Einsatz des Protokolls RADIUS", S. 390, und Abschnitt 6.6.1 „Remote Access Services und RADIUS", S. 391. [PDF, S. 422](https://code.do9ita.de/Tom/private_knoweldge/raw/branch/main/books/networking/Technik_der_IP_Netze.pdf#page=422)

Aus Modellwissen ergänzt und extern geprüft: 802.1X und RFC 3580, RFC 5176, RadSec und RADIUS/DTLS, Blast-RADIUS, der Deprecation-Draft, die Abgrenzung zu TACACS+ und Diameter sowie die Implementierungsübersicht.

- [draft-ietf-radext-deprecating-radius](https://datatracker.ietf.org/doc/draft-ietf-radext-deprecating-radius/)
- [draft-ietf-radext-radiusdtls-bis](https://datatracker.ietf.org/doc/draft-ietf-radext-radiusdtls-bis/)
- [BLAST RADIUS](https://www.blastradius.fail/)
- [CERT-EU Security Advisory 2024-074](https://cert.europa.eu/publications/security-advisories/2024-074/)

Stand der Prüfung: 18.08.2026.

Siehe auch: [Zero Trust und die NCP-Lösung](./Zero_Trust_NCP.md), [VPN, IPsec und WireGuard](../linux/VPN_WireGuard.md), [Glossary](../Glossary.md)
