# Grype

**[Grype](https://github.com/anchore/grype)** (Anchore, Apache-2.0, in Go geschrieben) ist ein Schwachstellen-Scanner für Container-Images, Dateisysteme und [SBOMs](../compliance/SBOM.md). Stand August 2026 ist v0.117.0 aktuell. Grype ist das Gegenstück zu **Syft**, das die Katalogisierung übernimmt: Syft ermittelt, welche Pakete vorhanden sind, Grype gleicht diese Liste gegen eine Schwachstellendatenbank ab.

## Einordnung

Für das Referenz-Setup aus [Reference Yocto](./Reference_Yocto.md) ist Grype kein Ersatz für `sbom-cve-check` oder `cve-check`, sondern der **Zweitscanner für den Cross-Check**. Genau dafür ist in Abschnitt 14 des Referenz-Setups ein offener Punkt vermerkt, weil ein einzelner Scanner als alleinige Wahrheit über den Produktlebenszyklus zu riskant ist. Grype eignet sich dafür, weil es dieselbe Eingabe verarbeitet (das gespeicherte SBOM), ohne Build-Umgebung auskommt und andere Datenquellen nutzt.

## Funktionsweise

```
Scan-Ziel ──► Katalogisierung (Syft-Bibliothek) ──► Paketliste + Distro-Kontext
                                                            │
                             Grype-DB (Vunnel-Provider) ────┤
                                                            ▼
                                                        Matches
                                                            │
                     OpenVEX-Dokumente ─────────────────────┤ filtern / ergänzen
                                                            ▼
                                        Ausgabe + Priorisierung (EPSS, KEV, Risk Score)
```

Zwei Dinge entscheiden über die Ergebnisqualität:

1. **Der Distro-Kontext.** Ohne ihn kann Grype keine distributionsspezifischen Feeds heranziehen und fällt auf generisches CPE-Matching zurück. Er kommt aus dem `distro`-Qualifier der purl (etwa `distro=debian-13`) oder über `--distro`. Fehlt er, meldet Grype nach eigener Dokumentation möglicherweise distributionsspezifische Schwachstellen nicht.
2. **Die purl- und CPE-Qualität der Eingabe.** Ein Paket ohne belastbaren Identifikator wird entweder gar nicht oder falsch zugeordnet. Das ist derselbe Engpass wie in Abschnitt 4.3 des Referenz-Setups.

## Datenquellen

Grype bezieht seine Daten über die **Vunnel**-Provider und legt sie in einer vorgebauten Datenbank ab, die der Client herunterlädt. Enthalten sind unter anderem:

- **Distributionsspezifische Feeds:** Debian Security Tracker, Ubuntu CVE Tracker, Red Hat Security Data API, Alpine SecDB, SUSE OVAL, Amazon Linux Security Center, AlmaLinux OSV, Microsoft CBL-Mariner OVAL, Wolfi, Chainguard.
- **Generische Quellen** für Sprachpakete und alles ohne Distro-Zuordnung.

Der Wert der Distro-Feeds liegt im **Backport-Bewusstsein**: Der Debian- oder Ubuntu-Tracker kennt den Unterschied zwischen der Upstream-Version und dem tatsächlich gepatchten Distributionspaket. Genau diese Information fehlt beim reinen NVD-Matching und erzeugt dort die bekannten Falsch-Positiven. Für Yocto-Images existiert kein solcher Feed, siehe unten.

Die unterstützten Betriebssysteme umfassen über 25 Distributionen (Debian, Ubuntu, RHEL, Alpine, SUSE, Amazon, Oracle, Rocky, Alma, Arch, Fedora, Photon, Raspberry Pi OS, Wolfi und weitere). **Yocto, OpenEmbedded und Buildroot sind nicht darunter.**

## Scan-Ziele

| Schema                                          | Ziel                                                                         |
| ----------------------------------------------- | ---------------------------------------------------------------------------- |
| `docker:` / `podman:`                           | Image aus dem laufenden Daemon                                               |
| `registry:`                                     | Image direkt aus der Registry, ohne lokalen Daemon                           |
| `docker-archive:` / `oci-archive:` / `oci-dir:` | Tar-Archive und OCI-Layouts                                                  |
| `singularity:`                                  | SIF-Container                                                                |
| `dir:`                                          | Verzeichnisbaum, mit vollständiger Katalogisierung zur Laufzeit              |
| `file:`                                         | Einzeldatei                                                                  |
| `sbom:`                                         | vorhandenes SBOM, überspringt die Katalogisierung und ist deutlich schneller |
| `purl:` / `cpes:`                               | reine Identifikatorlisten                                                    |

Als SBOM-Eingabe akzeptiert Grype **Syft JSON**, **SPDX** (JSON, XML, Tag-Value) und **CycloneDX** (JSON, XML).

> **Offener Punkt:** Yocto 6.0 erzeugt SPDX **3.0**, und die Syft-/Grype-Unterstützung für SPDX ist historisch auf 2.2/2.3 ausgerichtet. Ob die 3.0-Dokumente aus `create-spdx` direkt eingelesen werden, ist vor dem produktiven Einsatz zu verifizieren; andernfalls ist eine Konvertierung nach SPDX 2.3 oder CycloneDX vorzuschalten. Dieselbe Konvertierung wird laut Abschnitt 4 des Referenz-Setups ohnehin für Kunden gebraucht, die SPDX 2.2 erwarten.

## Aufruf

```bash
# Container-Image
grype alpine:latest

# Verzeichnis
grype dir:/srv/rootfs

# SBOM, der relevante Pfad für ein Wartungs-Monitoring
grype sbom:./registry/my-product/1.4.2/image.spdx.json

# aus der Pipeline
cat sbom.json | grype -o json
```

Ausgabeformate über `-o`: `table`, `json`, `cyclonedx`, `cyclonedx-json`, `sarif`, `template` (eigenes Go-Template über `-t`).

## Priorisierung und VEX

Grype bringt die Priorisierungsgrößen mit, die im [Glossary](../Glossary.md) beschrieben sind: **EPSS**, **CISA KEV** und einen daraus abgeleiteten Risk Score. Das ersetzt keine [SSVC](../Glossary.md#ssvc)-Entscheidung, liefert aber die Eingangswerte ohne zusätzlichen Feed.

VEX wird über **OpenVEX** unterstützt, sowohl zum Filtern als auch zum Anreichern:

```yaml
vex-documents:
  - ./registry/my-product/1.4.2/openvex.json
vex-add:
  - fixed
  - not_affected
```

Das passt direkt auf das Referenz-Setup: Dort wird OpenVEX als Konvertierungsziel des Yocto-VEX-Manifests geführt, ausdrücklich für externe Scanner. Ohne diesen Schritt bewertet Grype die Yocto-Triage-Entscheidungen nicht mit und meldet bereits abgearbeitete Fälle erneut.

## Konfiguration

Gesucht wird in dieser Reihenfolge: `./.grype.yaml`, `./.grype/config.yaml`, `~/.grype.yaml`, `$XDG_CONFIG_HOME/grype/config.yaml` (jeweils auch `.yml`). Die erste gefundene Datei gewinnt.

```yaml
# .grype.yaml
output: json
file: out/grype-report.json
fail-on-severity: high

only-fixed: true          # nur Befunde mit verfügbarem Fix
show-suppressed: true     # unterdrückte Treffer im Bericht sichtbar lassen

exclude:
  - "**/test/**"

search:
  scope: squashed         # alternativ all-layers, deep-squashed
  indexed-archives: true
  unindexed-archives: false

db:
  cache-dir: /var/cache/grype
  auto-update: false      # im Release-/Audit-Lauf zwingend
  validate-age: true
  max-allowed-built-age: 120h

ignore:
  - vulnerability: CVE-2026-12345
    package:
      name: libfoo

vex-documents:
  - ./openvex.json
```

Weitere relevante Schlüssel: `only-notfixed`, `ignore-wontfix` (Filter nach Fix-Status `fixed`, `not-fixed`, `unknown`, `wont-fix`), `registry.auth` mit `registry.ca-cert` und `registry.insecure-skip-tls-verify`, `match.<sprache>.using-cpes` zum Ein- und Ausschalten des CPE-Matchings je Ökosystem sowie `external-sources.enable` für Netzabfragen zur Laufzeit.

**`ignore` ist nicht der richtige Ort für Triage-Entscheidungen.** Es ist eine Werkzeugkonfiguration ohne Begründungsfeld und ohne Bindung an eine Produktversion. Die Bewertung gehört nach `CVE_STATUS` in die Rezepte und von dort über VEX in den Scanner, siehe Abschnitt 5.2 des Referenz-Setups.

## Datenbank und Offline-Betrieb

```bash
grype db status        # Metadaten und Alter der lokalen DB
grype db check         # Prüft, ob eine neuere DB vorliegt
grype db update        # Lädt die aktuelle DB
grype db import <datei|url>   # DB aus lokaler Quelle laden, für Airgap
grype db list          # verfügbare DBs
grype db providers     # welche Datenquellen in der DB stecken
grype db search ...    # DB direkt abfragen
grype explain          # Erläuterung zu einem Befund
```

Für einen auditierbaren Lauf gilt dasselbe Prinzip wie im Referenz-Setup für `cve-check`: **`db.auto-update: false` setzen und die Datenbank explizit über `grype db import` bereitstellen.** Nur dann ist nachvollziehbar, gegen welchen Datenstand ein Ergebnis entstanden ist, und nur dann ist der Lauf wiederholbar. Der Datenstand gehört zusammen mit dem Ergebnis in die Registry.

`grype db providers` ist dabei das Werkzeug, mit dem sich belegen lässt, welche Feeds ein Ergebnis überhaupt abdeckt.

## CI-Einsatz

`--fail-on <schwere>` setzt den Exit-Code **2**, sobald ein Befund die angegebene Schwere (`negligible`, `low`, `medium`, `high`, `critical`) erreicht oder überschreitet. Damit lässt sich ein Gate bauen, allerdings mit derselben Einschränkung, die im Referenz-Setup für CVSS-Schwellwerte gilt: Ein Schwellwert-Gate ist für Embedded Linux als alleinige Steuerung nicht durchhaltbar. Sinnvoller ist ein Gate auf **Regression**, also auf neue Befunde gegenüber dem letzten Stand, statt auf eine absolute Schwere.

## Bewertung für Yocto und Embedded

Das ist der Abschnitt, der über den Nutzen entscheidet.

**Was nicht funktioniert:**

- **Verzeichnis- oder Image-Scan eines Yocto-Rootfs.** Ein typisches Yocto-Image enthält keine Paketdatenbank, weil Paketverwaltung im Produktimage abgeschaltet ist. Grype findet dann bestenfalls Sprachpakete und dateibasierte Hinweise, aber nicht die eigentlichen Systempakete. Das Ergebnis sieht sauber aus und ist wertlos.
- **Distro-Feeds.** Es gibt keinen Yocto-Provider. Ohne Distro-Kontext fällt das Matching auf CPE gegen generische Quellen zurück, kennt also weder Backports der LTS-Linie noch die produktspezifische Konfiguration. Genau die Falsch-Positiven, die Abschnitt 5 des Referenz-Setups mit `cpe-stable-backport` und `not-applicable-config` behandelt, entstehen hier erneut.

**Was funktioniert:**

- **Scan des Build-Zeit-SBOMs** aus `create-spdx`, ergänzt um das nach OpenVEX konvertierte VEX-Manifest. Damit stimmt die Komponentenliste, weil sie aus dem Build stammt und nicht nachträglich aus dem Binärimage geraten wird, und die bereits getroffenen Triage-Entscheidungen werden mitgeführt.
- **Cross-Check gegen `sbom-cve-check`.** Unterschiedliche Datenquellen und unterschiedliche Matching-Logik decken jeweils Fälle auf, die der andere übersieht. Interessant sind die Differenzmengen, nicht die Schnittmenge.
- **Applikationsschicht.** Für Container, Python-, Node- und Rust-Abhängigkeiten oberhalb des Images ist Grype das passendere Werkzeug als die Yocto-Kette. Abschnitt 4.4 des Referenz-Setups führt genau das als eigenen Scan-Pfad.
- **Debian-basierte Systeme.** Wird statt Yocto eine Debian-Basis verwendet (siehe Abschnitt 16 in [Reference Yocto](./Reference_Yocto.md)), kehrt sich die Bewertung um: Dann liegt eine `dpkg`-Datenbank vor, der Distro-Kontext ist eindeutig, und der Debian Security Tracker ist als Provider enthalten. Grype wird damit vom Zweitscanner zum naheliegenden Primärwerkzeug.

## Vergleich der Scanner im Referenz-Setup

|                                | `cve-check`                         | `sbom-cve-check`      | **Grype**                                      | Trivy                         |
| ------------------------------ | ----------------------------------- | --------------------- | ---------------------------------------------- | ----------------------------- |
| Eingabe                        | Build-Metadaten                     | SPDX-SBOM + Yocto-VEX | SBOM, Image, Verzeichnis                       | SBOM, Image, Verzeichnis, IaC |
| Braucht Build-Umgebung         | ja                                  | nein                  | nein                                           | nein                          |
| Yocto-Kenntnis                 | vollständig                         | vollständig           | keine                                          | keine                         |
| Distro-Feeds                   | nein                                | nein                  | ja, breit                                      | ja, breit                     |
| Backport-Bewusstsein für Yocto | über `CVE_STATUS`                   | über `CVE_STATUS`     | nur über VEX                                   | nur über VEX                  |
| VEX-Eingabe                    | entfällt                            | Yocto-VEX-Manifest    | OpenVEX                                        | OpenVEX, CSAF                 |
| EPSS/KEV eingebaut             | nein                                | nein                  | ja                                             | teilweise                     |
| Rolle                          | Entwicklerfeedback im Merge-Request | Monitoring über Jahre | Cross-Check, Applikationsschicht, Debian-Basis | Alternative zu Grype          |

## Stolperfallen

- **Image statt SBOM scannen.** Bei Yocto-Images führt das systematisch zu falscher Vollständigkeit.
- **`db.auto-update` im Auditlauf aktiv lassen.** Das Ergebnis ist dann nicht reproduzierbar, weil der Datenstand unbekannt ist.
- **Fehlender Distro-Kontext.** Ohne `distro`-Qualifier oder `--distro` fehlen distributionsspezifische Treffer, ohne dass es auffällt.
- **`ignore`-Regeln als Triage-Ersatz.** Erzeugt eine zweite, unbegründete Wahrheit neben `CVE_STATUS` und fällt im Audit durch.
- **VEX nicht eingespeist.** Ohne `vex-documents` bewertet Grype die bereits abgearbeitete Menge erneut, und die Differenz zum Yocto-Ergebnis wird unlesbar.
- **`--fail-on` als einziges Gate.** Erzeugt denselben Druck zur Unterdrückung, den eine CVSS-Schwellwert-Policy erzeugt.
- **Ergebnis ohne Datenstand archivieren.** Ein Grype-Bericht ohne die zugehörige DB-Version ist als Nachweis nicht verwertbar.

## Quellen

- [anchore/grype auf GitHub](https://github.com/anchore/grype)
- [Grype CLI-Referenz](https://oss.anchore.com/docs/reference/grype/cli/)
- [Grype Konfigurationsreferenz](https://oss.anchore.com/docs/reference/grype/configuration/)
- [Scan Targets](https://oss.anchore.com/docs/guides/vulnerability/scan-targets/)
- [Unterstützte Betriebssysteme und Datenquellen](https://oss.anchore.com/docs/capabilities/all-os/)
- [Interpreting Results (EPSS, KEV, Risk Score)](https://oss.anchore.com/docs/guides/vulnerability/interpreting-results/)
- [anchore/syft](https://github.com/anchore/syft), [anchore/vunnel](https://github.com/anchore/vunnel)

Siehe auch: [Reference Yocto](./Reference_Yocto.md), [SBOM](../compliance/SBOM.md), [Maintenance](./Maintenance.md), [VEX / OpenVEX](../Glossary.md#vex--openvex), [Ericsson yocto-security-tools](./Yocto_Security_Tools.md)
