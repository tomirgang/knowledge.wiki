# Referenz-Setup: SBOM, VEX und CVE-Maintenance mit Yocto 6.0

Konzept für ein produktionstaugliches Build- und Wartungs-Setup auf Basis von **Yocto Project 6.0 „Wrynose"** (LTS, Release April/Mai 2026, Support bis mindestens April 2030). Ziel ist ein Setup, das die Nachweispflichten aus [SBOM](../compliance/SBOM.md) und [Maintenance](./Maintenance.md) technisch erfüllt, ohne dass der Wartungsaufwand mit der Zahl der CVEs mitwächst. Die Abschnitte 15 bis 18 gehen über Yocto hinaus, weil Produktlebensdauer, Basiswahl und Auslieferungsweg darüber mitentscheiden, ob das Setup trägt.

## 1. Zielbild und Abgrenzung

**Was das Setup leisten muss:**

| Anforderung                                  | Quelle                                     | Umsetzung im Setup                                                 |
| -------------------------------------------- | ------------------------------------------ | ------------------------------------------------------------------ |
| Vollständige, transitive Komponentenliste    | CRA Anhang VII, CISA Minimum Elements 2026 | Build-Zeit-SBOM (SPDX 3.0) aus `create-spdx`                       |
| Aussage zur tatsächlichen Betroffenheit      | CRA Anhang I Teil II, BSI TR-03183-2       | [VEX](../Glossary.md#vex--openvex) aus `vex`-Klasse + `CVE_STATUS` |
| Laufende Schwachstellenüberwachung           | CRA Art. 13/14, §524B Postmarket, UN-R155  | Nightly-Rescan gespeicherter SBOMs, **ohne Rebuild**               |
| Meldefähigkeit in 24 h                       | CRA Art. 14 (ab 11.09.2026)                | Vorbereitete CSAF-Pipeline, PSIRT-Kontakt, SBOM-Registry           |
| Reproduzierbarkeit des ausgelieferten Stands | ISO 26262-8, IEC 62443-4-1 SM-9/10         | Gepinnte Layer, `OEEquivHash`, Hash-Equivalence-Server             |
| Lizenz-Compliance                            | GPL/LGPL, OpenChain                        | Dieselbe SPDX-Datenbasis + `archiver`-Klasse                       |
| Ausrollbarkeit des Fixes im Feld             | CRA Anhang I Teil II, UN-R156, FDA §524B   | Signierter OTA-Kanal, siehe Abschnitt 18                           |

**Abgrenzung:** Dieses Konzept behandelt *Security Maintenance*, nicht funktionale Sicherheit. Wo Zulassungs- und Normenfragen auftauchen (Abschnitt 15.6), geht es um die Frage, was ein Sicherheitsupdate auslöst, nicht um den Sicherheitsnachweis selbst. Für die Frage, wie weit Linux überhaupt qualifizierbar ist, siehe [OSS Qualification](../compliance/OSS_Qualification.md). Die dortige Kernaussage gilt unverändert: Architektur so schneiden, dass Linux nicht sicherheitsverantwortlich ist.

### 1.1 Leitsätze

Fünf Aussagen tragen das gesamte Dokument. Jede Einzelentscheidung in den folgenden Abschnitten lässt sich auf eine davon zurückführen, und wo zwei Abschnitte zum selben Thema unterschiedlich klingen, geben sie die Richtung vor.

1. **Der Aufwand skaliert nicht mit der Zahl der CVEs, sondern mit der Zahl der Änderungen, die eine Requalifizierung auslösen.** Daraus folgt die Ablehnung der CVE-Anzahl als Steuerungsgröße (9.1), die Kadenzregel für den Kernel (6.3) und die gesamte Argumentation des langen Horizonts (15.1, 15.6).
2. **Build und Scan sind entkoppelt.** Das Lagebild muss länger leben als die Build-Umgebung, mit der der Stand entstanden ist (2, 6.1, 8).
3. **Die begründete Bewertung ist das Produkt, nicht der Patch.** Sie wird einmal getroffen, versioniert abgelegt und wiederverwendet. Führende Quelle ist der `CVE_STATUS`-Bestand in Git (5.2, 7, 15.8).
4. **Die Wartungsfähigkeit wird in der Entwicklungsphase festgelegt.** Basiswahl, Hardware-Reserve, Wartungsfläche und Update-Kanal sind später nicht mehr korrigierbar (3.1, 15.2 bis 15.5, 18.1).
5. **Ohne Auslieferungskanal ist alles davon Dokumentation.** Ein Fix, der das Gerät nicht erreicht, ist kein Fix (18).

### 1.2 Aufbau des Dokuments

| Teil                   | Abschnitte | Horizont und Zweck                                                                                                          |
| ---------------------- | ---------- | ----------------------------------------------------------------------------------------------------------------------------- |
| **A: Referenz-Setup**  | 1 bis 14   | Fünf Jahre, CRA-Fall. Der Betrieb unter der Annahme, dass die gewählte Basis über den Supportzeitraum versorgt wird         |
| **B: Langer Horizont** | 15         | 15 bis 25 Jahre, Automotive und Medical. Was gilt, wenn diese Annahme entfällt und ein Basiswechsel nicht verfügbar ist      |
| **C: Basisalternativen**| 16 bis 17 | Debian (16) und Buildroot (17) statt Yocto, jeweils mit derselben Zweiteilung nach Horizont                                  |
| **D: Auslieferung**    | 18         | Der OTA-Kanal. Voraussetzung für A und B gleichermaßen, hier zuletzt behandelt, weil er auf beiden aufsetzt                  |

**Wie die Teile zusammenhängen:** Teil A beschreibt den Normalbetrieb. Teil B nimmt ihm eine Annahme weg, nämlich die versorgte Basis, und leitet daraus ein anderes Regime ab: In der zweiten Hälfte eines langen Lebenszyklus ist die Antwort auf eine Schwachstelle überwiegend eine begründete Nichtbehebung mit kompensierender Maßnahme, nicht ein Patch. Das ist kein Widerspruch zu Teil A, sondern dessen Fortsetzung unter verschärfter Randbedingung. **Für Produkte, deren Lebensdauer den Versorgungszeitraum der Basis übersteigt, hat Teil B Vorrang, wo beide etwas zum selben Thema sagen.** Teil C beantwortet die Basisfrage und ist ebenfalls horizontabhängig zu lesen (16.7, 17.4); die drei Basen stehen in 17.8 nebeneinander. Teil D gilt unabhängig vom Horizont.

## 2. Architekturprinzip: Build und Scan entkoppeln

Der übliche Fehler ist, CVE-Prüfung als Build-Schritt zu betreiben. Dann ist das Lagebild nur so aktuell wie der letzte Build, und ein Rebuild eines zwei Jahre alten Release-Stands ist teuer bis unmöglich.

Das Referenz-Setup trennt daher zwei Kreisläufe:

```mermaid
flowchart LR
    subgraph Build["Build-Kreislauf (pro Release / pro Merge)"]
        A[bitbake-setup<br/>Configuration Template<br/>+ fixierte Revisionen] --> B[BitBake]
        B --> C[Image + SPDX 3.0 SBOM<br/>+ VEX-Manifest<br/>+ Lizenz-Manifest]
        C --> D[(SBOM-Registry<br/>signiert, unveränderlich)]
    end

    subgraph Monitor["Monitor-Kreislauf (täglich, ohne Rebuild)"]
        D --> E[sbom-cve-check<br/>gegen NVD + CVE-List<br/>EUVD über eigenen Konnektor]
        E --> F[Triage: VEX + KEV + EPSS + SSVC]
        F --> G[Ticket / Advisory / CSAF]
    end

    F -.->|CVE_STATUS zurück ins Rezept| A
```

Der gestrichelte Pfeil ist der wichtigste Teil: Jede Triage-Entscheidung wird als `CVE_STATUS` in Git zurückgeschrieben und erzeugt beim nächsten Build automatisch das passende VEX-Statement. Damit ist die Bewertung versioniert, reviewbar und auditierbar, und sie muss nicht zweimal getroffen werden.

## 3. Basis-Setup

### 3.1 Layer und Pinning mit `bitbake-setup`

Layer-Beschaffung und Build-Einrichtung erfolgen mit dem BitBake-eigenen Werkzeug **`bitbake-setup`** (`./bitbake/bin/bitbake-setup`). Es liest eine JSON-**Configuration Template**, klont die dort beschriebenen Sources auf die angegebenen Revisionen und erzeugt ein fertiges Build-Verzeichnis. Damit bleibt die Werkzeugkette innerhalb des Yocto-Projekts, ohne zusätzliche Abhängigkeit.

**Verzeichnislayout**, das `bitbake-setup init` anlegt:

```
./bitbake-builds/                     # Top Directory
├── site.conf                         # standortweite Einstellungen, über Setups geteilt
├── settings.conf                     # Settings des Top Directory
└── my-product-wrynose/               # Setup
    ├── build/                        # BitBake Build (conf/, init-build-env, tmp/)
    ├── config/                       # Configuration Instance, eigenes Git-Repo mit Historie
    └── layers/                       # verwaltete Layer + sources-fixed-revisions.json
```

Bemerkenswert für die Nachweisführung: Das `config/`-Verzeichnis ist selbst ein Git-Repository und führt eine Historie der Konfiguration und aller `update`-Läufe. Der Konfigurationsstand ist damit ohne zusätzliches Zutun versioniert.

**Configuration Template** für das Produkt:

```json
{
  "version": "1.0",
  "description": "My Product, Yocto 6.0 wrynose",

  "sources": {
    "bitbake": {
      "git-remote": {
        "uri": "https://git.openembedded.org/bitbake",
        "branch": "2.16",
        "rev": "<exakter SHA>"
      },
      "path": "bitbake"
    },
    "openembedded-core": {
      "git-remote": {
        "uri": "https://git.openembedded.org/openembedded-core",
        "branch": "wrynose",
        "rev": "<exakter SHA>"
      },
      "path": "openembedded-core"
    },
    "meta-openembedded": {
      "git-remote": {
        "uri": "https://git.openembedded.org/meta-openembedded",
        "branch": "wrynose",
        "rev": "<exakter SHA>"
      },
      "path": "meta-openembedded"
    },
    "meta-soc-vendor": {
      "git-remote": {
        "uri": "https://git.example.com/meta-soc-vendor",
        "branch": "wrynose",
        "rev": "<exakter SHA>"
      },
      "path": "meta-soc-vendor"
    },
    "meta-my-product": {
      "git-remote": {
        "remotes": {
          "origin": { "uri": "ssh://git@git.my-company.internal/meta-my-product" }
        },
        "branch": "main",
        "rev": "<exakter SHA>"
      },
      "path": "meta-my-product"
    }
  },

  "bitbake-setup": {
    "configurations": [
      {
        "bb-layers": [
          "openembedded-core/meta",
          "meta-openembedded/meta-oe",
          "meta-openembedded/meta-python",
          "meta-openembedded/meta-networking",
          "meta-soc-vendor",
          "meta-my-product"
        ],
        "bb-env-passthrough-additions": ["DL_DIR", "SSTATE_DIR"],
        "oe-fragments-one-of": {
          "machine": {
            "description": "Zielplattform",
            "options": [
              { "name": "machine/my-soc-evk",  "description": "Entwicklungsboard" },
              { "name": "machine/my-product",  "description": "Serienhardware" }
            ]
          }
        },
        "configurations": [
          {
            "name": "my-product",
            "description": "My Product, Release-Konfiguration",
            "oe-fragments": ["distro/my-distro"],
            "setup-dir-name": "my-product-wrynose-$machine",
            "notes": "Release-Builds: bitbake my-product-image"
          }
        ]
      }
    ]
  }
}
```

**Initialisierung**, im CI vollständig nicht-interaktiv:

```bash
git clone https://git.openembedded.org/bitbake
./bitbake/bin/bitbake-setup \
    --setting default top-dir-prefix /work \
    --setting default top-dir-name   bitbake-builds \
    init --non-interactive \
    ./config/my-product.conf.json \
    my-product machine/my-product

source /work/bitbake-builds/my-product-wrynose-machine_my-product/build/init-build-env
bitbake my-product-image
```

**Regeln für das Referenz-Setup:**

- **`rev` immer als exakter Commit-SHA**, nie als Branch-Name. `bitbake-setup` erlaubt beides. Bei einem Branch-Namen wird jeweils die Spitze ausgecheckt, und der Build ist damit nicht reproduzierbar. `branch` bleibt trotzdem gesetzt: Es wird geprüft, dass der `rev` tatsächlich auf diesem Branch liegt.
- **`sources-fixed-revisions.json` ist das Nachweisartefakt.** `bitbake-setup` schreibt die tatsächlich ausgecheckten Revisionen in diese Datei unter `layers/`. Sie hat das Format einer Source-Override-Datei und kann per `--source-overrides` wieder in ein `init` eingespeist werden. Damit lässt sich ein Release-Stand jederzeit exakt rekonstruieren, auch wenn die ursprüngliche Konfiguration einen Branch statt eines SHA nannte. **Diese Datei gehört pro Release in die Registry** (siehe Abschnitt 8).
- **Configuration Template ins Versionsverwaltungssystem**, entweder in einer eigenen Registry (Git-Repo mit `*.conf.json`-Dateien, per `registry`-Setting angebunden) oder als Datei neben dem Produkt-Layer. Für den zweiten Fall ist `bb-layers-file-relative` gedacht: Liegt `meta-my-product` im selben Repo wie die Konfigurationsdatei, wird der Layer relativ zur Konfigurationsdatei eingebunden, statt von `bitbake-setup` verwaltet zu werden.
- **LTS-Linie `wrynose` als einzige Basis**; Rezept-Upgrades erfolgen über die LTS-Stable-Updates, nicht durch selektives Cherry-Picking aus `master`. Ein Stable-Punktrelease innerhalb der gewählten Linie ist kein Basiswechsel und bleibt auch im langen Horizont zulässig; die Wahl der Linie selbst ist dagegen eine Einmalentscheidung mit der Bindungsdauer des Produkts, siehe 15.5.
- **Der BSP-Layer ist der kritische Punkt:** Ein SoC-Vendor-BSP, das nur bis Kernel 6.6 gepflegt wird, macht den CRA-Supportzeitraum von fünf Jahren technisch unerfüllbar. **Diese Frage gehört in die Bauteilauswahl, nicht in die Wartung** (Leitsatz 4, ausführlich in 15.9).

**Weitere nutzbare Mechanismen:**

| Befehl / Option                      | Nutzen im Wartungsbetrieb                                                                                                                                                                                                                   |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `bitbake-setup status`               | Zeigt Abweichungen zwischen Setup und Configuration Template, als CI-Gate geeignet, um Drift zu erkennen                                                                                                                                   |
| `bitbake-setup update`               | Bringt das Setup auf den Stand der Konfiguration. Arbeitet seit 6.0 **nicht-destruktiv**: lokale Commits in Layern werden auf die neue Upstream-Revision rebased, unversionierte Änderungen blockieren den Lauf statt still verlorenzugehen |
| `--rebase-conflicts-strategy=backup` | Sichert einen konfliktbehafteten Layer in ein Zeitstempel-Verzeichnis und klont neu, der sichere Weg in der Pipeline                                                                                                                       |
| `--no-network`                       | Arbeitet ausschließlich aus dem lokalen Cache. Für den Release-Build vorzusehen                                                                                                                                                             |
| `--source-overrides`                 | Testläufe gegen einen Entwickler-Branch, ohne die Produktkonfiguration anzufassen                                                                                                                                                           |
| `-L` / `--use-local-source`          | Bindet ein lokal verwaltetes Layer-Verzeichnis per Symlink ein, ohne dass `bitbake-setup` es anfasst                                                                                                                                        |
| `install-buildtools`                 | Buildtools-Tarball für Build-Hosts mit zu alter Toolchain; URL und SHA256 gehören in die Configuration Template, damit auch der Host-Toolstand fixiert ist                                                                                  |

### 3.2 Reproduzierbarkeit

Yocto 6.0 setzt `BB_SIGNATURE_HANDLER = "OEEquivHash"` und aktiviert `BB_HASHSERVE` per Default. Für das Referenz-Setup zusätzlich:

```bitbake
# conf/distro/my-distro.conf (Auszug)
BB_HASHSERVE = "auto"
BB_HASHSERVE_UPSTREAM = "hashserv.my-company.internal:8687"
SOURCE_DATE_EPOCH_FALLBACK = "1700000000"
INHERIT += "reproducible_build buildhistory"
BUILDHISTORY_COMMIT = "1"
```

`buildhistory` liefert nebenbei den Paket-/Größen-/Abhängigkeits-Diff zwischen zwei Releases, in Audits regelmäßig die schnellste Antwort auf „Was hat sich seit dem letzten Stand geändert?".

`bitbake-setup` richtet per Default (`common-sstate = yes`) ein gemeinsames sstate-Verzeichnis und eine gemeinsame Hash-Equivalence-Datenbank für alle Setups eines Top Directory ein. Sobald ein firmenweiter Hash-Equivalence-Server im Spiel ist, wie oben konfiguriert, gehört das abgeschaltet und sstate stattdessen explizit in der Build-Konfiguration gesetzt:

```bash
bitbake-setup settings set default common-sstate no
```

### 3.3 Source-Mirror

Ein eigener Premirror für `DL_DIR` ist keine Optimierung, sondern Voraussetzung: Ein Upstream-Tarball, der in Jahr 6 nicht mehr abrufbar ist, bricht den Reproduzierbarkeitsnachweis.

```bitbake
SOURCE_MIRROR_URL = "https://mirror.my-company.internal/sources/"
INHERIT += "own-mirrors"
BB_NO_NETWORK ?= "0"   # im Release-Build auf "1" setzen
```

Das `dl-dir`-Setting von `bitbake-setup` sollte auf **dasselbe** Verzeichnis zeigen wie `DL_DIR` des Builds. Dann liegt in einem einzigen Verzeichnis alles, was zum Aufsetzen *und* Bauen nötig ist, die Layer-Repositories eingeschlossen, und der Release-Build lässt sich mit `bitbake-setup --no-network` und `BB_NO_NETWORK = "1"` vollständig offline wiederholen. Genau das ist der Nachweis, der bei einem Audit in Jahr 6 verlangt wird.

```bash
bitbake-setup settings set default dl-dir /work/downloads
```

Zusätzlich `INHERIT += "archiver"` mit `ARCHIVER_MODE[src] = "patched"` für die GPL-Quellcode-Herausgabe. Dieselben Artefakte decken die Lizenzpflichten mit ab (Doppelnutzen, siehe [SBOM](../compliance/SBOM.md)).

### 3.4 Konfiguration je Build-Typ

Die einzelnen Schalter sind über die folgenden Abschnitte verteilt. Verbindlich ist ihre Zuordnung zu den drei Betriebsarten; sie ist die praktische Umsetzung von Leitsatz 2 und die Stelle, an der später nichts vermischt werden darf.

| Merkmal      | **Release-Build**                                                                    | **Nightly / Merge-Request**                              | **Monitoring** (ohne Build)                        |
| ------------ | ------------------------------------------------------------------------------------ | ---------------------------------------------------------- | ---------------------------------------------------- |
| `INHERIT`    | `vex`, `reproducible_build`, `buildhistory`, `own-mirrors`, `archiver`               | zusätzlich `cve-check`                                     | entfällt, kein BitBake beteiligt                    |
| Netzwerk     | aus: `BB_NO_NETWORK = "1"`, `bitbake-setup --no-network`                              | erlaubt, inklusive NVD-Download                            | erforderlich, gegen die CVE-Datenquellen            |
| Quellen      | ausschließlich Source-Mirror (3.3)                                                   | Mirror plus Upstream                                       | keine                                                |
| Erzeugt      | Image, SPDX 3.0, VEX-Manifest, Lizenz- und Quellarchive, Registry-Bündel (Abschnitt 8) | Entwicklerbefund, Datenqualitäts-Gate (4.3)                | Tageslagebild, Eskalationen (Abschnitt 10)          |
| Werkzeuge    | `bitbake`                                                                            | `bitbake`, `cve-check`, `sbom-cve-check-recipe`            | `sbom-cve-check` plus Zweitscanner (6.1)            |
| Reproduzierbar | ja, das ist der Zweck                                                              | nein, und das ist zulässig                                 | nicht anwendbar                                      |

Die wichtigste Zeile ist die zweite: Ein Release-Build, der Netzwerkzugriff braucht, ist der häufigste Einzelfehler dieses Setups (Abschnitt 13).

## 4. SBOM-Erzeugung

`create-spdx` ist in Yocto 6.0 über `INHERIT_DISTRO` **standardmäßig aktiv** und erzeugt SPDX 3.0. Die Variante `create-spdx-2.2` wurde in 6.0 entfernt. Wer noch SPDX 2.2 an Kunden liefert, konvertiert nachgelagert aus SPDX 3.0.

### 4.1 Konfiguration

```bitbake
# conf/distro/my-distro.conf (Auszug)

# create-spdx ist über INHERIT_DISTRO bereits aktiv.

SPDX_PRETTY = "1"
SPDX_INCLUDE_SOURCES = "1"
SPDX_INCLUDE_COMPILED_SOURCES = "1"

# Neu in 6.0, für Embedded der eigentliche Mehrwert:
SPDX_INCLUDE_KERNEL_CONFIG = "1"     # .config wird ins SBOM übernommen
SPDX_INCLUDE_PACKAGECONFIG = "1"     # welche Features waren an/aus

# VEX-Anteil im SPDX-Dokument: none | current | all (Default: current)
SPDX_INCLUDE_VEX = "all"

# Lieferantenangaben (CISA Minimum Elements)
SPDX_ORGANISATION = "My Company GmbH"
SPDX_PACKAGE_SUPPLIER = "Organization: My Company GmbH (psirt@my-company.example)"
SPDX_IMAGE_SUPPLIER  = "Organization: My Company GmbH (psirt@my-company.example)"
SPDX_SDK_SUPPLIER    = "Organization: My Company GmbH (psirt@my-company.example)"

# CI/CD-Traceability
SPDX_INVOKED_BY = "Tool: gitlab-ci"
SPDX_ON_BEHALF_OF = "Organization: My Company GmbH"
SPDX_INCLUDE_BITBAKE_PARENT_BUILD = "1"

# Eigene Annotationen (z. B. interne Freigabe-ID)
SPDX_CUSTOM_ANNOTATION_VARS = "MY_QUALIFICATION_ID MY_APPROVAL_TICKET"

# purl-Qualität verbessern (siehe 4.3)
SPDX_GIT_PURL_MAPPINGS = "gitlab.my-company.internal:pkg:generic"
```

`SPDX_INCLUDE_KERNEL_CONFIG` ist der praktisch wertvollste Schalter des 6.0-Releases: Die Kernel-`.config` ist genau die Information, die man bei der Triage von Kernel-CVEs braucht („Subsystem gar nicht einkompiliert") und die man sonst manuell nachreichen muss. Sie ist außerdem laut [OSS Qualification](../compliance/OSS_Qualification.md) ohnehin Teil des Konfigurationsnachweises.

### 4.2 Artefakte pro Build

| Artefakt         | Pfad                                                   | Zweck                                                      |
| ---------------- | ------------------------------------------------------ | ---------------------------------------------------------- |
| Image-SBOM       | `tmp/deploy/images/${MACHINE}/${IMAGE_NAME}.spdx.json` | Auslieferungs-SBOM, SPDX 3.0                               |
| VEX-Manifest     | `tmp/deploy/images/${MACHINE}/${IMAGE_NAME}.vex.json`  | Betroffenheitsaussagen (Endung neu in 6.0, vorher `.json`) |
| Rezept-SBOMs     | `tmp/deploy/spdx/`                                     | Feingranular, für Komponentenanalyse                       |
| CVE-Summary      | `tmp/deploy/cve/cve-summary.json`                      | Build-Zeit-Scan (optional, siehe 6.1)                      |
| Lizenz-Manifest  | `tmp/deploy/licenses/${IMAGE_NAME}/`                   | GPL-Compliance                                             |
| Quellcode-Archiv | `tmp/deploy/sources/`                                  | `archiver`-Klasse                                          |
| Buildhistory     | Git-Repo                                               | Diff zum Vorgänger-Release                                 |

Zusätzlich nützlich: `bitbake meta-world-recipe-sbom` (neu in 6.0) erzeugt SBOM-Dokumente für **alle** Rezepte des Build-Environments, unabhängig davon, ob sie im Image landen. Sinnvoll für die Layer-weite Komponenteninventur, nicht für das Auslieferungs-SBOM.

### 4.3 Datenqualität: der eigentliche Aufwand

Die SBOM-Erzeugung ist ein Einzeiler. Die Arbeit steckt in der Zuordenbarkeit; lückenhafte purl/CPE-Zuordnung ist laut [SBOM](../compliance/SBOM.md) der Hauptgrund für schlechte SBOM-Qualität.

**Maßnahmen, in dieser Reihenfolge:**

1. **`CVE_PRODUCT` in eigenen und angepassten Rezepten setzen.** Default ist `BPN`; das trifft bei einem Rezept `libfoo-native` oder `my-vendor-openssl` daneben. Format `vendor:product`, mehrere Paare möglich:
  ```bitbake
   CVE_PRODUCT = "openssl:openssl"
   CVE_VERSION = "${@d.getVar('PV').split('+')[0]}"
  ```
2. **`SPDX_PACKAGE_URLS`** (ersetzt das in 6.0 deprecated `SPDX_PACKAGE_URL`) für Komponenten, deren purl nicht automatisch ableitbar ist, typisch bei Vendor-Blobs und internen Rezepten.
3. **`SPDX_GIT_PURL_MAPPINGS`** für interne Git-Hosts, damit eigene Komponenten überhaupt eine stabile purl bekommen.
4. **`SPDX_CONCLUDED_LICENSE`** dort, wo die automatische Lizenzerkennung nachweislich falsch liegt, mit Begründung im Commit.

**Regressionsschutz:** Ein CI-Gate, das die Anzahl der Komponenten ohne purl/CPE zählt und einen Anstieg gegenüber dem letzten Release als Fehler wertet. Ohne dieses Gate erodiert die Datenqualität mit jedem neuen Rezept.

### 4.4 Was das SBOM nicht abdeckt

- **Vorkompilierte Vendor-Binaries** (Firmware-Blobs, proprietäre GPU-Treiber, `-bin`-Rezepte): erscheinen als Komponente, aber ohne belastbare Version. Hier ist ergänzende **Binäranalyse** nötig, als Ergänzung und nicht als Ersatz.
- **Zugekaufte BSPs ohne Quellen:** SBOM vom Lieferanten vertraglich einfordern, inklusive Update-Zusage über die geplante Produktlebensdauer. Fehlt das, ist es ein Beschaffungs-, kein Engineering-Problem.
- **Applikationsschicht** (Container, Python-/Node-/Rust-Abhängigkeiten oberhalb des Images): eigener Scan (OSV.dev), Ergebnis in dasselbe SBOM mergen.

## 5. VEX

### 5.1 Erzeugung

```bitbake
INHERIT += "vex"
```

Die `vex`-Klasse erzeugt pro Rezept `${CVE_CHECK_DIR}/${PN}_cve.json` und aggregiert beim Image-Build zu `${IMAGE_NAME}.vex.json`. Sie braucht **keine** CVE-Datenbank und keinen Netzwerkzugriff, sie exportiert nur, was die Metadaten über Patch-Stand und `CVE_STATUS` hergeben. Deshalb ist sie im Release-Build praktisch kostenlos und sollte immer aktiv sein.

### 5.2 `CVE_STATUS` als Träger der Triage-Entscheidung

```bitbake
# In meta-my-product/recipes-kernel/linux/linux-my-soc_%.bbappend
CVE_STATUS[CVE-2026-12345] = "not-applicable-config: \
    CONFIG_BLUETOOTH ist im Produkt nicht gesetzt, Subsystem nicht einkompiliert. \
    Bewertet 2026-08-14, Ticket SEC-4711."

CVE_STATUS[CVE-2026-23456] = "cpe-stable-backport: \
    Fix in 6.18.y als c0ffee1234 enthalten, NVD listet nur Mainline 6.19."
```

Für Sammelfälle:

```bitbake
CVE_STATUS_GROUPS = "CVE_STATUS_NO_NETWORK"
CVE_STATUS_NO_NETWORK = "CVE-2026-1111 CVE-2026-2222 CVE-2026-3333"
CVE_STATUS_NO_NETWORK[status] = "not-applicable-config: \
    Gerät hat keinen exponierten Netzwerkdienst, betroffener Codepfad nicht erreichbar."
```

**Die verfügbaren Status-Reasons** (aus `meta/conf/cve-check-map.conf`) und ihre Abbildung:

| Reason                     | Mapping   | Typische Anwendung im Embedded-Kontext                                                |
| -------------------------- | --------- | ------------------------------------------------------------------------------------- |
| `patched`                  | Patched   | intern gesetzt, wenn Fix erkannt wurde                                                |
| `backported-patch`         | Patched   | eigener Backport, den kein Tracker kennt                                              |
| `cpe-stable-backport`      | Patched   | **Der wichtigste Fall:** LTS-Kernel trägt den Fix, NVD kennt nur die Mainline-Version |
| `fixed-version`            | Patched   | NVD-Versionsangabe fehlt oder ist falsch                                              |
| `fix-file-included`        | Patched   | automatisch, Patchdatei im `SRC_URI`                                                  |
| `version-not-in-range`     | Patched   | automatisch aus dem Scan                                                              |
| `unpatched`                | Unpatched | offen, Behandlung erforderlich                                                        |
| `vulnerable-investigating` | Unpatched | Upstream bestätigt, noch kein Fix                                                     |
| `version-in-range`         | Unpatched | automatisch aus dem Scan                                                              |
| `cpe-incorrect`            | Ignored   | NVD trifft eine andere Komponente                                                     |
| `disputed`                 | Ignored   | Upstream weist die Einstufung zurück                                                  |
| `not-applicable-config`    | Ignored   | **Der zweitwichtigste Fall:** Kernel-Config / `PACKAGECONFIG` schließt aus            |
| `not-applicable-platform`  | Ignored   | betrifft Windows, andere Distro, andere Architektur                                   |
| `upstream-wontfix`         | Ignored   | bekannt, wird bewusst nicht gefixt                                                    |
| `unknown`                  | Unknown   | Datenlage reicht nicht                                                                |

**Verbindliche Konvention für das Setup:** Jeder `CVE_STATUS`-Eintrag enthält (a) einen der obigen Reasons, (b) eine sachliche Begründung, (c) Datum und (d) Ticket-Referenz. Ein Eintrag ohne Begründung ist im Audit wertlos und im Review abzulehnen. `CVE_CHECK_IGNORE` ist deprecated und darf nicht verwendet werden.

**Führende Quelle.** Der `CVE_STATUS`-Bestand in Git ist die einzige verbindliche Ablage der Triage-Entscheidung (Leitsatz 3). Ticketsystem und Triage-Datenbank, aus der die Advisories nach 5.3 und 9.2 erzeugt werden, sind abgeleitete Sichten: Sie tragen Zuständigkeit, Zeitstempel, Advisory-Text und Meldestatus, aber keine Bewertung, die nicht in Git steht. Diese Festlegung entscheidet zwei sonst offene Fragen: Eine Bewertung, die nur im Ticket existiert, gilt als nicht getroffen und taucht im nächsten Scan wieder auf, und der Bewertungsbestand überlebt nach 15.8 jedes Werkzeug, mit dem er einmal verwaltet wurde.

### 5.3 Formatwahl

| Zweck                                             | Format                                    | Erzeugung                                     |
| ------------------------------------------------- | ----------------------------------------- | --------------------------------------------- |
| Build-intern, Werkzeugkette                       | Yocto-VEX-Manifest / SPDX-3.0-eingebettet | `vex`-Klasse, `SPDX_INCLUDE_VEX`              |
| Automatisierte Weitergabe, Scanner (Trivy, Grype) | **OpenVEX**                               | Konvertierung aus dem VEX-Manifest, `vexctl`  |
| Formale Kommunikation nach außen, BSI-Erwartung   | **CSAF 2.0 VEX-Profil**                   | aus der Triage-Datenbank über dem `CVE_STATUS`-Bestand (5.2), nicht aus dem Build |

Siehe [VEX / OpenVEX](../Glossary.md#vex--openvex). Wichtig: VEX-Aussagen sind produkt- **und** versionsspezifisch und veralten mit jedem Build. Ein einmalig erstelltes VEX-Dokument ist kein Asset, sondern ein Haftungsrisiko. Das betrifft das Dokument, nicht die Entscheidung: Solange die Komponentenversion unverändert bleibt, behält der `CVE_STATUS`-Eintrag seine Gültigkeit (15.2), das Dokument muss trotzdem je Release neu erzeugt werden, weil laufend neue Befunde hinzukommen.

## 6. CVE-Erkennung

### 6.1 Zwei Werkzeuge, zwei Aufgaben

|                           | `cve-check`                          | `sbom-cve-check` (neu in 6.0)              |
| ------------------------- | ------------------------------------ | ------------------------------------------ |
| Wann                      | während des Builds                   | nach dem Build, auf dem SBOM               |
| Braucht Build-Umgebung    | ja                                   | nein                                       |
| Braucht Netzwerk im Build | ja (NVD-Update)                      | nein                                       |
| Datenquellen              | NVD                                  | NVD **und** CVE-List                       |
| Laufzeit                  | Build-Overhead, DB-Download          | Sekunden bis ~2 Minuten                    |
| Klassen                   | `cve-check`                          | `sbom-cve-check`, `sbom-cve-check-recipe`  |
| Eignung                   | Entwickler-Feedback im Merge-Request | **Kontinuierliches Monitoring über Jahre** |

**Empfehlung für das Referenz-Setup**, die Zuordnung zu den Build-Typen steht in 3.4:

- **Release-Build:** `vex` immer, `cve-check` **nie**. Ein Release-Build, der eine externe Datenbank zieht, ist nicht reproduzierbar und nicht netzwerkfrei baubar.
- **Nightly-Build / Merge-Request:** `cve-check` für schnelles Entwicklerfeedback, mit `sbom-cve-check-recipe` für Rezept-Analysen ohne Kompilierung. Der Befund hat hier den Charakter eines Hinweises an die Entwicklung, nicht den einer Bewertung: Bewertet wird ausschließlich im Monitoring-Kreislauf, mit dem Ergebnis nach 5.2.
- **Monitoring:** `sbom-cve-check` gegen die in der Registry abgelegten SBOMs. Das ist der Pfad, der auch für ein Release aus dem Jahr 2027 im Jahr 2031 noch funktioniert.
- **Cross-Check:** ein zweiter Scanner mit anderer Datenbasis gegen dasselbe SBOM, praktisch [Grype](./Grype.md). Ein einzelner Scanner als alleinige Wahrheit ist über einen Produktlebenszyklus zu riskant; abweichende Befunde beider Werkzeuge sind ein eigener Triage-Eingang. Bei einer Debian-Basis kehrt sich die Rollenverteilung um, siehe 16.6.

```bash
# Monitoring-Lauf, kein Yocto nötig
sbom-cve-check \
  --sbom-path        registry/my-product/1.4.2/image.spdx.json \
  --yocto-vex-manifest registry/my-product/1.4.2/image.vex.json \
  --export-type      yocto-cve-check-manifest \
  --export-path      out/my-product-1.4.2-$(date +%F).json
```

### 6.2 Datenquellen

Gemäß [Maintenance](./Maintenance.md) ist die Quellenlandschaft im Umbruch. Für das Setup:

- **NVD** als Primärquelle der Werkzeuge, aber nicht als alleinige Wahrheit behandeln.
- **CVE-List** (direkt von den CNAs) parallel, `sbom-cve-check` unterstützt beides. Der Kernel-CNA publiziert dort schneller als die NVD anreichert.
- **EUVD (ENISA)** als zweite Quelle einbinden, spätestens weil NIS2-Pflichten daran hängen und ENISA seit November 2025 CVE Root für europäische Einrichtungen ist. Werkzeugseitig ist die Anbindung noch nicht abgedeckt, ein eigener Konnektor ist einzuplanen (Abschnitt 14).
- **Yocto-Project-eigene CVE-Berichte je Release-Branch** als Orientierung für die Core-Layer. Sie sind hilfreich, aber ausdrücklich **kein** Ersatz für die eigene Bewertung: Es gibt keinen von Scannern konsumierbaren Yocto-Feed mit Backport-Bewusstsein, wie ihn eine Distribution führt (Vergleich in 16.3). Genau diese Lücke füllen `CVE_STATUS` und VEX.
- **CISA KEV** und **EPSS** als Priorisierungs-Feeds, täglich abgerufen. EPSS-Werte sind volatil; ein zum Release eingefrorener Score ist wertlos (siehe [EPSS](../Glossary.md#epss)).

### 6.3 Sonderfall Kernel

Die CVE-Flut des Kernel-CNA (432 CVEs in unter 48 Stunden im Juli 2026) macht Ticket-pro-CVE unmöglich. Das Setup begegnet dem dreifach:

1. **Kadenz statt Triage:** Verbindliche Regel „aktueller Stable-Punktrelease der gewählten LTS-Linie innerhalb von *n* Wochen", nicht „jede Kernel-CVE wird einzeln bewertet". Yocto 6.0 liefert Linux 6.18 LTS als Referenz. Die Regel ersetzt die Triage nicht, sie legt fest, welche Menge überhaupt in sie gelangt. Sie ist selbst eine begründete, datierte und freigegebene Entscheidung auf Komponentenebene und wird als Policy geführt, damit Abschnitt 7 nicht so gelesen wird, als müsse jede einzelne Kernel-CVE einen eigenen `CVE_STATUS`-Eintrag bekommen.
2. **Automatische Vorfilterung:** Das Skript `generate-cve-exclusions.py` aus dem Yocto Security Manual (Abschnitt „Linux kernel vulnerabilities") erzeugt aus den Kernel-CVE-Daten fertige `CVE_STATUS`-Einträge für die gewählte Kernel-Version. Zusammen mit `SPDX_INCLUDE_KERNEL_CONFIG` und der Prüfung gegen die tatsächlich kompilierten Quelldateien reduziert das den manuellen Anteil erheblich. Das Ergebnis ist maschinell erzeugt und trägt keine produktbezogene Begründung; es ersetzt die Konvention aus 5.2 für die Restmenge nicht.
3. **Restmenge per SSVC:** Nur was nach 1 und 2 übrig bleibt, geht in den Entscheidungsbaum.

**Vorab mit Prüfern und Kunden klären:** Eine Policy „alles ab CVSS 7.0 wird gepatcht" ist unter dem CNA-Modell mengenmäßig nicht durchhaltbar. Die risikobasierte Begründung (Kernel-Config, deaktivierte Subsysteme, kein Multi-User-Betrieb, keine unprivilegierten Namespaces) gehört dokumentiert **bevor** der erste Audit stattfindet, nicht danach.

## 7. Triage und Priorisierung

Eingangsgrößen und ihre jeweilige Rolle sind im [Glossary](../Glossary.md) beschrieben; hier die Verschaltung:

```
   SBOM  ──►  Scan  ──►  Rohbefunde
                             │
              VEX ───────────┤  entfernt, was nachweislich nicht betrifft
                             ▼
                        Restmenge
                             │
   CVSS 4.0 (Schwere) ───────┤
   EPSS (Wahrscheinlichkeit) ┤ ──►  SSVC-Entscheidungsbaum  ──►  Track | Track* | Attend | Act
   CISA KEV (Ausnutzung) ────┘                                         │
                                                                       ▼
                                            Fix / Mitigation / Advisory / dokumentiertes Akzeptieren
```

**Feste Regeln des Setups:**

- **KEV-Treffer eskaliert immer**, unabhängig vom CVSS-Score, aber erst nach VEX-Prüfung. Eine ausgenutzte Schwachstelle in nicht erreichbarem Code bleibt irrelevant.
- **SSVC-Baum wird einmal produktspezifisch festgelegt** und dann unverändert angewendet. Der Nutzen liegt in der Nachvollziehbarkeit, nicht in der Feinjustierung.
- **Jede Entscheidung über die Restmenge endet in `CVE_STATUS`**, auch „Act". Dann eben mit `backported-patch` nach dem Fix. Eine Entscheidung, die nur im Ticketsystem steht, taucht im nächsten Scan wieder auf (5.2).
- **Mengenentscheidungen werden nicht als Einzeleinträge geführt.** Die Kernel-Kadenz aus 6.3 und Sammelfälle wie `CVE_STATUS_NO_NETWORK` sind der richtige Ort dafür. Wer versucht, sie in Einzelbewertungen aufzulösen, erzeugt genau den Aufwand, den Leitsatz 1 vermeiden soll.
- **Kein CVSS-Schwellwert als alleiniges Steuerungsmaß.** Siehe [CVSS 4.0](../Glossary.md#cvss-40).

Für den nachgelagerten Schritt, das Backporten des Upstream-Fixes auf die eingefrorene Rezeptversion, siehe [Ericsson yocto-security-tools](./Yocto_Security_Tools.md). Die Werkzeuge lesen die `cve-summary.json` ein, also entweder das Ergebnis von `cve-check` oder den gleichnamigen Export von `sbom-cve-check` (6.1), und respektieren bestehende `CVE_STATUS`-Einträge.

## 8. SBOM-Registry und Release-Artefakte

Pro Release wird ein unveränderliches, signiertes Bündel abgelegt:

```
registry/my-product/1.4.2/
├── image.spdx.json           # SPDX 3.0, Auslieferungs-SBOM
├── image.vex.json            # VEX-Manifest zum Build-Zeitpunkt
├── openvex.json              # konvertiert, für externe Scanner
├── licenses/                 # Lizenz-Manifeste
├── my-product.conf.json           # Configuration Template des Builds
├── sources-fixed-revisions.json   # exakte Layer-SHAs, als Source-Override wiederverwendbar
├── config-instance-ref.txt        # Commit im config/-Repo des Setups
├── kernel.config             # ausgelieferte .config
├── buildhistory-ref.txt      # Commit im Buildhistory-Repo
├── manifest.sha256
└── manifest.sha256.sig       # Signatur (cosign / GPG)
```

**Anforderungen:**

- **Unveränderlich.** Ein nachträglich korrigiertes SBOM ist ein neues SBOM mit eigener Version.
- **Retention ≥ Supportzeitraum + Puffer.** CRA verlangt mindestens fünf Jahre, Medizintechnik eher 10+. Die Registry überlebt damit typischerweise das Build-System, noch ein Grund, das Monitoring nicht von BitBake abhängig zu machen. Für Lebensdauern jenseits des CRA-Horizonts gilt die Bemessung aus 15.8, dort 30 Jahre einschließlich Migrationsplan.
- **Über eine API abfragbar**, denn die 24-Stunden-Meldefrist des CRA lässt keinen Raum für „Wer hat nochmal das SBOM von 1.4.2?".
- **Verknüpft mit der Feldbestandsliste:** Welche Seriennummern / Fahrzeuge / Geräte tragen welchen Software-Stand? Ohne diese Zuordnung ist das beste SBOM im Incident-Fall nutzlos. Gefüllt wird diese Zuordnung aus der Rollout-Telemetrie, siehe 18.5.

**Erweiterungen des Bündels an anderer Stelle.** Das Bündel ist der Anker der gesamten Nachweisführung und wächst an drei Stellen: um Testevidenz und Prüfstandskonfiguration (15.7), um den archivierten Build-Container samt Buildtools (15.8) und um das Update-Bundle mit Signatur und Rollout-Policy (18.5). Wer nur diesen Abschnitt umsetzt, hat den Stand belegt, aber nicht seine Herstellbarkeit und nicht seine Ausrollbarkeit.

## 9. Reporting

### 9.1 Intern (Engineering / Management)

| Kennzahl                                                | Aussage                                    |
| ------------------------------------------------------- | ------------------------------------------ |
| Offene `Unpatched` nach SSVC-Kategorie `Act` / `Attend` | Arbeitsvorrat mit Dringlichkeit            |
| Alter der ältesten offenen `Act`-Position               | Reaktionsfähigkeit                         |
| Anteil Komponenten ohne purl/CPE                        | SBOM-Datenqualität                         |
| Anteil `CVE_STATUS`-Einträge ohne Begründung/Ticket     | Auditfähigkeit                             |
| Abstand zum aktuellen LTS-Stable-Kernel                 | Kadenz-Einhaltung                          |
| Komponenten mit EOL-Upstream                            | Strukturrisiko, wichtigste Größe überhaupt |

Bewusst **nicht** als KPI: die absolute CVE-Anzahl. Sie ist seit dem Kernel-CNA-Modell als Steuerungsgröße gescheitert und erzeugt falsche Anreize (Leitsatz 1).

**Zusätzlich für den langen Horizont und den Auslieferungskanal.** Die Teile B und D fordern an mehreren Stellen Kennzahlen nach; sie sind hier gesammelt, damit das Reporting eine einzige Definition hat:

| Kennzahl                                                          | Aussage                                                   | Quelle |
| ----------------------------------------------------------------- | ---------------------------------------------------------- | ------ |
| Patch-Bestand je Rezept (Anzahl und Zeilenumfang)                 | Rückportierbarkeit, Frühindikator der Wartungsklippe      | 15.4   |
| Abstand zur Flash-Slot-Grenze, aktuelle und nächste Basis         | Ausrollbarkeit künftiger Fixes                            | 15.5   |
| Abstand zum validierten Zeitbudget, aktuelle und nächste Basis    | Machbarkeit eines Basiswechsels                           | 15.5   |
| Restlaufzeit der zugesagten Versorgung je Basisbaustein           | Vorlauf für Basiswahl und Übergangsplanung                | 15.5, 16.7 |
| Anzahl gleichzeitig versorgter Baselines                          | Vervielfachung von Triage, Test und Registry-Pflege        | 15.9   |
| Anzahl selbst gewarteter Pakete beziehungsweise Rezepte           | Eigenwartungslast nach Ende der Fremdversorgung           | 16.7   |
| Zeit von der Bewertung bis zur Abdeckung eines Flottenanteils      | Tatsächliche Reaktionszeit, nicht nur Fix-Bereitstellung  | 18.4   |
| Anteil Geräte ohne Update-Check seit *n* Tagen                    | Funktionsfähigkeit des Auslieferungskanals                | 18.4   |

### 9.2 Extern (Kunden, Behörden)

- **CSAF 2.0** Advisories, generiert aus der Triage-Datenbank über dem `CVE_STATUS`-Bestand (5.2), publiziert über `https://my-company.example/.well-known/csaf/provider-metadata.json`; Verweis in `security.txt`. BSI TR-03183-3 setzt CSAF faktisch voraus.
- **SBOM auf Anfrage** an die Marktüberwachung, nach CRA Anhang VII Teil der technischen Dokumentation, keine Veröffentlichungspflicht.
- **Coordinated Vulnerability Disclosure Policy** nach ISO/IEC 29147/30111, mit benanntem PSIRT-Kontakt.
- **CRA-Meldewege:** Zugang zur Single Reporting Platform eingerichtet und **getestet**, bevor die Fristen ab 11.09.2026 greifen. 24 h Frühwarnung / 72 h Meldung / 14 Tage Abschlussbericht lassen keinen Raum für Recherche oder Zugangsklärung.

## 10. Wartungskadenz

Die folgende Kadenz gilt für die **aktive Phase**, also solange die gewählte Basis mit Stable-Updates versorgt wird. Sie ist damit die Kadenz des CRA-Horizonts. Wie sich Takt und Wartungsergebnis danach verschieben, wenn die Basis eingefroren ist und nur noch rückportiert wird, steht in 15.10; die dortige Tabelle setzt diese hier fort und ersetzt sie nicht.

| Takt          | Tätigkeit                                                                                                                      |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Täglich       | `sbom-cve-check` gegen alle aktiven Release-SBOMs; KEV- und EPSS-Feed aktualisieren                                            |
| Täglich       | Rollout- und Erreichbarkeitsstatus der Flotte prüfen (Abschnitt 18.4)                                                          |
| Täglich       | Automatische Eskalation bei KEV-Treffer oder SSVC `Act`                                                                        |
| Wöchentlich   | Triage-Runde für die Restmenge; `CVE_STATUS`-Merge-Requests reviewen                                                           |
| Monatlich     | LTS-Stable-Update: neue SHAs in die Configuration Template, `bitbake-setup status` → `update`, Nightly-Build, Regressionstests |
| Quartalsweise | Wartungsrelease; SBOM/VEX neu erzeugen und in die Registry legen                                                               |
| Halbjährlich  | EOL-Review der Komponenten und des BSP; Prüfung, ob der Supportzeitraum noch erfüllbar ist                                     |
| Jährlich      | Review von SSVC-Baum, CVE-Policy und Meldeprozess; Trockenübung des 24-h-Meldewegs                                             |
| Ad hoc        | Security-Release bei `Act`; getrennt von Funktionsupdates ausliefern (CRA-Anforderung)                                         |

## 11. Rollen

| Rolle                     | Verantwortung                                                                     |
| ------------------------- | --------------------------------------------------------------------------------- |
| **Yocto-/BSP-Maintainer** | Layer-Pinning, LTS-Updates, Reproduzierbarkeit, Build-Infrastruktur               |
| **SBOM-Owner**            | Datenqualität (`CVE_PRODUCT`, purl), Registry, Lieferanten-SBOMs                  |
| **PSIRT**                 | Triage-Entscheidungen, CSAF-Advisories, Meldefristen, externer Kontakt            |
| **Produktverantwortung**  | Supportzeitraum-Zusage, Bauteilauswahl unter EOL-Gesichtspunkten, Risikoakzeptanz |
| **QM / Compliance**       | Auditvorbereitung, Normenmapping, Nachweisführung                                 |

Die Trennung von SBOM-Owner und PSIRT ist wichtig: Datenqualität und Bewertung sind verschiedene Fähigkeiten und geraten sonst in Interessenkonflikt.

Zwei Zuständigkeiten kommen mit den Teilen B bis D hinzu und sind zu benennen, weil sie sonst zwischen den Rollen liegen bleiben: der **Auslieferungskanal** einschließlich Schlüsselverwaltung, Rollout-Policy und Flottenerreichbarkeit (Abschnitt 18), und nach Ende der Fremdversorgung die **eigene Paket- beziehungsweise Backport-Wartung** (15.5, 16.7). Für beide gilt die Anforderung aus 15.9: Über die Produktlebensdauer wechseln die Personen, der begründete `CVE_STATUS`-Bestand ist das, was bleibt.

## 12. Nachweismapping CRA Anhang I Teil II

| CRA-Anforderung                                            | Artefakt im Setup                                                                    |
| ---------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| Schwachstellen identifizieren und dokumentieren            | SPDX-3.0-SBOM je Release in der Registry                                             |
| Unverzüglich beheben                                       | Wartungskadenz (Abschnitt 10) + Security-Release-Prozess                             |
| Regelmäßig testen                                          | Nightly-Build mit `cve-check`, Regressionstests, Fuzzing der externen Schnittstellen |
| Informationen über behobene Schwachstellen veröffentlichen | CSAF-Advisories, Release Notes                                                       |
| CVD-Policy betreiben                                       | Policy nach ISO/IEC 29147/30111, publiziert                                          |
| Kontaktkanäle bereitstellen                                | `security.txt`, PSIRT-Postfach                                                       |
| Updates kostenlos und getrennt von Funktionsupdates        | Separate Security-Release-Linie                                                      |
| Sicher ausliefern können                                   | Signierter OTA-Kanal mit Anti-Rollback (Abschnitt 18)                                |
| Betroffenheit bewerten                                     | VEX-Manifest + dokumentierte SSVC-Entscheidungen                                     |

Das Mapping deckt den CRA ab. Die sektorspezifischen Anforderungen aus UN-R155 und UN-R156, ISO 26262-8, ISO 24089, IEC 62304, IEC 81001-5-1 und FDA §524B sind in 15.6 behandelt. Die Artefakte sind dieselben, unterschiedlich sind die Adressaten und die Frage, was eine erneute Genehmigungshandlung auslöst.

Fuzzing der externen Schnittstellen ist bewusst mit aufgeführt: Nach den Erfahrungen aus [OSS Qualification Talk](../compliance/OSS_Qualification_Talk.md) liefert es auch im Kernel relevante Befunde, hat aber hohen Initialaufwand (syzkaller), also früh einplanen und nicht nachrüsten.

## 13. Bekannte Stolperfallen

Die folgenden Punkte betreffen das Referenz-Setup selbst. Die Stolperfallen des Auslieferungskanals stehen in 18.6, die einer Debian-Basis in 16.4, 16.7 und 16.8, die einer Buildroot-Basis in 17.4 und 17.6, und die des langen Horizonts sind über 15.2 bis 15.9 verteilt und in 15.11 zusammengefasst.

- **Release-Build mit Netzwerkzugriff.** `cve-check` im Release-Build zieht die NVD-Datenbank und macht den Build nicht reproduzierbar. Trennen.
- **VEX ohne Begründung.** `CVE_STATUS[...] = "ignored: siehe Ticket"` ohne Reason und Sachargument fällt im Audit durch und ist schlimmer als kein Eintrag.
- **SBOM nur zum Release.** Wenn das SBOM erst im Release-Zweig entsteht, fehlt der Regressionsschutz für die Datenqualität.
- **Vendor-BSP mit kürzerem Support als das Produkt.** Der teuerste Fehler, und er wird in der Bauteilauswahl gemacht, nicht in der Wartung.
- **Nachträgliches Image-Scanning statt Build-Zeit-SBOM.** Deutlich ungenauer bei lokal gepatchten Quellen und Cross-Compilation.
- **Kein Source-Mirror.** In Jahr 6 verschwundene Upstream-Tarballs brechen den Reproduzierbarkeitsnachweis.
- **Branch-Name statt SHA im `rev`-Feld.** `bitbake-setup` akzeptiert beides klaglos; der Build sieht identisch aus und ist trotzdem nicht reproduzierbar. Mindestens `sources-fixed-revisions.json` pro Release archivieren.
- **`bitbake-setup update` ohne vorheriges `status`.** Der Lauf rebased lokale Commits in Layern. Das ist gewollt und meist richtig, aber im CI gehört `--rebase-conflicts-strategy=backup` gesetzt, damit ein Konflikt die Pipeline nicht mit halb rebasetem Layer zurücklässt.
- **CVE-Anzahl als KPI.** Erzeugt Druck, `Ignored` zu setzen statt zu bewerten.
- **Feldbestand nicht mit Release-Ständen verknüpft.** Im Incident lässt sich dann nicht sagen, welche Geräte betroffen sind.
- **SPDX-2.2-Erwartung beim Kunden.** In 6.0 entfernt; Konvertierung aus SPDX 3.0 einplanen, nicht erst beim ersten Kundenaudit merken.

## 14. Offene Punkte

Offen im Sinne von Teil A, also am Referenz-Setup selbst. Was für den langen Horizont zusätzlich fehlt, ist in 15.11 gesammelt.

- Stand Ende Juli 2026 ist **keine harmonisierte CRA-Norm** im EU-Amtsblatt zitiert. Bis dahin muss direkt gegen Anhang I nachgewiesen werden; EN 40000-1-3 ist zu beobachten.
- **IEC 62304 Edition 2** (erwartet August 2026) ändert für Medizinprodukte das Klassenschema; die harmonisierte Fassung bleibt vorerst EN 62304:2006+A1:2015.
- Die **EUVD**-Anbindung ist werkzeugseitig noch nicht so gut abgedeckt wie NVD; eigener Konnektor voraussichtlich nötig.
- **`sbom-cve-check`** ist neu in 6.0 (Bootlin) und in der Praxis noch jung. Fallback auf `cve-check` und Cross-Check gegen einen zweiten Scanner sind deshalb in 6.1 fest vorgesehen, siehe [Grype](./Grype.md).

## 15. Langer Horizont: 25 Jahre Wartung mit minimalem Impact (Automotive und Medical)

Die Abschnitte 1 bis 14 beschreiben ein Setup, das den CRA-Supportzeitraum von fünf Jahren trägt. Fahrzeuge und Medizingeräte laufen aber deutlich länger: Nutzfahrzeuge und Bahnfahrzeuge erreichen 20 bis 30 Jahre, bildgebende Systeme, Beatmungs- und Dialysegeräte 15 bis 25 Jahre. Für diesen Horizont ist der Treiber nicht mehr der CRA, sondern die Sektorregulierung und der Liefervertrag. Der Zielkonflikt ist derselbe wie im Automotive-Erfahrungsbericht formuliert: Sicherheitswartung über mehr als zehn Jahre bei gleichzeitig **kleinen und begrenzten Softwareänderungen in der Wartungsphase** (siehe *Experiences with responsible usage of Open-Source Software*, VDA 2023, S. 5, sowie [OSS Qualification Talk](../compliance/OSS_Qualification_Talk.md)).

Die Einschränkung ist dabei schärfer, als der Wortlaut vermuten lässt: In beiden Domänen ist ein Upgrade auf neuere Komponenten oder eine neuere Yocto-Linie in der Wartungsphase meist überhaupt nicht verfügbar, und ein Hardwaretausch im Feld kommt nur bei teuren Geräten in kleinen Stückzahlen in Frage. Abschnitt 15.2 behandelt diese Randbedingung, weil sie die gesamte übrige Strategie bestimmt.

**Verhältnis zu den Abschnitten 1 bis 14.** Dieser Teil widerruft nichts aus Teil A: Entkopplung von Build und Scan, `CVE_STATUS` als führende Quelle, Registry, SSVC und Meldewege gelten unverändert und sind gerade das, was 25 Jahre überdauern muss. Er nimmt Teil A eine Annahme weg, nämlich die versorgte Basis, und leitet daraus drei Verschiebungen ab: Die Kadenz aus Abschnitt 10 gilt nur bis zum Ende der Basisversorgung und wird danach durch 15.10 fortgeschrieben, die Retention aus Abschnitt 8 wird nach 15.8 neu bemessen, und das typische Wartungsergebnis verschiebt sich von Patch zu begründeter Nichtbehebung mit kompensierender Maßnahme. Wo Teil A und Teil B unterschiedlich klingen, ist das die Ursache.

### 15.1 Warum 25 Jahre ein anderer Problemtyp sind

Kein Baustein der Kette hält 25 Jahre am Stück. Die Größenordnungen:

| Baustein                              | Realistische Supportdauer                                       | Rechnerisch nötige Wechsel in 25 Jahren |
| ------------------------------------- | --------------------------------------------------------------- | --------------------------- |
| Yocto LTS (`wrynose`)                 | 4 Jahre                                                         | 6 bis 7                     |
| Linux LTS (kernel.org)                | 2 bis 6 Jahre, seit der Ankündigung von 2023 tendenziell kürzer | 5 bis 10                    |
| Linux SLTS (CIP)                      | 10+ Jahre je Reihe, für 6.1 bis 2033 angekündigt                | 2 bis 3                     |
| Debian stable + LTS / ELTS            | 5 bzw. 10 Jahre                                                 | 3 bis 5                     |
| SoC-Longevity-Programm                | 10 bis 15 Jahre                                                 | 2                           |
| Signaturschlüssel und Vertrauensanker | 5 bis 15 Jahre                                                  | 2 bis 4                     |
| Build-Infrastruktur und CI-System     | 5 bis 8 Jahre                                                   | 3 bis 5                     |
| Zuständige Personen                   | selten über 10 Jahre                                            | mehrfach                    |

Diese Tabelle beschreibt allerdings nur die Upstream-Seite. Sie sagt, wann eine Basis nicht mehr versorgt wird, nicht, ob das Produkt ihr folgen kann. Genau in dieser Lücke liegt das eigentliche Problem, und sie ist der Gegenstand von Abschnitt 15.2.

Daraus folgt die zentrale Aussage: **Über 25 Jahre ist nicht die einzelne CVE das Kostentreiberrisiko, sondern die Frage, ob ein Basiswechsel überhaupt zur Verfügung steht, und was er kostet, wenn er es tut.** Der Aufwand skaliert näherungsweise mit „Anzahl requalifizierungsauslösender Änderungen × Kosten je Requalifizierung". Beide Faktoren werden in der Architektur- und Bauteilphase festgelegt, nicht in der Wartung.

### 15.2 Die harte Randbedingung: der Basiswechsel steht meist nicht zur Verfügung

Das naheliegende Gegenmittel gegen alternde Software ist das Upgrade: neuere Komponentenversionen, neuere Yocto-LTS-Linie, neuerer Kernel. In Automotive und Medical scheitert es in der Wartungsphase regelmäßig, und zwar aus drei voneinander unabhängigen Gründen. Jeder einzelne genügt, um das Upgrade auszuschließen.

**1. Zulassungs- und Homologationskosten.** Ein Wechsel der Yocto-Linie oder der Kernel-Reihe ist niemals eine reine Sicherheitsänderung. Er verändert Treiberversionen, Bibliotheks-ABIs, Scheduler- und Timing-Verhalten und damit potenziell jede validierte Eigenschaft des Systems. Die Freistellung aus Abschnitt 15.6, nach der ein reines Sicherheitsupdate keine erneute Genehmigungshandlung auslöst, greift bei einem Basiswechsel gerade nicht. Die Folge ist im Automotive-Fall eine Erweiterung der Typgenehmigung mit neuem RXSWIN und Nachweisen auf Fahrzeugebene, im Medical-Fall die Prüfung auf wesentliche Änderung, gegebenenfalls eine neue Einreichung, eine Aktualisierung der Risikoakte nach ISO 14971 und die Einbindung der Benannten Stelle. Der Aufwand liegt größenordnungsmäßig bei dem der ursprünglichen Integration zuzüglich der vollständigen Requalifizierung, mit Vorlaufzeiten von mehreren Quartalen. Ein solches Budget wird für eine funktionale Produktentscheidung freigegeben, praktisch nie für Sicherheitswartung allein.

**2. Hardwaregrenzen und Wirkung auf systemkritische Funktionen.** Neuere Kernel, Toolchains und Basisbibliotheken kosten Flash, RAM und Rechenzeit. Die Ursachen sind bekannt und addieren sich: wachsendes Kernel-Image und größere Initramfs, gestiegener Speicherbedarf von glibc, systemd und den Basisdiensten, sowie die seit 2018 hinzugekommenen Gegenmaßnahmen auf Mikroarchitekturebene und die Kernel-Härtung, die messbar Durchsatz und Latenz kosten. Auf einem SoC, der unter Stückkostendruck knapp dimensioniert wurde, führt das zu zwei harten Grenzen:

- **Zeitverhalten.** Wo eine systemkritische Funktion ein validiertes Zeitbudget hat, etwa eine Regelschleife, eine Reaktionszeit auf ein Watchdog- oder Sicherheitsereignis, eine Boot-bis-Betriebsbereitschaft-Zeit oder ein Erfassungstakt in der Bildgebung, kann ein Basiswechsel dieses Budget verletzen. Der Nachweis, dass er es nicht tut, ist selbst wieder eine vollständige Timing-Verifikation.
- **Speicher- und Partitionsgrenzen.** Flash-Layout und A/B-Slot-Größen werden zur Produktionseinführung festgelegt und sind im Feld nicht änderbar. Ein Image, das nicht mehr in den Slot passt, ist nicht ausrollbar, unabhängig davon, wie gut es getestet ist.

Das Upgrade scheitert hier also nicht am Aufwand, sondern daran, dass es physisch nicht passt oder eine zugesicherte Eigenschaft verletzt.

**3. Hardwaretausch ist nur in Ausnahmefällen wirtschaftlich.** Der Austausch von Rechnereinheiten im Feld kommt praktisch nur bei teuren Geräten in kleinen Stückzahlen in Frage, etwa bildgebenden Systemen, Bestrahlungsanlagen, Laboranalytik, Bahn- und Sonderfahrzeugen. Dort lässt sich ein Board-Tausch pro Gerät amortisieren und ist teilweise ohnehin als Modernisierungsgeschäft eingeplant. Bei Stückzahlen im fünf- oder sechsstelligen Bereich, also bei Personenkraftwagen und bei Medizingeräten der Volumenklassen, ist ein Hardwaretausch eine rückrufähnliche Kampagne, deren Kosten pro Gerät alles andere dominieren. Er findet für Sicherheitswartung nicht statt. Was stattdessen geschieht, ist ein Hardware-Revisionswechsel **nur in der laufenden Produktion**, mit der Folge einer geteilten Flotte: Zwei oder mehr Hardwarestände mit unterschiedlichen Softwarebasen sind gleichzeitig im Feld zu versorgen. Das vergrößert die Wartungsfläche, statt sie zu verkleinern.

**Konsequenz für die Strategie.** Der ursprünglich naheliegende Zweitakt aus Einfrieren und geplantem Generationswechsel bleibt das Wunschbild, ist aber für die Mehrzahl der Produkte nicht verfügbar. Realistisch ist:

- **Die Basis bleibt über die gesamte Produktlebensdauer eingefroren.** Das ist der Normalfall, nicht der Ausnahmefall, und die Wartungsstrategie ist dafür auszulegen.
- **Ein Generationswechsel ist nur dort einplanbar, wo er ohnehin fremdfinanziert ist:** bei einem funktionalen Major-Release, einem Modellwechsel mit Hardwarerevision oder einer geplanten Modernisierung im hochpreisigen Kleinserienfall. Er wird an diesen Anlass gehängt, nicht selbst begründet.
- **Die Wahl der Basis ist eine Einmalentscheidung mit 25 Jahren Bindung.** Sie fällt in der Bauteil- und BSP-Phase und ist danach faktisch irreversibel. Das verschiebt das gesamte Gewicht dieses Abschnitts nach vorn in die Entwicklung, siehe 15.5.
- **Hardware-Reserve ist eine Wartungsanforderung.** Flash-, RAM- und Rechenzeitreserve sowie Reserve im Zeitbudget sind explizit zu spezifizieren und gegen den Stückkostendruck zu verteidigen. Ohne dokumentierte Reserve ist auch ein Backport irgendwann nicht mehr ausrollbar, weil er das Image über die Slot-Grenze wachsen lässt.
- **Die Wartungsklippe verschwindet nicht, sie wird zum verwalteten Risiko.** Wenn ein Fix auf der eingefrorenen Basis nicht mehr rückportierbar ist und ein Upgrade ausscheidet, bleibt nur die kompensierende Maßnahme: Funktion abschalten, Schnittstelle sperren, das Gerät netzseitig isolieren oder segmentieren (siehe [VPN, IPsec und WireGuard](./VPN_WireGuard.md)), verbunden mit dokumentierter Risikoakzeptanz und Kundeninformation. Diese Fälle sind ab der Mitte des Lebenszyklus der Regelfall und gehören von Anfang an in den Wartungsplan, nicht in eine Ausnahmebehandlung.

Der Nebeneffekt der eingefrorenen Basis ist der einzige positive: Solange eine Komponentenversion unverändert bleibt, behält jede einmal getroffene `CVE_STATUS`-Entscheidung ihre Gültigkeit. Der Triage-Korpus wächst monoton und wird nie entwertet. Ein Versionssprung invalidiert dagegen einen großen Teil davon. Einfrieren ist damit nicht nur die erzwungene, sondern auch die für die laufende Triage günstigere Betriebsart. Der Preis wird ausschließlich am Ende fällig, in Form der nicht mehr behebbaren Restmenge.

### 15.3 Hebel 1: Wartungsfläche verkleinern

Jedes Paket, das nicht im Image ist, verursacht 25 Jahre lang keine Triage. Das ist der einzige Hebel mit dauerhaft superlinearer Wirkung.

- **Image-Minimierung als Anforderung, nicht als Optimierung.** Zielgröße festlegen und als CI-Gate gegen `buildhistory` prüfen. Ein Paket, das nur wegen einer Standard-`IMAGE_FEATURES`-Zeile mitkommt, kostet über den Lebenszyklus mehr als seine Entfernung.
- **`PACKAGECONFIG`-Disziplin.** Nicht genutzte Funktionen abschalten statt mitbauen. Der Effekt wirkt doppelt: kleinere Angriffsfläche und über `SPDX_INCLUDE_PACKAGECONFIG` (Abschnitt 4.1) direkt belegbare `not-applicable-config`-Begründungen.
- **Kernel-Konfiguration hart schneiden.** Nicht benötigte Subsysteme und Treiber deaktivieren. Bei der Kernel-CVE-Flut (Abschnitt 6.3) entscheidet die `.config` darüber, ob eine Meldung überhaupt in die Restmenge gelangt.
- **Zwei-Geschwindigkeiten-Architektur.** Netzexponierte Komponenten mit hoher CVE-Rate (TLS-Bibliothek, WLAN-Supplicant, Bluetooth-Stack, Browser-Engine, VPN-Endpunkt) haben eine völlig andere Wartungsfrequenz als Init, Dateisystem und Basisbibliotheken. Sie gehören in eine getrennt aktualisierbare Einheit, sei es ein OCI-Container, eine eigene Partition oder ein abgesetztes Modul. Ein Update dieser Einheit darf die Qualifikation der Basisplattform nicht berühren. **Unter der Randbedingung aus 15.2 ist das der wichtigste Architekturentscheid überhaupt:** Wenn die Basis dauerhaft eingefroren ist, ist diese Einheit der einzige Teil des Systems, der sich über 25 Jahre noch bewegen lässt. Sie braucht deshalb eigene mitgelieferte Bibliotheken statt Bindung an die Basis-`libc`, einen eigenen Update-Kanal, eine eigene niedrigere Qualifikationsklasse und ein eigenes, ausreichend bemessenes Flash-Budget.
- **Netzwerkdienste entfernen, wo möglich.** Der `CVE_STATUS_NO_NETWORK`-Sammelfall aus Abschnitt 5.2 ist über 25 Jahre die wirksamste einzelne Begründung, aber nur belastbar, wenn die Architektur ihn tatsächlich hergibt.

### 15.4 Hebel 2: Delta zu Upstream gegen null führen

Wenn die Basis nach 15.2 eingefroren bleibt, ist die Rückportierbarkeit von Fixes die einzige verbleibende Wartungsfähigkeit. Sie hängt unmittelbar davon ab, wie weit der eigene Stand vom Upstream-Stand abweicht: Ein Upstream-Fix lässt sich auf einen nahezu unveränderten Baum meist mechanisch anwenden, auf einen stark divergierenden Vendor-Fork oft gar nicht. **Das Upstream-Delta bestimmt damit direkt, wie viele Jahre Sicherheitswartung überhaupt technisch möglich sind.** Kommt es doch zu einem Generationswechsel, wird zusätzlich jeder Downstream-Patch erneut bezahlt.

- **Mainlining des BSP** ist eine Wartungsinvestition, keine Wohltat an die Gemeinschaft. Ein Device Tree und ein Treiber im Mainline-Kernel werden von Dritten mitgepflegt und mitgetestet; ein Vendor-Fork nicht.
- **Vendor-Kernel-Forks vermeiden.** Ein SoC-Vendor-Kernel, der auf einer nicht mainline-nahen Basis liegt, ist der teuerste Einzelposten über 25 Jahre und blockiert zusätzlich jede SLTS-Option aus Abschnitt 15.5. Da die Basiswahl nach 15.2 nicht revidierbar ist, entscheidet dieser Punkt allein über die Versorgbarkeit des Produkts in den Jahren 10 bis 25.
- **Patch-Bestand messen.** Anzahl und Zeilenumfang der Patches in `SRC_URI` je Rezept als Kennzahl im Reporting (Abschnitt 9.1) führen. Ein wachsender Patch-Bestand ist der Frühindikator dafür, dass die Rückportierbarkeit erodiert und die Wartungsklippe näher rückt.
- **Upstream-First auch für Fixes.** Ein selbst entwickelter Sicherheitsfix, der nicht upstream landet, ist dauerhaft eigener Wartungsbestand. `backported-patch` ist der richtige `CVE_STATUS`, aber der teure.
- **Änderungsumfang je Backport begrenzen.** Ein Backport, der Verhalten oder Zeitverhalten ändert, verliert die Freistellung aus 15.6 und wird selbst zum Zulassungsvorgang. Minimaler Patch statt Rückportierung ganzer Upstream-Serien, auch wenn das mehr Analyseaufwand bedeutet.

### 15.5 Hebel 3: Basiswahl als Einmalentscheidung

Nach 15.2 ist die Basiswahl in der Regel nicht wiederholbar. Sie muss deshalb beim Produktstart so getroffen werden, dass sie die gesamte Lebensdauer trägt, und nicht so, dass sie den nächsten Wechsel vorbereitet. Für den 25-Jahre-Horizont reicht die reine kernel.org-LTS-Linie dafür nicht. Die realistischen Optionen, in der Regel kombiniert:

| Option                                                                             | Deckung                      | Einordnung                                                                                                                                                                                                   |
| ---------------------------------------------------------------------------------- | ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **CIP SLTS** (Civil Infrastructure Platform)                                       | 10+ Jahre je Kernel-Reihe    | Für Industrie, Bahn und Energie entstanden, genau auf diesen Horizont ausgelegt. Yocto-seitig über `meta-cip` bzw. Debian-basiert über `isar-cip-core`. Die naheliegende Basis, wenn 25 Jahre gefordert sind |
| **Debian ELTS** (Freexian)                                                         | 10 Jahre je Release          | Trägt die Userspace-Seite, wenn das Produkt nicht Yocto-nativ sein muss. Kombination mit CIP über ISAR ist etabliert. Die Frist läuft ab dem Debian-Release, nicht ab Serienstart, und danach fällt die Userspace-Wartung vollständig an das Produktteam zurück (16.7)                                                                                         |
| **Kommerzieller LTS-Vertrag** (Wind River, Siemens, Timesys, Canonical und andere) | vertraglich, 10 bis 15 Jahre | Kauft Backport-Kapazität ein. Prüfen, ob der Anbieter die eigene Konfiguration wirklich abdeckt, nicht nur seine Referenzdistribution                                                                        |
| **Eigene Backport-Mannschaft**                                                     | beliebig                     | Nur tragfähig, wenn die Wartungsfläche aus 15.3 klein genug ist. Werkzeugseitig unterstützt durch [Ericsson yocto-security-tools](./Yocto_Security_Tools.md)                                                 |
| **Reine kernel.org-LTS**                                                           | 2 bis 6 Jahre                | Erzwingt fünf bis zehn Kernel-Migrationen, die nach 15.2 gar nicht finanzierbar sind. Für 25 Jahre nicht geeignet                                                                                            |

Praktisch tragfähig ist ein gemischter Aufbau: SLTS- oder ELTS-Basis für Kernel und Basisbibliotheken, eingekaufte Backport-Kapazität mit vertraglichem Enddatum **jenseits** des Produktlebensendes, und eigene Backports nur für die wenigen produktspezifischen Komponenten. Entscheidend ist die zeitliche Rechnung beim Produktstart: Startet die Serienfertigung in Jahr 0 und läuft das letzte gefertigte Gerät 25 Jahre, muss die Versorgung bis Jahr 25 plus Produktionszeitraum reichen. Eine Basis, deren zugesagte Versorgung vorher endet, erzeugt eine Lücke, die später mangels Upgrade-Option nicht mehr geschlossen werden kann.

**Für das Referenz-Setup bedeutet das:**

- Die Auswahl der Basis wird als Anforderung mit Nachweis geführt, nicht als Vorliebe: zugesagtes Supportende schriftlich, vom Anbieter, gegen den geplanten Produktlebenszyklus geprüft.
- Die Configuration Template aus Abschnitt 3.1 wird zusätzlich für die jeweils nächste in Frage kommende Basis gepflegt und nightly gebaut, allerdings mit klar anderem Zweck als ursprünglich naheliegt: nicht als vorbereiteter Generationswechsel, sondern als **laufende Machbarkeitsmessung**. Der Nightly-Build gegen die neuere Linie beantwortet fortlaufend zwei Fragen, deren Antwort sich über die Jahre verschlechtert: Passt das Image noch in die Flash-Slots, und hält das Zeitverhalten die validierten Budgets ein? Bricht eine der beiden, ist der Generationswechsel endgültig ausgeschlossen und die Wartungsstrategie muss vollständig auf Backport und kompensierende Maßnahmen umstellen.
- Diese Messung gehört ins Reporting (Abschnitt 9.1) als zwei Kennzahlen: Abstand zur Slot-Grenze und Abstand zum Zeitbudget, jeweils für die aktuelle und die nächste Basis.

### 15.6 Hebel 4: Regulatorische Auslöser vermeiden

Der eigentliche „Impact" ist selten der Patch, sondern das, was er auslöst. Beide Domänen kennen eine Schwelle, unterhalb derer ein Update keine erneute Zulassungs- oder Genehmigungshandlung erfordert. Die Architektur ist so zu bauen, dass Sicherheitsupdates verlässlich unterhalb dieser Schwelle bleiben.

**Automotive:**

- **UN-R156 (SUMS)** verlangt ein dokumentiertes Update-Management-System und die Kennzeichnung genehmigungsrelevanter Softwarestände über **RXSWIN**. Ein Update, das keinen genehmigungsrelevanten Parameter verändert, führt nicht zur Erweiterung der Typgenehmigung. Daraus folgt die Entwurfsregel: genehmigungsrelevante Funktionen und Sicherheitswartung so trennen, dass ein Security-Release nie beides berührt.
- **UN-R155 (CSMS)** verlangt Überwachung über den gesamten Lebenszyklus, also genau den Monitor-Kreislauf aus Abschnitt 2. Der Nachweis ist Genehmigungsvoraussetzung, nicht optional (siehe [Maintenance](./Maintenance.md)).
- **ISO 26262-8** verlangt für jede Änderung eine Impact-Analyse. Deren Eingangsdatum ist der Paket- und Konfigurations-Diff, den `buildhistory` (Abschnitt 3.2) ohne Zusatzaufwand liefert. Wer den Diff automatisiert an die Anforderungsverfolgung koppelt, senkt die Kosten je Änderung dauerhaft.
- **ISO 24089** regelt die Update-Entwicklung selbst und ist der Ort, an dem die Trennung von Security- und Funktionsupdate prozessual verankert wird.

**Medical:**

- **IEC 62304** Kapitel 6 (Softwarewartungsprozess) verlangt Wartungsplan, Problem- und Änderungsanalyse sowie kontrollierte Umsetzung; Kapitel 5.3 regelt SOUP. Für Linux ist die Einstufung als SOUP der Normalfall, mit den Konsequenzen aus [OSS Qualification](../compliance/OSS_Qualification.md). Die dortige Kernaussage bleibt der wichtigste Einzelhebel: Architektur so schneiden, dass Linux nicht sicherheitsverantwortlich ist. Eine Komponente in Klasse A kostet über 25 Jahre einen Bruchteil derselben Komponente in Klasse C.
- **IEC 81001-5-1** beschreibt den Sicherheitslebenszyklus einschließlich Patch-Management und ist die Norm, gegen die die Wartungskadenz aus Abschnitt 10 argumentiert wird.
- **FDA §524B** verlangt einen Postmarket-Plan zur Überwachung und Behebung sowie die Fähigkeit, Updates sicher auszuliefern. Für die Frage, ob eine Änderung eine neue 510(k)-Einreichung auslöst, gilt die FDA-Leitlinie zu Softwareänderungen: Änderungen, die ausschließlich der Cybersicherheit dienen und Sicherheit oder Wirksamkeit sonst nicht berühren, führen in der Regel nicht zu einer neuen Einreichung. Genau diese Abgrenzung muss die Release-Struktur abbilden können.
- **MDR** und die Frage der wesentlichen Änderung folgen der MDCG-Leitlinienlage; für die Cybersicherheitsanforderungen selbst ist [MDCG 2019-16](https://health.ec.europa.eu/) einschlägig.

**Gemeinsame Entwurfsregel:** Eine getrennte Security-Release-Linie ist in Abschnitt 12 bereits als CRA-Anforderung geführt. Über 25 Jahre ist sie darüber hinaus das Instrument, das die Zulassungskosten begrenzt. Sie muss technisch erzwungen sein, etwa durch getrennte Rezept- und Release-Zweige und ein CI-Gate, das ein Security-Release mit funktionalen Änderungen ablehnt.

**Wo die Freistellung endet:** Sie trägt für eng begrenzte Backports auf einer unveränderten Basis. Sie trägt nicht für einen Wechsel der Kernel-Reihe, der Yocto-Linie, der Toolchain oder der `libc`, weil dabei Verhalten und Zeitverhalten des gesamten Systems neu nachzuweisen sind. Das ist die regulatorische Seite der Randbedingung aus 15.2 und der Grund, warum ein Basiswechsel praktisch nur an einem ohnehin stattfindenden funktionalen Release hängen kann. Diese Grenze ist mit Zulassungsstelle, Benannter Stelle beziehungsweise OEM **vor** dem Serienstart abzustimmen und schriftlich festzuhalten. Sie nachträglich zu klären, wenn der erste nicht rückportierbare Fix ansteht, ist der teuerste denkbare Zeitpunkt.

### 15.7 Hebel 5: Nachweisproduktion automatisieren

Über 25 Jahre ist die Beweisführung teurer als die Codeänderung. Was nicht automatisiert erzeugt wird, wird irgendwann nicht mehr erzeugt.

- **Regressionstestsuite als langlebiges Asset.** Sie muss das Build-System überleben, also außerhalb der Yocto-Metadaten versioniert und mit Anforderungsverfolgung verknüpft sein. Die Aktivitäten aus [OSS Qualification Talk](../compliance/OSS_Qualification_Talk.md) (Lizenzprüfung, Health Check, statische Analyse, OSS-Tests) sind dort bereits als „je Release" getaktet; für 25 Jahre gehört jeder dieser Läufe vollständig automatisiert und sein Ergebnis in die Registry.
- **Impact-Analyse aus dem Build ableiten.** `buildhistory`-Diff plus SPDX-Diff plus Kernel-`.config`-Diff ergeben zusammen die Änderungsliste, die die Impact-Analyse ohnehin braucht. Diese drei Diffs als Standardartefakt jedes Wartungsreleases erzeugen.
- **Testevidenz in die Registry.** Das Bündel aus Abschnitt 8 wird um Testberichte, Prüfstands-Konfiguration und Ergebnis-Hashes erweitert. Ein Auditnachweis, der nur im CI-System liegt, ist mit dem CI-System weg.
- **Testhardware ist selbst ein EOL-Risiko.** Prüfstände, HIL-Aufbauten und Referenzgeräte müssen für die gesamte Wartungsdauer beschaffbar oder eingelagert sein. Emulation (QEMU) trägt einen Teil der Regression, ersetzt aber keine hardwareabhängigen Nachweise.

### 15.8 Hebel 6: Infrastruktur und Kryptographie überleben lassen

- **Build-Umgebung konservieren.** Pro Release ein archiviertes, reproduzierbares Container-Image des Build-Hosts, zusammen mit dem `install-buildtools`-Tarball aus Abschnitt 3.1. Der Host-Toolstand ist sonst der stille Reproduzierbarkeitsbruch in Jahr 12.
- **Formatwahl auf Langlebigkeit prüfen.** Git, SPDX-3.0-JSON und CSAF-JSON sind lesbar, auch wenn das erzeugende Werkzeug verschwunden ist. Werkzeugeigene Datenbanken sind es nicht. Das gilt besonders für den Triage-Korpus: `CVE_STATUS` liegt in Git und ist damit langlebiger als jedes Ticketsystem.
- **Retention neu bemessen.** Abschnitt 8 nennt „Supportzeitraum plus Puffer". Bei 25 Jahren heißt das 30 Jahre Aufbewahrung für Registry, Source-Mirror und Testevidenz, mit einem geplanten Medien- und Formatmigrationszyklus. Ein Speicherort ohne Migrationsplan ist ein Datenverlust mit Verzögerung.
- **Schlüsselwechsel von Anfang an vorsehen.** Kein Signaturschlüssel und kein Vertrauensanker hält 25 Jahre. Der Update-Mechanismus muss den Wechsel des Signaturschlüssels und die Erneuerung des Vertrauensankers im Feld beherrschen, über einen Weg, der nicht selbst von dem zu erneuernden Anker abhängt. Dieselbe Anforderung gilt für Gerätezertifikate, siehe [VPN, IPsec und WireGuard](./VPN_WireGuard.md).
- **Post-Quantum-Übergang einplanen.** Ein Gerät, das 2026 ausgeliefert wird und bis 2051 läuft, wird seine Signaturverfahren wechseln müssen. Für Firmware- und Update-Signaturen sind die zustandsbehafteten Hash-basierten Verfahren nach NIST SP 800-208 (LMS, XMSS) heute schon zugelassen und der pragmatische Weg; ML-DSA (FIPS 204) und SLH-DSA (FIPS 205) sind die allgemeinen Nachfolger. Entscheidend ist nicht die Verfahrenswahl heute, sondern dass der Bootloader Krypto-Agilität und einen Verfahrenswechsel im Feld überhaupt zulässt. Ein fest verdrahteter RSA-Verifizierer im ROM-Bootloader ist an dieser Stelle nicht korrigierbar.
- **Zeitquelle.** Zertifikats- und Signaturprüfungen brauchen eine plausible Uhr. Über 25 Jahre sind Pufferbatterie und Rollover-Verhalten der RTC selbst ein Wartungsthema.

### 15.9 Hebel 7: Beschaffung, Vertrag und Organisation

- **Halbleiter-Longevity gegen Produktlebensdauer prüfen.** Longevity-Programme laufen typisch 10 bis 15 Jahre und decken 25 Jahre nicht ab. Der Revisionswechsel betrifft nach 15.2 aber nur die laufende Produktion, nicht den Feldbestand. Zu planen ist deshalb nicht ein Hardwaretausch, sondern der **Parallelbetrieb mehrerer Hardware- und Softwarestände** über den Rest des Lebenszyklus. Jeder zusätzliche Stand vervielfacht Triage, Testumfang und Registry-Pflege; die Zahl der gleichzeitig versorgten Baselines gehört deshalb begrenzt und ins Reporting.
- **Reserve als Bauteilanforderung.** Flash-, RAM- und CPU-Reserve sowie Reserve im Zeitbudget sind vor der Bauteilauswahl zu quantifizieren und als Anforderung zu führen, mit einer benannten Verantwortung für ihre Verteidigung gegen Stückkostenoptimierung. Nach 15.2 ist das die einzige Möglichkeit, die Ausrollbarkeit späterer Backports überhaupt zu erhalten; nachrüsten lässt sie sich nicht.
- **Hardwaretausch nur dort einplanen, wo er trägt.** Bei hochpreisigen Kleinserien ist ein Board- oder Rechnerwechsel im Feld ein reguläres, teils eingeplantes Modernisierungsgeschäft und eröffnet den Generationswechsel. Bei Volumenprodukten ist er es nicht. Diese Unterscheidung gehört in die Wartungsstrategie geschrieben, weil sie darüber entscheidet, ob die Jahre 15 bis 25 durch Upgrades oder ausschließlich durch kompensierende Maßnahmen abgedeckt werden.
- **Vertragliche Absicherung statt Hoffnung.** SBOM-Lieferpflicht, Update-Zusage über die Produktlebensdauer mit benanntem Enddatum, Quellcode-Hinterlegung für das BSP und ein benannter Sicherheitskontakt gehören in den Liefervertrag. Fehlt das, ist es ein Beschaffungsproblem und in der Wartung nicht mehr reparierbar (Abschnitt 4.4). Da die Basis nicht wechselbar ist, ist der Lieferant für die gesamte Laufzeit gesetzt; die Lieferantenbewertung muss diesem Umstand entsprechen.
- **Sunset-Plan.** Das Ende der Versorgung ist zu planen und zu kommunizieren, nicht eintreten zu lassen. Sowohl CRA als auch die FDA-Postmarket-Lage erwarten eine dokumentierte Aussage darüber, wie lange versorgt wird und was danach gilt.
- **Personelle Kontinuität.** 25 Jahre übersteigen jede Betriebszugehörigkeit. Der begründete `CVE_STATUS`-Korpus ist das institutionelle Gedächtnis des Produkts; die in Abschnitt 5.2 festgelegte Konvention aus Reason, Sachbegründung, Datum und Ticket ist deshalb keine Formalie, sondern die Übergabefähigkeit selbst.

### 15.10 Kadenzmodell über den Lebenszyklus

| Phase                | Zeitraum                                                               | Regime                                                                                                                                                                                                                                                         |
| -------------------- | ---------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Entwicklung          | Jahr -3 bis 0                                                          | Bauteil- und BSP-Auswahl unter Longevity-Gesichtspunkten, Hardware-Reserve spezifizieren, Wartungsfläche festlegen, Zwei-Geschwindigkeiten-Architektur, Schlüssel- und Update-Konzept mit Wechselfähigkeit, Freistellungsgrenze mit Zulassungsstelle abstimmen |
| Aktive Pflege        | Jahr 0 bis 5                                                           | Kadenz nach Abschnitt 10 unverändert, LTS-Stable-Updates der gewählten Reihe monatlich, Quartals-Wartungsrelease                                                                                                                                               |
| Stabilisierte Pflege | Jahr 5 bis 12                                                          | Basis eingefroren, ausschließlich Rückportierung, Wartungsrelease halbjährlich, Security-Release ad hoc. Nightly gegen die nächste Basis läuft als Machbarkeitsmessung (Slot-Grenze, Zeitbudget)                                                               |
| Verlängerte Pflege   | Jahr 12 bis 20                                                         | SLTS- oder Vertragsbasis trägt, eigener Backport-Anteil steigt, Triage-Restmenge sinkt durch stabilen `CVE_STATUS`-Korpus. Erste nicht rückportierbare Fälle: kompensierende Maßnahme statt Upgrade, mit dokumentierter Risikoakzeptanz                        |
| Auslauf              | Jahr 20 bis 25                                                         | Nur noch `Act`-Fälle nach SSVC, überwiegend über Abschaltung, Isolation und Segmentierung beantwortet. Sunset-Kommunikation, Nachweisbestand für die Aufbewahrungsfrist konsolidiert                                                                           |
| Durchgehend          | Jahr 0 bis 25                                                          | Täglicher `sbom-cve-check` gegen die Registry, jährliche Trockenübung des Meldewegs, halbjährliches EOL-Review, Pflege aller gleichzeitig im Feld stehenden Baselines                                                                                          |
| Nur falls verfügbar  | an ein funktionales Major-Release oder eine Hardwarerevision gekoppelt | Generationswechsel mit vollem Regressions- und Zulassungsumfang. Nicht eigenständig planbar, siehe 15.2                                                                                                                                                        |

Die tägliche Überwachung bleibt über den gesamten Zeitraum unverändert, weil sie nach Abschnitt 6.1 vom Build entkoppelt ist. Genau das ist der Grund, warum das Monitoring in Jahr 20 noch funktioniert, während der zugehörige Build-Container längst nur noch Archivmaterial ist. Ebenso verschiebt sich das Wartungsergebnis über die Phasen: In der ersten Hälfte des Lebenszyklus ist die Antwort auf eine Schwachstelle überwiegend ein Patch, in der zweiten Hälfte überwiegend eine begründete Nichtbehebung mit kompensierender Maßnahme. Das ist kein Prozessversagen, sondern die Folge der Randbedingung aus 15.2, und es muss gegenüber Kunden, Prüfern und Zulassungsstellen von Anfang an so vertreten werden.

### 15.11 Was das Setup dafür schon leistet und was fehlt

Bereits tragfähig für den langen Horizont:

- Entkopplung von Build und Scan (Abschnitt 2), damit ein Release aus Jahr 3 auch in Jahr 23 noch bewertbar ist.
- Registry als unveränderlicher, signierter Nachweisbestand (Abschnitt 8), unabhängig von BitBake.
- `CVE_STATUS` in Git als versionierter, reviewbarer und übergabefähiger Triage-Korpus (Abschnitt 5.2).
- Source-Mirror und `sources-fixed-revisions.json` als Reproduzierbarkeitsgrundlage (Abschnitte 3.1 und 3.3).

Was für 25 Jahre ergänzt werden muss:

- Zweite, dauerhaft gebaute Konfiguration gegen die nächste Basis, als laufende Machbarkeitsmessung von Slot-Grenze und Zeitbudget (15.5).
- Archivierter Build-Container plus Buildtools je Release.
- Testevidenz und Prüfstandskonfiguration als Teil des Registry-Bündels.
- Schlüsselwechsel- und Vertrauensanker-Erneuerung im Update-Mechanismus, einschließlich Post-Quantum-Pfad.
- Erhebung der Frühindikatoren für die Wartungsklippe im laufenden Betrieb. Definiert sind sie in 9.1; was fehlt, ist die automatische Ermittlung von Patch-Bestand, Slot-Abstand und Zeitbudget-Abstand je Build.
- Prozess für kompensierende Maßnahmen: definierter Weg von „Fix nicht rückportierbar" über technische Ersatzmaßnahme und dokumentierte Risikoakzeptanz bis zur Kundeninformation, mit `CVE_STATUS`-Abbildung (`upstream-wontfix` beziehungsweise `unpatched` mit Begründung) statt stiller Duldung.
- Medien- und Formatmigrationsplan für eine Aufbewahrung von 30 Jahren.

**Was das Setup nicht leisten kann:** Es hält den Nachweis- und Bewertungsapparat 25 Jahre lang funktionsfähig, aber es schafft keine Behebungsfähigkeit, die die Hardware nicht hergibt. Ob ein Fix am Ende ausrollbar ist, entscheidet die Dimensionierung des Geräts und die Wahl der Basis, beides Entscheidungen aus der Entwicklungsphase. Ein Wartungskonzept, das diese Grenze nicht offenlegt, verspricht mehr, als die Technik einlösen kann.

## 16. Debian als Alternative zu Yocto

Aus Abschnitt 15 folgt die Frage, ob Yocto für einen Horizont von 15 bis 25 Jahren überhaupt die richtige Basis ist. Die Yocto-LTS-Linie trägt vier Jahre, Debian stable plus LTS trägt fünf und mit ELTS zehn Jahre je Release, und die Sicherheitsarbeit wird dabei von der Distribution geleistet statt vom Produktteam.

**Das Ergebnis dieses Abschnitts vorweg**, weil die Einzelkriterien in unterschiedliche Richtungen zeigen und einzeln gelesen zu gegensätzlichen Schlüssen führen:

- **Für den CRA-Horizont von fünf Jahren** ist eine Debian-Basis die günstigere Wahl, sofern Ressourcenbudget und Hardware sie zulassen. Die Distribution leistet Triage und Backport, das Produktteam bewertet nur die Restmenge (16.3), und die SBOM-Datenqualität ist im Wesentlichen geschenkt (16.2).
- **Für 15 bis 25 Jahre** verlagert Debian den Aufwand, statt ihn zu beseitigen. Die Versorgung endet zehn Jahre nach dem Debian-Release, danach fällt dieselbe Arbeit an wie bei Yocto, zuzüglich eines fremden Patch-Deltas und eines Werkzeugwechsels mitten im Lebenszyklus (16.7).
- **Die technische Passung schlägt beides.** Ressourcenbudget, Custom-SoC und Compile-Zeit-Konfiguration entscheiden vor der Supportdauer, weil sie nach 15.2 gar nicht erst verhandelbar sind (16.4).

Die folgenden Unterabschnitte begründen das im Einzelnen. Der Vergleich lohnt unabhängig davon, wie die Entscheidung am Ende ausfällt, weil er offenlegt, welche Leistung man bei Yocto selbst erbringt. Die dritte Option, Buildroot, steht in Abschnitt 17; die zusammenfassende Gegenüberstellung aller drei Basen in 17.8.

### 16.1 Die drei Wege, Debian in ein Produkt zu bringen

| Weg                                        | Werkzeug                                                                                          | Charakter                                                                                                                                                       |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Installiertes Debian**                   | `debootstrap`, `mmdebstrap`, Installer                                                            | Veränderliches System mit `apt`, Updates aus dem Repository. Für Geräte mit reichlich Ressourcen und Betreiberzugriff, aber ohne definierten Auslieferungsstand. Für Produktgeräte nach 18.2 ausgeschlossen, weil der resultierende Zustand weder testbar noch nachweisbar ist |
| **Gebautes Image aus Debian-Binärpaketen** | **ISAR** (Siemens, BitBake-basiert), **ELBE** (Linutronix, XML-basiert), **debos** (YAML-Rezepte) | Reproduzierbares, unveränderliches Image mit definiertem Paketstand. Der für Embedded relevante Weg                                                             |
| **Debian-Derivat mit Langzeitpflege**      | **CIP Core** (`isar-cip-core`) mit SLTS-Kernel, kommerzielle ELTS-Verträge                        | Debian-Userspace plus auf 10+ Jahre ausgelegter Kernel. Die Kombination, die den Horizont aus 15.5 adressiert                                                   |

**ISAR** ist dabei der interessanteste Fall, weil es BitBake als Engine verwendet, aber Debian-Binärpakete als Inhalt. Vorhandenes Yocto-Wissen zu Layern, Rezepten und Konfiguration bleibt nutzbar, während der Compile-Aufwand entfällt. Eigene Pakete werden über `sbuild` gebaut und in ein lokales Repository eingespeist. Das ist auch der Weg, den CIP für seine Referenzimplementierung geht.

### 16.2 Vergleich

| Kriterium                  | Yocto / OpenEmbedded                                              | Debian-basiert (ISAR, ELBE, debos)                                                             |
| -------------------------- | ----------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| Inhalt                     | aus Quellen gebaut, alles selbst kompiliert                       | vorgebaute Binärpakete der Distribution                                                        |
| Build-Dauer                | Stunden bis Tage ohne sstate                                      | Minuten bis wenige Stunden                                                                     |
| Image-Größe                | frei skalierbar, unter 10 MB möglich                              | praktisch ab etwa 100 MB, Abhängigkeiten schwerer zu schneiden                                 |
| Compile-Zeit-Konfiguration | vollständig über `PACKAGECONFIG`, eigene Flags, eigenes Hardening | nur die Distributions-Defaults, außer man baut das Paket selbst neu                            |
| Custom-SoC und BSP         | Kerngeschäft, Vendor-Layer üblich                                 | eigenes Kernel- und Bootloader-Rezept nötig, Debian-Kernel passt selten                        |
| Architekturen              | breit, auch exotisch                                              | die Debian-Portliste, praktisch arm64, armhf, x86-64, riscv64                                  |
| Reproduzierbarkeit         | `OEEquivHash`, Hash-Equivalence-Server                            | Pinning gegen `snapshot.debian.org` plus Debians eigene Reproducible-Builds-Arbeit             |
| Quellcode-Herausgabe       | `archiver`-Klasse                                                 | `apt source` gegen den Snapshot, Debian liefert Quellpakete mit                                |
| SBOM                       | `create-spdx`, purl-Qualität ist Handarbeit (Abschnitt 4.3)       | `dpkg`-Datenbank im Image, purl `pkg:deb/debian/...` ist eindeutig und von Scannern verstanden |
| CVE-Datenlage              | keine Distro-Quelle, Triage vollständig selbst (Abschnitt 5)      | **Debian Security Tracker**: Bewertung je Paket, Suite und CVE, inklusive Backport-Stand       |
| Supportdauer               | 4 Jahre je LTS-Linie                                              | 5 Jahre stable plus LTS, 10 Jahre mit ELTS, danach Eigenwartung (16.7)                                 |
| Personalverfügbarkeit      | Spezialwissen BitBake                                             | verbreitetes Distributionswissen                                                               |
| Lizenz-Compliance          | über SPDX und `archiver`                                          | Debian-Copyright-Dateien sind maschinenlesbar und geprüft                                      |

### 16.3 Der entscheidende Unterschied: wer die Triage macht

Der gesamte Apparat aus den Abschnitten 5 bis 7 dieses Dokuments existiert, weil für ein Yocto-Image niemand außer dem Produktteam die Frage beantwortet, ob eine CVE die eingebaute Version tatsächlich betrifft. Die CVE-Berichte des Yocto-Projekts (6.2) helfen bei den Core-Layern, sind aber weder produktbezogen noch werkzeugseitig als Provider konsumierbar; deshalb müssen `CVE_STATUS`, VEX-Manifest und SSVC-Baum diese Lücke füllen.

Bei einer Debian-Basis leistet den größten Teil davon das Debian-Sicherheitsteam. Der Security Tracker sagt je Paket und je Suite, ob eine CVE offen, gefixt, nicht betroffen oder als „no-dsa" eingestuft ist, und er berücksichtigt Backports. Diese Bewertung ist werkzeugseitig konsumierbar: Der Debian-Provider ist unter anderem in [Grype](./Grype.md) enthalten. Praktisch bedeutet das eine erhebliche Reduktion der Restmenge, die überhaupt in die eigene Triage gelangt.

Der Preis dafür ist Kontrollverlust: Die Bewertung stammt aus einer fremden Quelle mit eigenen Prioritäten, die den konkreten Produktkontext nicht kennt. Ein „no-dsa" der Distribution ist keine produktbezogene Betroffenheitsaussage. VEX und die Konvention aus Abschnitt 5.2 bleiben deshalb nötig, ihre Menge sinkt aber deutlich. Der zweite Preis ist zeitlicher Art: Diese Leistung endet mit dem Supportzeitraum des Debian-Release, siehe 16.7.

### 16.4 Wo Debian nicht trägt

- **Enge Ressourcenbudgets.** Wo Flash und RAM knapp sind, gewinnt Yocto klar. Die Randbedingung aus 15.2 verschärft das: Ein Debian-Image, das die Flash-Slots schon zum Serienstart ausreizt, hat keine Reserve für 25 Jahre Sicherheitswartung.
- **Eigene Compile-Optionen.** Hardening-Flags, abgeschaltete Funktionen, minimierte Abhängigkeiten sind bei Binärpaketen nur durch Neubau erreichbar. Damit verliert man den Hauptvorteil und übernimmt zusätzlich Wartungsbestand.
- **Wartungsflächen-Argument aus 15.3.** Debian-Pakete ziehen Abhängigkeiten, die Yocto über `PACKAGECONFIG` nicht mitbauen würde. Jedes zusätzliche Paket ist über den Lebenszyklus Triage-Aufwand, auch wenn die Distribution ihn teilweise abnimmt.
- **Custom-Hardware.** Kernel, Bootloader und BSP bleiben in jedem Fall eigene Arbeit. Debian löst das Userspace-Problem, nicht das BSP-Problem.
- **Qualifikationsargumentation.** Wo nach [OSS Qualification](../compliance/OSS_Qualification.md) der vollständige Nachweis über Herkunft und Bauart jeder Komponente gefordert ist, ist ein selbst gebauter Stand leichter zu vertreten als ein zugekaufter Binärstand, auch wenn dessen Quellen offenliegen.

### 16.5 Entscheidungshilfe und Mischformen

Die Entscheidung hat zwei Achsen, die getrennt zu beantworten sind: die technische Passung (schließt aus) und der Horizont (verschiebt nur die Kosten). Die technische Achse wird zuerst geprüft.

- **Yocto**, wenn das Ressourcenbudget eng ist, ein Custom-SoC im Spiel ist, Compile-Zeit-Konfiguration gebraucht wird oder die Qualifikation vollständige Bauhoheit verlangt.
- **Debian mit ISAR oder ELBE**, wenn die Hardware mainline-nah und ausreichend dimensioniert ist, der Userspace groß ist und die Sicherheitsarbeit der Distribution genutzt werden soll. Für einen Horizont jenseits von zehn Jahren ist dabei der Übergang aus 16.7 einzuplanen.
- **CIP Core**, wenn beides zutrifft: Debian-Userspace mit ELTS und SLTS-Kernel ist die einzige Kombination, die für 25 Jahre eine zugesagte Versorgung beider Hälften vorweisen kann.
- **Buildroot** als dritte Option, wenn das Gerät klein und geschlossen ist und die Wartungsfläche eine Eigenwartung ab dem zweiten Jahr trägt (17.5). Die vollständige Gegenüberstellung steht in 17.8.
- **Mischform entlang der Zwei-Geschwindigkeiten-Architektur aus 15.3:** Yocto für die eingefrorene, ressourcenkritische Basisplattform, Debian-basierte Container für die netzexponierte, schnell zu aktualisierende Einheit. Damit trägt jede Seite dort, wo sie stark ist, und die Sicherheitsupdates mit der höchsten Frequenz laufen über den Pfad mit der besten Datenlage.

### 16.6 Was sich am Referenz-Setup ändert

| Abschnitt         | Bei Debian-Basis                                                                                                                                            |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 3.1 Pinning       | Statt Layer-SHAs wird gegen `snapshot.debian.org` mit festem Zeitstempel gepinnt; das Snapshot-Datum tritt an die Stelle von `sources-fixed-revisions.json` |
| 3.3 Source-Mirror | Eigener Debian-Mirror inklusive Quellpaketen, gleiche Begründung wie dort                                                                                   |
| 4 SBOM            | Aus der `dpkg`-Datenbank erzeugt, purl-Qualität ist im Wesentlichen gelöst; der Aufwand aus 4.3 entfällt weitgehend                                         |
| 5 VEX             | Bleibt nötig, aber mit kleinerer Menge, weil der Security Tracker vorfiltert                                                                                |
| 6 CVE-Erkennung   | [Grype](./Grype.md) oder ein vergleichbares Werkzeug mit Debian-Provider wird Primärwerkzeug statt Zweitscanner                                             |
| 8 Registry        | Unverändert, das Bündel enthält statt der Layer-Revisionen den Snapshot-Zeitstempel und die Paketliste                                                      |
| 9 bis 12          | Unverändert, die Nachweisführung ist basisunabhängig                                                                                                        |

Die Architekturprinzipien aus Abschnitt 2, insbesondere die Entkopplung von Build und Scan, gelten unverändert. Sie sind der Grund, warum ein Basiswechsel zwischen Yocto und Debian den Nachweisapparat nicht mit umstürzt.

### 16.7 Wartung nach zehn Jahren, ohne Distro-Upgrade

Die Randbedingung aus 15.2 gilt für eine Debian-Basis unverändert: Ein Wechsel von einem Debian-Release auf das nächste ist im Feld genauso ein Basiswechsel wie ein Wechsel der Yocto-LTS-Linie, mit denselben Zulassungs-, Speicher- und Zeitverhaltensfolgen. Damit endet die Versorgung durch die Distribution an einem festen Kalendertag, und zwar ohne Verhandlungsspielraum.

**Die Zeitrechnung beginnt beim Debian-Release, nicht beim Serienstart.** Das ist der am häufigsten unterschätzte Punkt: Debian veröffentlicht etwa alle zwei Jahre ein Stable-Release, und alle Supportfristen hängen an dessen Veröffentlichungsdatum.

| Phase                    | Ab Debian-Release | Träger                        | Umfang                                                                                                     |
| ------------------------ | ----------------- | ----------------------------- | ---------------------------------------------------------------------------------------------------------- |
| stable, Security-Team    | Jahr 0 bis 3      | Debian Security Team          | Vollständiges Archiv, alle Release-Architekturen, DSAs                                                     |
| oldstable, LTS           | Jahr 3 bis 5      | Debian LTS (Freexian-Team)    | Nahezu vollständig, einzelne Pakete abgekündigt, reduzierte Architekturliste                               |
| oldoldstable, ELTS       | Jahr 5 bis 10     | Freexian, kommerziell         | Nur abonnierte und priorisierte Pakete, weiter reduzierte Architekturliste, eigenes signiertes Repository |
| danach                   | ab Jahr 10        | niemand                       | Keine Backports, keine Bewertung, kein Repository-Zugang                                                   |

Wird die Basis erst zwei Jahre nach dem Debian-Release für ein Produkt eingefroren, was der Normalfall ist, weil Hardwarebringup und Qualifikation Zeit brauchen, bleiben ab Serienstart nur noch acht Jahre. Bei einem Produktlebenszyklus von 15 bis 25 Jahren ist die durch die Distribution gedeckte Strecke also die kürzere Hälfte, im ungünstigen Fall ein Drittel. Die Fünf-Jahres-Frist des CRA deckt eine Debian-Basis dagegen aus dem Stand, ohne dass ELTS überhaupt gebraucht wird.

**Was am ELTS-Ende tatsächlich wegfällt.** Nicht nur die Patches:

- **Backports.** Niemand portiert Fixes mehr auf die eingefrorenen Paketversionen. Ab hier ist jeder Fix Eigenleistung oder er unterbleibt.
- **Die Bewertung im Security Tracker.** Der Tracker bleibt online, aber die Suite wird nicht mehr gepflegt. Neue CVEs bekommen für diese Suite keinen Status mehr. Damit fällt genau die Leistung weg, die nach 16.3 der Hauptgrund für die Debian-Basis war.
- **Der Repository-Zugang.** Das ELTS-Archiv ist abonnementgebunden. Läuft der Vertrag aus, ist auch der Bezug der bereits erschienenen ELTS-Pakete nicht mehr gesichert. Wer nicht gespiegelt hat, verliert rückwirkend Material, das er zur Rekonstruktion eines ausgelieferten Stands braucht.
- **Bereits vorher: Vollständigkeit.** ELTS deckt nicht das gesamte Archiv und nicht alle Architekturen ab. Welche Pakete gepflegt werden, richtet sich nach der Abonnentenlage. Ein Paket, das nur im eigenen Produkt eine Rolle spielt, kann schon in Jahr 6 aus der Versorgung fallen, ohne dass sich am Vertrag etwas ändert. Die Abdeckungsliste ist deshalb jährlich gegen die eigene Paketliste zu prüfen, nicht erst am Ende.

**Der Bruch ist ein Fähigkeitsbruch, kein Datenbruch.** Bis Jahr 10 kauft das Produktteam zwei Dinge zugleich ein: die Betroffenheitsbewertung und den Fix. Beides muss ab Jahr 10 selbst erbracht werden, und zwar von einer Mannschaft, die genau darin zehn Jahre lang keine Übung hatte. Erschwerend kommt hinzu, dass der Ausgangsstand schlechter ist als bei einer Yocto-Basis: Ein Debian-Quellpaket trägt bereits eine eigene Patch-Serie unter `debian/patches`, also ein von Debian gepflegtes Delta zu Upstream. Nach dem ELTS-Ende erbt das Produktteam dieses Delta ohne das Team, das es gepflegt hat. Ein Upstream-Fix ist deshalb nicht auf den Upstream-Baum anzuwenden, sondern auf den Debian-Stand mit dessen Patch-Serie, und der ist inzwischen zehn Jahre alt. Das ist derselbe Mechanismus wie in 15.4, nur mit fremdem statt eigenem Delta.

**Was an die Stelle tritt: eine eigene Paketwartung.** Die Werkzeugkette ist vorhanden und Standard, sie muss nur betrieben werden.

| Schritt                | Werkzeug                                     | Anmerkung                                                                                                                                    |
| ---------------------- | -------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| Quellpaket beschaffen  | `apt source` gegen den eigenen Snapshot-Spiegel | Setzt voraus, dass Quellpakete mitgespiegelt wurden, siehe 16.6                                                                              |
| Fix einpflegen         | `quilt` in `debian/patches`, `dch --local`   | Minimaler Patch, kein Versionssprung, gleiche Begründung wie in 15.4                                                                          |
| Bauen                  | `sbuild` im archivierten Build-Chroot        | Der Chroot ist Teil des Release-Bündels, nicht neu erzeugbar, weil die Ursprungssuite nicht mehr online ist                                   |
| Verteilen              | `reprepro` oder `aptly`, eigener Signaturschlüssel | Bei ISAR und ELBE ist das ein Build-Zeit-Repository, kein Gerätezugang. Der Schlüssel unterliegt der Wechselfähigkeit aus 15.8              |
| Versionieren           | lokales Suffix, etwa `1.1.1n-0+deb11u5+prod1` | Muss oberhalb der letzten Distro-Version und unterhalb einer möglichen späteren liegen, sonst kippt ein Upgrade den Fix zurück               |

Der konkrete Aufbau dieser Kette, einschließlich Archiv, Build-Umgebung und CI, steht in 16.8.

Das entspricht funktional dem `CVE_STATUS`-Wert `backported-patch` aus Abschnitt 5.2. Der Triage-Korpus wird damit basisunabhängig geführt: Er verweist auf Paketname, Distro-Version und lokale Revision, nicht auf ein Yocto-Rezept.

**Bewertungslage nach dem Tracker-Ende.** Der Scanner-Aufbau aus 16.6 verliert an dieser Stelle seine Grundlage und muss umgestellt werden:

- Der Debian-Provider in [Grype](./Grype.md) liefert für eine EOL-Suite keine „fixed in"-Angaben mehr. Das Ergebnis kippt nicht auf „nichts gefunden", sondern auf „alles offen", weil jede CVE ohne Fix-Version als zutreffend gilt. Die Restmenge springt in dem Moment, in dem die Suite ausläuft, sprunghaft nach oben, ohne dass sich am Produkt etwas geändert hat.
- Die Bewertung wechselt damit auf denselben Modus wie bei Yocto: NVD, CVE-Liste und Upstream-Advisory je Paket, Versionsvergleich selbst gemacht, Ergebnis in VEX. Der Apparat aus den Abschnitten 5 bis 7 wird also nicht ersetzt, sondern nur zehn Jahre lang wenig benutzt. Er muss in dieser Zeit betriebsbereit gehalten werden.
- **purl-Falle bei Eigenbauten.** Ein selbst gebautes Paket, das im SBOM weiterhin als `pkg:deb/debian/openssl@1.1.1n-0+deb11u5` erscheint, wird vom Scanner als der unpatchte Distro-Stand bewertet. Der Vorteil der eindeutigen Debian-purls aus 16.2 kehrt sich hier um. Eigenbauten brauchen deshalb entweder eine eigene Distro-Kennung im purl oder einen VEX-Eintrag, der den lokalen Fix ausweist. Diese Entscheidung ist vor dem ersten Eigenbau zu treffen, weil sie die Registry-Historie betrifft.

**Fremdversorgung als Alternative zur Eigenleistung.** Die Frage ab Jahr 10 lautet nicht „selbst oder Distribution", sondern „selbst oder ein anderer Vertrag":

| Option                                        | Deckung                                     | Einordnung                                                                                                                                                                                    |
| --------------------------------------------- | ------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **CIP SLTS-Kernel plus CIP Core**             | Kernel 10+ Jahre, Paketmenge begrenzt       | Löst die Kernel-Hälfte über den ELTS-Zeitraum hinaus, aber CIP pflegt nur eine definierte Kernpaketmenge, nicht das Debian-Archiv. Der Userspace-Rest bleibt offen                            |
| **Kommerzieller Vertrag über ELTS hinaus**    | vertraglich                                 | Vor der Basiswahl klären, nicht in Jahr 9. Ein Anbieter, der eine Verlängerung anbietet, tut das für seine Paketliste, nicht für die eigene                                                    |
| **Ubuntu Pro als Alternativbasis**            | 10 bis 12 Jahre je LTS                      | Anderer Anbieter, gleiche Struktur des Problems. Verschiebt den Kalendertag, beseitigt ihn nicht                                                                                              |
| **Eigene Paketwartung**                       | beliebig                                    | Nur tragfähig, wenn die installierte Paketmenge klein ist. Das macht die Image-Minimierung aus 15.3 auch für eine Debian-Basis zur Wartungsanforderung, obwohl der Hauptgrund dafür wegfällt |
| **Kompensierende Maßnahmen**                  | unbegrenzt                                  | Abschalten, Sperren, Segmentieren nach 15.2, mit dokumentierter Risikoakzeptanz. In der Auslaufphase der Regelfall, nicht die Ausnahme                                                        |

**Die Kalender laufen nicht synchron.** Ein Aufbau aus Debian-Userspace und CIP-SLTS-Kernel hat zwei unabhängige Enddaten: das ELTS-Ende des Debian-Release und das SLTS-Ende der Kernel-Reihe. Beide sind bei der Basiswahl gegen den geplanten Produktlebenszyklus zu prüfen, jeweils einzeln. Ein Aufbau, dessen Kernel bis Jahr 14 und dessen Userspace bis Jahr 10 versorgt ist, hat sein Wartungsende in Jahr 10.

**Übergang planen, statt ihn zu erleben.** Der Umstieg auf Eigenwartung ist ein Projekt mit Vorlauf, kein Ereignis. Ab etwa zwei Jahren vor dem ELTS-Ende:

- Vollständigen Spiegel ziehen: Binär- und Quellpakete des eingefrorenen Stands, alle bezogenen ELTS-Pakete, `Release`- und `Packages`-Dateien mit Signaturen, sowie das Build-Chroot als Container-Image. Nach dem Vertragsende ist nichts davon nachträglich beschaffbar.
- Einen echten Backport als Trockenübung durchführen und die dabei entstehende Kette in die CI aufnehmen (16.8). Ein Verfahren, das erst unter Zeitdruck bei einer `Act`-CVE das erste Mal läuft, funktioniert nicht.
- Die installierte Paketliste einfrieren und gegen die ELTS-Abdeckungsliste stellen. Pakete ohne Abdeckung sind bereits jetzt Eigenleistung und gehören vorgezogen behandelt.
- Die Kennzahl „Anzahl selbst gewarteter Pakete" ins Reporting nach 9.1 aufnehmen, analog zum Patch-Bestand je Rezept aus 15.4. Sie ist der Frühindikator dafür, wie teuer die Zeit nach Jahr 10 wird.
- Die Umstellung der Scanner-Konfiguration und der SBOM-purls vorbereiten und einmal gegen einen Testbestand durchspielen.

**Konsequenz für die Basiswahl.** Der Vorteil aus 16.3 ist zeitlich begrenzt und endet abrupt. Für einen Horizont bis fünf Jahre, also den CRA-Fall, ist er ungeschmälert und Debian die günstigere Basis. Für 15 bis 25 Jahre gilt: Debian verlagert den Aufwand, es beseitigt ihn nicht. Zehn Jahre sind billig, die verbleibenden 5 bis 15 Jahre sind teurer als bei Yocto, weil zusätzlich zur ohnehin fälligen Eigenwartung ein fremdes Patch-Delta und ein Werkzeugwechsel mitten im Lebenszyklus dazukommen. Yocto hat diesen Bruch nicht, dort ist Eigenwartung von Jahr 0 an der Betriebsmodus, und der `CVE_STATUS`-Korpus wächst über die gesamte Laufzeit ohne Regimewechsel. Wer Debian für den langen Horizont wählt, sollte das deshalb wegen ISAR, Personalverfügbarkeit oder Userspace-Umfang tun, nicht wegen der Supportdauer, und den Übergang in Jahr 10 von Anfang an im Wartungsplan und in der Kalkulation führen.

### 16.8 Eigene Paketwartung: konkreter Aufbau und CI-Kette

16.7 nennt die Schritte, dieser Abschnitt den Aufbau dahinter. Der wichtigste Punkt vorweg: **Das Setup entsteht bei der Basisfestlegung, nicht in Jahr 10.** Spiegel, Build-Chroots und Paket-Historie sind nachträglich nicht beschaffbar, und die Kette muss lange vor dem Stichtag mindestens einmal echt gelaufen sein.

**Was vor dem Stichtag stehen muss.**

| Baustein                       | Umsetzung                                                                                                                       | Was ohne ihn ausfällt                                                                                                       |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Archiv statt Spiegel           | `debmirror` oder `aptly mirror` gegen `snapshot.debian.org` mit festem Zeitstempel, zwingend mit Quellpaketen (`--source` bzw. `-with-sources`), dazu die bezogenen ELTS-Suiten | Ohne Quellpakete ist `apt source` in Jahr 10 wirkungslos und damit die gesamte Kette                                        |
| Keyrings und Signaturen        | `Release`/`InRelease` samt `debian-archive-keyring` und `freexian-archive-keyring` mitarchivieren                                | Das Archiv ist vorhanden, aber nicht mehr verifizierbar, und damit als Nachweis wertlos                                     |
| Neusignierung des Spiegels     | Spiegel mit dem eigenen Schlüssel neu signieren und als eigenes Repository führen                                                | `Valid-Until` in den `Release`-Dateien läuft ab, `apt` verweigert den Spiegel nach Monaten. `Acquire::Check-Valid-Until "false"` ist Notbehelf, nicht Lösung |
| `.buildinfo` der Distro-Pakete | mitspiegeln                                                                                                                     | Ein Distro-Build ist nicht mehr nachvollziehbar (`debrebuild`), der eigene Backport steht damit ohne Vergleichsstand da     |
| Build-Chroots                  | `mmdebstrap` gegen den Spiegel, Ergebnis als Tarball oder OCI-Image mit Prüfsumme im Release-Bündel nach Abschnitt 8            | Nach dem Suite-Ende nicht neu erzeugbar, weil der Bootstrap eine lebende Quelle braucht                                     |
| Git-Repository je Paket        | `gbp import-dsc` beim Einfrieren, Branches `upstream`, `debian/<suite>`, `prod/<suite>`, Tags je Distro-Version                  | Ohne mitgeführte Historie erbt das Produktteam in Jahr 10 einen Tarball ohne Vorgeschichte, siehe das Delta-Problem in 16.7 |
| Eigenes Repository             | `reprepro` oder `aptly`, eigener Signaturschlüssel, Keyring-Paket im Image                                                       | Der Auslieferungsweg fehlt, der Schlüsselwechsel nach 15.8 ist nicht vorbereitet                                            |
| Tracker-Historie               | Klon von `security-tracker` (`data/CVE/list`), mitlaufend bis zum Suite-Ende                                                     | Der Bewertungs-Ausgangsstand je Paket ist nicht mehr rekonstruierbar                                                        |

**Zuschnitt des Spiegels.** Ein vollständiges Debian-Release `main` mit zwei Architekturen und Quellpaketen liegt im TB-Bereich. Auf die eigene Paketliste beschnitten, über `debmirror --include` oder eine `aptly`-Filterregel, landet man typischerweise bei einigen zehn GB. Der Zuschnitt muss die Build-Abhängigkeiten transitiv einschließen, sonst ist genau das Paket nicht baubar, das gebraucht wird. Das ist der häufigste Fehler beim Anlegen des Archivs und fällt erst Jahre später auf.

**Zielarchitektur.** Zwei Wege, die beide getestet sein müssen, bevor sie gebraucht werden: Cross-Build über `sbuild --host=arm64`, der für die meisten Pakete schnell durchläuft, und nativer Build unter `qemu-user-static` mit `binfmt_misc` für die Pakete, deren Build oder Testsuite cross scheitert. Welche Pakete in welche Kategorie fallen, ist paketweise festzustellen und zu dokumentieren, nicht im Ereignisfall herauszufinden.

**Der Wartungsvorgang je CVE.**

```bash
gbp clone <intern>/openssl && git checkout prod/bullseye
quilt new CVE-2031-XXXX.patch
quilt add crypto/foo.c && <Fix anwenden> && quilt refresh
dch --local +prod "CVE-2031-XXXX: Backport von upstream <commit>"
sbuild --chroot-mode=unshare --host=arm64 -d bullseye ../*.dsc
dpkg --compare-versions <neu> gt <letzte-distro-version> && echo ok
```

- `quilt` statt direkter Quelländerung, weil ein `3.0 (quilt)`-Quellpaket den Fix sonst nicht als separierbares Delta führt. Der Patch muss einzeln vorzeigbar und einzeln zurücknehmbar bleiben.
- Patch-Header nach DEP-3 (`Origin`, `Bug`, `Applied-Upstream`). Das ist die Stelle, an der die Herkunft eines Fixes geprüft wird, und sie ersetzt bei einer Debian-Basis den Kommentarblock am `SRC_URI`-Patch.
- Versionsschema `1.1.1n-0+deb11u5+prod1` nach 16.7, geprüft mit `dpkg --compare-versions`, nicht angenommen.
- Gebaut wird im archivierten Chroot, nicht in einem frisch gebootstrappten.

**CI-Infrastruktur: die minimale Aufstellung.** Vier Bausteine genügen. Als Forge ist GitLab CE gesetzt, weil das Setup nach 4.1 ohnehin `gitlab-ci` als Werkzeug in der SPDX-Traceability führt; mit Forgejo Actions ist der Aufbau identisch bei anderer YAML-Syntax.

| Baustein          | Umsetzung                                              | Anmerkung                                                                            |
| ----------------- | ------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| Git-Forge mit CI  | GitLab CE self-hosted oder Forgejo                     | Ein Repository je selbst gewartetem Paket, plus eines für die Repository-Konfiguration |
| Ein Runner        | Docker- oder Podman-Executor auf einem x86-Host        | Baut beide Zielarchitekturen, cross oder unter qemu                                  |
| Ein Repo-Host     | Kleine VM mit `reprepro` und nginx                     | Trägt den Signaturschlüssel und den Archivspiegel                                    |
| Transportweg      | `dput` über SSH in ein Incoming-Verzeichnis            | Debian-Standardweg, keine zusätzliche Software nötig                                 |

**Die entscheidende Aufteilung: Der Signaturschlüssel liegt auf dem Repo-Host, nie im CI.** Der Job baut und lädt hoch, signiert wird beim Einsortieren. Ein Archivschlüssel in CI-Variablen ist über einen Produktlebenszyklus nicht haltbar, weil ihn jeder Runner und jede Pipeline-Änderung exponiert. Praktisch führt das zu zwei Schlüsseln mit zwei Vertrauensstufen: ein Build-Schlüssel im CI, der zum Einreichen berechtigt, und der Produktschlüssel auf dem Repo-Host, der zum Veröffentlichen berechtigt. Kompromittierung des ersten erlaubt keinen Zugriff auf Geräte im Feld.

**Repo-Host.** `reprepro` mit Incoming-Verzeichnis, ausgelöst über eine systemd-Path-Unit auf `/srv/incoming`:

```
# conf/distributions
Codename: bullseye-prod
Architectures: amd64 arm64 source
Components: main
SignWith: <Key-ID des Produktschlüssels>

# conf/incoming
Name: incoming
IncomingDir: /srv/incoming
TempDir: /srv/tmp
Allow: bullseye-prod
```

```bash
reprepro -b /srv/repo processincoming incoming
```

`processincoming` prüft die Signatur der `.changes`-Datei vor dem Einsortieren. Der annehmende SSH-Nutzer wird über eine `command=`-Zeile in `authorized_keys` auf das Incoming-Verzeichnis beschränkt. `aptly` statt `reprepro` erst dann, wenn mehrere Versionen je Suite parallel vorgehalten oder Repository-Snapshots je Auslieferungsstand geführt werden sollen; für den reinen Wartungsbetrieb hat `reprepro` weniger bewegliche Teile.

**Runner.** `sbuild --chroot-mode=unshare` braucht weder Root noch einen `schroot`-Dienst, aber User-Namespaces im Container: bei Podman `--security-opt seccomp=unconfined`, bei Docker-Executor `privileged = true` in der Runner-Konfiguration. Das ist der Punkt, an dem der Aufbau erfahrungsgemäß zuerst hängenbleibt. Das Chroot kommt als Artefakt vom Repo-Host, nicht aus einem Bootstrap im Job.

**Pipeline.** Vier Stufen je Paket-Repository:

```yaml
stages: [source, build, check, publish]

variables:
  SUITE: bullseye
  CHROOT_URL: https://repo.intern/chroots/${SUITE}-arm64.tar.zst

.setup: &setup
  image: repo.intern/ci/deb-builder:2031-01
  before_script:
    - curl -sSf "$CHROOT_URL" -o /var/lib/sbuild/chroot.tar.zst

source:
  <<: *setup
  stage: source
  script: [gbp buildpackage -S -us -uc]
  artifacts: { paths: ["../*.dsc", "../*.tar.*"] }

build:arm64:
  <<: *setup
  stage: build
  script: [sbuild --chroot-mode=unshare --host=arm64 -d $SUITE ../*.dsc]
  artifacts: { paths: ["*.deb", "*.buildinfo", "*.changes"] }

check:
  stage: check
  script:
    - lintian --fail-on error,warning *.changes
    - ./ci/check-version.sh
    - autopkgtest *.changes -- null || test $? -eq 8

publish:
  stage: publish
  rules: [{ if: '$CI_COMMIT_TAG =~ /^prod\// }]
  script:
    - debsign -k$BUILD_KEY_ID *.changes
    - dput prod-incoming *.changes
```

Vier Details entscheiden über den Nutzen dieser Pipeline:

- **Versions-Gate.** `check-version.sh` prüft mit `dpkg --compare-versions`, dass die neue Version oberhalb der letzten Distro-Version und unterhalb einer plausiblen künftigen liegt. Ohne dieses Gate kippt ein Upgrade den Fix zurück, und zwar unbemerkt, weil `apt` das für regulären Downgrade-Schutz hält.
- **Veröffentlichung nur auf Tag.** Ein Push auf einen Branch baut, veröffentlicht aber nicht. Damit ist die getrennte Security-Release-Linie aus 15.6 technisch erzwungen statt nur vereinbart.
- **`.buildinfo` als Artefakt, nicht als Nebenprodukt.** Es geht mit in das Bündel nach Abschnitt 8. Ohne `.buildinfo` ist ein Build in Jahr 12 nicht nachvollziehbar, auch wenn das Chroot noch existiert.
- **`autopkgtest` mitlaufen lassen, sobald das Paket Tests mitbringt.** Bei einem Backport in ein zehn Jahre altes Paket ist die vorhandene Testsuite das einzige verfügbare Regressionsnetz und kostet in der Pipeline fast nichts.

**Die CI ist selbst ein Wartungsobjekt.** Nach 15.1 hält ein CI-System 5 bis 8 Jahre, der Produkthorizont beträgt ein Vielfaches davon. Daraus folgt eine Bauregel, die den Aufbau von Anfang an prägen muss: **Die Bauvorschrift gehört in ein Shell-Skript im Repository, das die CI nur aufruft**, nicht in Pipeline-Logik der jeweiligen Plattform. Ein `./ci/build.sh arm64`, das auch auf einem Entwicklerrechner läuft, überlebt den Wechsel des CI-Systems; eine über hunderte Zeilen YAML verteilte Pipeline nicht. Ebenso wird das Builder-Image versioniert und archiviert (`deb-builder:2031-01`), nie als `latest` referenziert. Es enthält `sbuild`, `git-buildpackage`, `quilt`, `devscripts`, `lintian`, `dput-ng` und `qemu-user-static` und ist damit selbst ein Stück eingefrorener Build-Umgebung, das unter 15.8 fällt.

**Was unter ISAR bereits vorhanden ist.** ISAR baut eigene Pakete ohnehin mit `sbuild` und legt sie in ein lokal erzeugtes Repository (`isar-apt`) ab, das der Image-Build als apt-Quelle einbindet. Der Übergang in Jahr 10 ist dort kein Werkzeugwechsel, sondern eine Umkategorisierung: Ein Paket wandert von „wird aus dem Debian-Archiv bezogen" nach „hat ein Rezept im eigenen Layer, `SRC_URI` zeigt auf das archivierte Quellpaket". Das spricht dafür, schon vor dem Stichtag zwei oder drei unkritische Pakete auf diesen Weg zu ziehen, damit die Mechanik im Layer erprobt ist. `reprepro` wird dann für den Image-Build nicht gebraucht, sondern nur für Zwischenspeicher und Nachweisführung.

**Was nicht gebraucht wird.**

- **Open Build Service.** OBS kann alles Genannte plus abhängigkeitsgetriebene Rebuilds über eine Paketmenge hinweg. Bei zehn bis zwanzig selbst gewarteten Paketen übersteigt der Betriebsaufwand des Dienstes den Nutzen. Ab etwa hundert Paketen mit gegenseitigen Abhängigkeiten kehrt sich das um, dann ist OBS die richtige Antwort und nicht mehr eine Sammlung von `sbuild`-Jobs.
- **Jenkins oder ein zweites CI-System.** Bringt gegenüber der in die Forge integrierten CI nichts, was hier gebraucht wird, und erzeugt einen zusätzlichen Wartungshorizont.
- **Das Debian-Registry-Feature der Forge.** GitLab und Forgejo können Debian-Repositories hosten und sparen den Repo-Host. Für ein Build-Zeit-Repository vertretbar, für ein Repository, aus dem Geräte im Feld ziehen, nicht: Es bindet den Auslieferungsweg an ein System mit kürzerer Lebensdauer als das Produkt.

**Aufwandsverteilung.** Der Bauweg ist Handwerk und in wenigen Wochen aufgebaut. Teuer ist die Bewertungsseite, weil genau diese Leistung mit dem Tracker wegfällt. Die CVE-Last konzentriert sich dabei über die Jahre auf eine kleine Menge: Kernel, `openssl` oder `gnutls`, `glibc`, `systemd`, `curl`, `zlib`, `xz` und die im Image enthaltenen Netzdienste. Ein Image mit 200 Paketen erzeugt keine 200 Wartungsfälle. Die Kennzahl „Anzahl selbst gewarteter Pakete" aus 16.7 ist deshalb gewichtet zu führen: Die zehn Pakete mit der höchsten historischen CVE-Rate bestimmen die Kosten, nicht der Durchschnitt.

## 17. Buildroot als Alternative zu Yocto

Neben der Distributionsbasis aus Abschnitt 16 steht die dritte übliche Option: dasselbe Prinzip wie Yocto, alles aus Quellen gebaut, aber mit einem radikal einfacheren Werkzeug. Buildroot ist Kconfig plus GNU Make und erzeugt aus einer einzigen Konfigurationsdatei Toolchain, Bootloader, Kernel und Root-Dateisystem.

**Das Ergebnis dieses Abschnitts vorweg:**

- **Buildroot löst das Bauproblem, nicht das Wartungsproblem.** Es erzeugt kleinere Images mit erheblich weniger Werkzeugkomplexität, liefert aber weder eine Ablage für die Triage-Entscheidung noch eine Supportlinie, die den CRA-Horizont abdeckt.
- **Die LTS-Frist ist der harte Ausschlussgrund.** Eine Buildroot-LTS-Linie wird etwa ein Jahr gepflegt, gegenüber vier Jahren bei Yocto und fünf bis zehn bei Debian. Wer bei fünf Jahren Produktversorgung bleibt, betreibt ab Jahr zwei die Eigenwartung aus 15.5, also den Endzustand des langen Horizonts von Beginn an.
- **Für kleine, geschlossene Geräte mit schmalem Userspace bleibt es trotzdem die passende Wahl**, weil dort die Wartungsfläche aus 15.3 klein genug ist, dass die Eigenwartung tragbar wird, und weil Buildroots Modell diese Fläche ehrlicher sichtbar macht als jedes Layer-System.

Der Vergleich lohnt aus demselben Grund wie der mit Debian: Er legt offen, welche Leistung des Referenz-Setups vom Build-System kommt und welche vom eigenen Prozess.

### 17.1 Was Buildroot ist und was es nicht ist

Buildroot baut wie Yocto alles aus Quellen, verwendet dafür aber GNU Make als Haupt-Build-Werkzeug und Kconfig zur Konfiguration (*Mastering Embedded Linux Programming*, 3. Aufl., S. 165). Das Ergebnis ist ein Image, kein Paketsatz: Es gibt keine Binärpakete, keinen Paketfeed und im Regelfall keinen Paketmanager auf dem Ziel. Ein Auslieferungsstand ist genau eine `defconfig` plus die Buildroot-Revision plus gegebenenfalls ein `BR2_EXTERNAL`-Baum.

Daraus folgt der eigentliche Charakterunterschied. Yocto ist ein Distributionsbaukasten mit Metadatenmodell, Layern, Overrides, geteiltem Zustand und Paketebene. Buildroot ist ein Image-Generator, der bewusst auf all das verzichtet. Was in Yocto über Layer-Priorität, `bbappend` und Override-Syntax gelöst wird, hat in Buildroot kein Gegenstück: Es gibt `BR2_EXTERNAL` für eigene Pakete, `defconfig`-Dateien und `BR2_GLOBAL_PATCH_DIR` für Patches, aber keine Mechanik, mit der mehrere Varianten dieselbe Basis unterschiedlich überschreiben.

Für die Wartungsfrage relevant ist der Releasezyklus: vier Releases pro Jahr, wovon das Februar-Release als LTS geführt und rund ein Jahr gepflegt wird. Sicherheitskorrekturen erfolgen in Buildroot überwiegend als Versionssprung des betroffenen Pakets, nicht als minimaler Rückportierung, weil das Projekt keine eigenen Paketzweige pflegt.

### 17.2 Vergleich

| Kriterium                  | Yocto / OpenEmbedded                                               | Buildroot                                                                                                        |
| -------------------------- | ------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------- |
| Inhalt                     | aus Quellen gebaut                                                 | aus Quellen gebaut, gleiches Prinzip                                                                             |
| Konfigurationsmodell       | Layer, Rezepte, Klassen, Overrides                                 | eine `defconfig` in Kconfig, `BR2_EXTERNAL` für Eigenes                                                          |
| Einstiegshürde             | hoch, BitBake-Spezialwissen                                        | niedrig, Make und Kconfig sind bekannt                                                                           |
| Erstbau                    | Stunden bis Tage ohne sstate                                       | typisch unter einer Stunde bis wenige Stunden                                                                    |
| Inkrementeller Bau         | sstate plus Hash-Equivalence-Server, teamweit geteilt              | `BR2_PER_PACKAGE_DIRECTORIES` je Arbeitsplatz, kein geteilter Cache; Konfigurationsänderungen erzwingen oft Neubau |
| Image-Größe                | frei skalierbar, unter 10 MB möglich                               | ebenso, das Minimum wird ohne Zusatzaufwand erreicht                                                              |
| Varianten aus einer Basis  | Kerngeschäft über Layer und `MACHINE`/`DISTRO`                     | eine `defconfig` je Variante, Wiederverwendung nur über Fragmente und Konvention                                 |
| Paketebene im Ziel         | optional rpm, ipk oder deb, Feed möglich                           | keine, das Image ist die kleinste auslieferbare Einheit                                                          |
| Vendor-BSP                 | De-facto-Standard, Layer der SoC-Hersteller                        | Community-`defconfigs`, Herstellerunterstützung deutlich seltener                                                |
| Reproduzierbarkeit         | `OEEquivHash`, Hash-Equivalence-Server                             | `BR2_REPRODUCIBLE` plus Hashdateien je Paket, Nachweis über Image-Vergleich                                       |
| Quellcode-Herausgabe       | `archiver`-Klasse                                                  | `make legal-info` sammelt Quellen und Lizenztexte mit                                                            |
| SBOM                       | `create-spdx`, SPDX 3.0 nativ                                      | kein nativer SPDX- oder CycloneDX-Export; Datenbasis aus `make show-info` (JSON) und `make legal-info`           |
| Komponentenkennung         | purl, Qualität ist Handarbeit (4.3)                                | CPE-IDs je Paket gepflegt, purl fehlt weitgehend                                                                  |
| CVE-Erkennung im Build     | `cve-check`                                                        | `make pkg-stats` mit CPE-Abgleich gegen NVD, zusätzlich Upstream-Versionsstand                                    |
| Ablage der Bewertung       | `CVE_STATUS` im Rezept, versioniert mit dem Stand                  | `<PKG>_IGNORE_CVES` in der Upstream-`.mk`, nicht produktbezogen (17.3)                                            |
| VEX                        | `vex`-Klasse, SPDX-integriert                                      | kein Gegenstück, extern zu führen                                                                                 |
| Supportdauer               | 4 Jahre je LTS-Linie                                               | rund 1 Jahr je LTS-Linie, danach Eigenwartung                                                                    |
| Sicherheitskorrektur       | Rückportierung im Rezept üblich                                    | überwiegend Versionssprung des Pakets                                                                             |

### 17.3 Der entscheidende Unterschied: es gibt keinen Ort für die Bewertung

Bei Debian war die Leitfrage, wer die Triage macht (16.3). Bei Buildroot ist die Leitfrage, **wo die eigene Triage-Entscheidung liegt**, und die Antwort lautet: nirgends im Build-System.

Leitsatz 3 verlangt, dass die begründete Bewertung einmal getroffen, versioniert abgelegt und wiederverwendet wird, und Abschnitt 5.2 macht `CVE_STATUS` im Rezept zur führenden Quelle. Der Wert dieser Konstruktion liegt nicht im Datenformat, sondern in der Kopplung: Die Bewertung steht neben der Version, die sie bewertet, wandert mit ihr durch Git und wird beim Versionssprung zwangsläufig mit angefasst.

Buildroot kennt zwar `<PKG>_IGNORE_CVES`, aber diese Liste gehört dem Upstream-Paket, nicht dem Produkt. Sie sagt „das Buildroot-Projekt hält diese CVE für die enthaltene Version für unzutreffend", nicht „dieses Produkt ist nicht betroffen, weil die Funktion nicht erreichbar ist". Eine produktbezogene Bewertung dort einzutragen bedeutet, den Upstream-Baum zu forken und dieses Delta über den Lebenszyklus zu tragen, was 15.4 gerade vermeiden will.

Der gangbare Weg ist deshalb, den Bewertungsbestand vollständig aus dem Build-System herauszunehmen: ein eigenes Git-Repository mit OpenVEX-Aussagen, geschlüsselt über Paketname und Version, das der SBOM-Erzeugung nachgelagert angewandt wird. Das funktioniert und ist mit den Werkzeugen aus Abschnitt 6.1 auch entkoppelt betreibbar. Was verloren geht, ist die Zwangskopplung: Nichts erzwingt, dass eine Bewertung noch zu der Version passt, die tatsächlich gebaut wurde. Dieser Abgleich wird zu einem eigenen CI-Schritt, der bei Yocto durch das Metadatenmodell entfällt.

Der zweite strukturelle Unterschied betrifft die Auslieferung und wirkt in die andere Richtung: Ohne Paketebene im Ziel gibt es nur das vollständige Image. Das schließt Teil-Updates aus, entspricht aber genau der Empfehlung aus 18.2, wo paketbasierte Updates für Produktgeräte ohnehin ausgeschlossen werden. Der Zustandsraum eines Buildroot-Geräts ist damit von vornherein eindeutig, und der Nachweis, welcher Stand auf welchem Gerät läuft, ist einfacher als bei jeder paketbasierten Basis.

### 17.4 Die Supportfrist ist die eigentliche Einschränkung

Mit rund einem Jahr Pflege je LTS-Linie ist Buildroot die kurzlebigste der drei Basen. Für ein Produkt mit fünf Jahren Versorgungspflicht bleiben zwei Wege, und beide sind teuer:

1. **Den Releases folgen.** Jährlicher Rebase auf die neue LTS-Linie. Das hält die Sicherheitsarbeit beim Projekt, erzeugt aber jedes Jahr einen großflächigen Versionssprung über alle Pakete gleichzeitig. Nach Leitsatz 1 ist das der ungünstigste Fall: Der Aufwand entsteht nicht durch CVEs, sondern durch die Änderungsmenge, die eine Requalifizierung auslöst. In regulierten Kontexten nach 15.6 ist ein jährlicher Vollrebase in der Regel nicht darstellbar.
2. **Einfrieren und selbst warten.** Buildroot-Revision festnageln und Sicherheitskorrekturen selbst einpflegen. Das ist genau das Regime aus 15.5, nur eben ab Jahr zwei statt ab Jahr zehn. Da Buildroot-Pakete dünn sind, im Wesentlichen Versionsnummer, Hashes, Konfiguration und Patchliste, ist der mechanische Aufwand je Paket gering; der Aufwand liegt vollständig in Recherche, Rückportierung und Test, also dort, wo bei Debian das Distributionsteam einspringt.

Die zweite Variante ist bei kleiner Wartungsfläche durchaus tragfähig und ist der Grund, warum Buildroot in Produkten mit wenigen hundert Paketen weiterhin sinnvoll ist. Sie ist es nicht mehr, sobald der Userspace wächst: Ohne Distributionsquelle wächst die Zahl der selbst zu bewertenden Pakete linear, ohne dass irgendjemand vorfiltert.

**Der Kernel bleibt davon unberührt.** Er wird in allen drei Modellen separat versorgt, und die Kadenzregel aus 6.3 sowie die SLTS-Option aus 15.5 gelten unverändert. Ein Buildroot-Setup mit CIP-SLTS-Kernel ist möglich und löst die Kernelhälfte des Problems; die Userspace-Hälfte bleibt Eigenwartung.

### 17.5 Wo Buildroot trägt

- **Schmaler, geschlossener Userspace.** Wenige hundert Pakete, keine Netzdienste außer den notwendigen, keine Laufzeitinstallation. Genau die Wartungsfläche, die 15.3 anstrebt.
- **Sehr enge Ressourcenbudgets.** Ein minimales Image ohne Zusatzarbeit ist Buildroots Ausgangszustand, während es bei Yocto Konfigurationsarbeit und bei Debian praktisch nicht erreichbar ist.
- **Genau eine Produktvariante.** Ohne Layer-Mechanik ist eine Basis mit vielen Varianten mühsam; eine Basis mit einer Variante ist einfacher als in Yocto.
- **Team ohne BitBake-Kompetenz.** Die Einstiegshürde ist der praktisch wirksamste Vorteil, gerade in kleinen Organisationen, wo die Personalfrage aus 15.9 nicht durch Spezialisierung lösbar ist.
- **Als zweites, schnelles Build.** Testfixtures, Prüfstandsimages und Werkzeugsysteme neben einem Yocto-Produktbuild, ohne dass sie an dessen Kadenz und Nachweispflichten hängen.

### 17.6 Wo Buildroot nicht trägt

- **Lange Horizonte nach Abschnitt 15.** Die Supportfrist erzwingt die Eigenwartung ab dem zweiten Jahr, und über 15 bis 25 Jahre summiert sich das auf ein Vielfaches dessen, was eine Yocto-LTS- oder ELTS-Basis erspart.
- **Produktfamilien.** Mehrere Geräte aus einer gemeinsamen Basis mit unterschiedlichem Funktionsumfang sind das Problem, für das Layer und Overrides erfunden wurden. `BR2_EXTERNAL` und Konfigurationsfragmente decken das nur teilweise ab.
- **Nachweisführung mit VEX als Regelfall.** Machbar, aber vollständig selbst zu bauen und ohne Kopplung an den gebauten Stand (17.3).
- **Herstellergestützte SoCs.** Wo der Vendor-BSP nur als Yocto-Layer existiert, ist die Portierung nach Buildroot eigene Arbeit und geht bei jedem BSP-Update erneut an.
- **Große Teams.** Ohne geteilten sstate-Cache und Hash-Equivalence-Server skaliert die Build-Infrastruktur schlechter, und die Reproduzierbarkeitsargumentation aus 3.2 muss anders geführt werden.
- **Container- oder Teil-Updates.** Die Zwei-Geschwindigkeiten-Architektur aus 15.3 lässt sich mit Buildroot als Basisplattform bauen, aber die schnelle Hälfte kommt dann von woanders.

### 17.7 Was sich am Referenz-Setup ändert

| Abschnitt                  | Bei Buildroot-Basis                                                                                                                                                              |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 3.1 Pinning                | Kein `bitbake-setup`-Gegenstück. Gepinnt wird über Buildroot-Git-Tag, `BR2_EXTERNAL`-Revision und die Paket-Hashdateien; das Manifest ist ein eigenes, kleines Artefakt          |
| 3.2 Reproduzierbarkeit     | `BR2_REPRODUCIBLE` und `SOURCE_DATE_EPOCH` statt `OEEquivHash`. Der Nachweis läuft über den Vergleich zweier Image-Hashes, nicht über eine Equivalence-Datenbank                 |
| 3.3 Source-Mirror          | `BR2_PRIMARY_SITE` mit `BR2_PRIMARY_SITE_ONLY`, befüllt über `make source`. Gleiche Begründung wie dort                                                                          |
| 4 SBOM                     | Erzeugt aus `make show-info` und `make legal-info`, konvertiert nach SPDX oder CycloneDX. Die Datenqualitätsarbeit aus 4.3 entfällt nicht, sie verlagert sich auf die Konvertierung |
| 5 VEX                      | Eigenes OpenVEX-Repository außerhalb des Build-Systems, plus CI-Prüfung auf Versionsübereinstimmung (17.3)                                                                        |
| 6 CVE-Erkennung            | `make pkg-stats` ist die Build-Zeit-Sicht. Für den entkoppelten Nightly-Scan nach Abschnitt 2 ist ein SBOM-Scanner zwingend, weil `pkg-stats` einen Buildroot-Baum voraussetzt    |
| 7 Triage                   | Unverändert im Verfahren, aber ohne Vorfilterung durch eine Distributionsquelle. Die Restmenge ist größer als bei Debian und vergleichbar mit Yocto                              |
| 8 Registry                 | Unverändert; das Bündel enthält `defconfig`, Buildroot-Revision, `BR2_EXTERNAL`-Revision und `show-info.json` statt der Layer-Revisionen                                          |
| 9 bis 12                   | Unverändert, die Nachweisführung ist basisunabhängig                                                                                                                             |
| 18 OTA                     | A/B-Vollimage ist der einzige sinnvolle Weg, was die Auswahl aus 18.2 vereinfacht                                                                                                |

### 17.8 Die drei Basen nebeneinander

| Frage                                        | Yocto                              | Buildroot                            | Debian-basiert (16)                  |
| -------------------------------------------- | ---------------------------------- | ------------------------------------ | ------------------------------------ |
| Kleinstmögliches Image                       | klein, mit Konfigurationsaufwand   | klein, ohne Zusatzaufwand            | ab etwa 100 MB                       |
| Compile-Zeit-Konfiguration und Hardening     | vollständig                        | vollständig                          | nur bei Eigenbau des Pakets          |
| Custom-SoC und Vendor-BSP                    | Standardweg                        | eigene Arbeit                        | eigene Arbeit                        |
| Produktvarianten aus einer Basis             | stark                              | schwach                              | mittel                               |
| Wer leistet die Triage                       | Produktteam                        | Produktteam                          | Distribution, Rest beim Produktteam  |
| Supportdauer der Basis                       | 4 Jahre                            | rund 1 Jahr                          | 5, mit ELTS 10 Jahre                 |
| SBOM-Datenqualität ab Werk                   | mittel, purl ist Handarbeit        | gering, Konvertierung nötig          | hoch, `pkg:deb` ist eindeutig        |
| VEX-Träger im Build vorhanden                | ja                                 | nein                                 | nein, aber kleinere Menge            |
| Einstiegshürde und Personalverfügbarkeit     | hoch                               | niedrig                              | niedrig                              |

**Entscheidungsregel.** Zuerst gilt die technische Achse aus 16.5, sie schließt aus. Danach entscheidet die Wartungsfläche:

- **Buildroot**, wenn das Gerät klein und geschlossen ist, es genau eine Variante gibt und die Paketmenge so klein bleibt, dass Eigenwartung ab Jahr zwei tragbar ist.
- **Yocto**, sobald Produktvarianten, Vendor-BSPs, eine längere Versorgungszusage oder ein Nachweisapparat mit VEX im Regelbetrieb dazukommen. Das ist der Normalfall für die in diesem Dokument betrachteten Produkte und der Grund, warum das Referenz-Setup darauf aufsetzt.
- **Debian-basiert**, wenn Ressourcen und Hardware es zulassen und die Triage-Leistung der Distribution der ausschlaggebende Vorteil ist (16.3).

Der Übergang Buildroot nach Yocto ist der teuerste der drei Wechsel, weil die Konfiguration nicht übertragbar ist: Eine `defconfig` hat kein Gegenstück in Layern und Rezepten, und der gesamte Bestand an eigenen Paketen ist neu zu schreiben. Der umgekehrte Weg ist ebenso wenig mechanisierbar. Diese Wahl ist damit noch stärker als die aus Abschnitt 16 eine Einmalentscheidung im Sinne von 15.5.

## 18. Over-the-Air-Updates und ihre Bedeutung für die Security Maintenance

### 18.1 Warum OTA die Voraussetzung und nicht die Ergänzung ist

Alles in den Abschnitten 1 bis 17 erzeugt Wissen: welche Komponenten enthalten sind, welche Schwachstellen relevant sind, welcher Fix nötig ist. Nichts davon verändert den Zustand eines Geräts im Feld. Diese Lücke schließt allein der Update-Weg. **Ohne belastbaren Auslieferungskanal ist Schwachstellenmanagement eine Dokumentationsübung**, und die Wartungskadenz aus Abschnitt 10 beschreibt dann nur, wie schnell ein Fix gebaut wird, nicht wie schnell er wirkt.

Regulatorisch ist der Kanal nicht optional:

- **CRA Anhang I Teil II** verlangt, Sicherheitsupdates unverzüglich, kostenlos und getrennt von Funktionsupdates zu verteilen. Ein Gerät ohne Update-Mechanismus kann diese Anforderung nicht erfüllen, unabhängig von der Qualität des Prozesses dahinter.
- **UN-R156** macht das Software-Update-Management-System zur Genehmigungsvoraussetzung, einschließlich der Nachweise über sichere Auslieferung und Zustandsbedingungen des Fahrzeugs.
- **FDA §524B** verlangt für Medizinprodukte ausdrücklich die Fähigkeit, Updates und Patches sicher auszuliefern, als Teil des Postmarket-Plans.

Praktisch heißt das: Die Update-Fähigkeit ist eine Anforderung aus der Wartung an die Architektur, und sie fällt in derselben frühen Phase wie die Entscheidungen aus 15.2. Der Abschnitt steht am Ende, weil er auf den Teilen A bis C aufsetzt, nicht weil er nachgeordnet wäre; in der Entwurfsreihenfolge gehört er neben die Bauteilauswahl, und im Nachweismapping (Abschnitt 12) ist er als eigene CRA-Anforderung geführt.

### 18.2 Verfahren

| Verfahren                        | Charakter                                                                                                        | Einordnung                                                                                                                |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **A/B-Redundanz (Dual-Bank)**    | Zwei vollständige Rootfs-Slots, Bootloader schaltet um, Boot-Zähler erzwingt Rückfall bei fehlgeschlagenem Start | Der Standard für Embedded. Atomar, rückrollbar, unabhängig vom Zustand des laufenden Systems                              |
| **Einzelslot mit Recovery**      | Ein Rootfs plus minimales Recovery-Image                                                                         | Halbiert den Flash-Bedarf, verlängert aber die Ausfallzeit und macht den Rückfall aufwendiger                             |
| **Dateibasiert / OSTree**        | Baumweise Aktualisierung mit gemeinsamen Objekten, Rückfall über Deployments                                     | Speichereffizient bei häufigen kleinen Änderungen, komplexerer Zustandsraum                                               |
| **Delta-Updates**                | Nur die Differenz wird übertragen, etwa über `casync`/`desync` oder blockweise Verfahren                         | Reduziert Übertragungsvolumen erheblich, relevant bei Mobilfunkanbindung. Ändert nichts an der Slot-Größe                 |
| **Container-/OCI-Updates**       | Nur die abgesetzte Einheit wird ersetzt                                                                          | Der Pfad für die schnelle Hälfte der Zwei-Geschwindigkeiten-Architektur aus 15.3                                          |
| **Paketbasiert (`apt`, `opkg`)** | Einzelpakete im laufenden System                                                                                 | Für Produktgeräte ungeeignet: Der resultierende Zustand ist nicht mehr eindeutig und damit weder testbar noch nachweisbar |

Yocto-seitig sind **RAUC** (`meta-rauc`), **SWUpdate** (`meta-swupdate`), **Mender** (`meta-mender`) und **Aktualizr/Uptane** (`meta-updater`) die verbreiteten Implementierungen; auf Debian-Basis (Abschnitt 16) kommen dieselben Werkzeuge zum Einsatz, RAUC und SWUpdate sind dort ebenso üblich. Buildroot (Abschnitt 17) liefert RAUC, SWUpdate und Mender als Pakete mit; da es keine Paketebene im Ziel gibt, bleibt dort nur das A/B-Vollimage.

### 18.3 Der Update-Mechanismus ist selbst Angriffsfläche

Ein Update-Kanal ist der direkteste Weg, beliebigen Code auf ein Gerät zu bringen. Er braucht deshalb dieselbe Sorgfalt wie die Fixes, die er ausliefert.

- **Signatur des Bundles, nicht des Transports.** TLS schützt die Strecke, nicht das Artefakt. Die Prüfung muss auf dem Gerät gegen einen im Secure Boot verankerten Vertrauensanker erfolgen. Zur Erneuerung dieses Ankers über 25 Jahre siehe 15.8 und die PKI-Abschnitte in [VPN, IPsec und WireGuard](./VPN_WireGuard.md).
- **Anti-Rollback.** Ein Angreifer, der eine ältere, signierte Version mit bekannter Lücke einspielen darf, hebt jede Sicherheitswartung auf. Gegenmaßnahme ist ein monotoner Versionszähler, im Idealfall in Fuses oder einem gesicherten Speicher. Der Konflikt zur gewünschten Rückfallebene ist real und wird üblicherweise so gelöst: Rückfall auf die unmittelbar vorherige Version innerhalb eines Zeit- oder Bootfensters erlaubt, danach Sperre.
- **Uptane** ist im Automotive-Umfeld das etablierte Sicherheitsmodell für den Kanal selbst. Es trennt Image- und Director-Repository und adressiert damit Angriffe, die eine reine Signaturprüfung nicht abdeckt, insbesondere das Einfrieren von Updates und das Zusammenstellen inkonsistenter Versionsmengen über mehrere Steuergeräte.
- **Zustandsbedingungen.** Ein Update darf den sicheren Betrieb nicht unterbrechen. Automotive verlangt definierte Fahrzeugzustände und die Zustimmung des Halters, Medizintechnik den ungestörten klinischen Betrieb und in aller Regel die Freigabe des Betreibers. Beides begrenzt die erreichbare Ausrollgeschwindigkeit und gehört in die Reaktionszeitzusage.

### 18.4 Was OTA an der Wartungsstrategie ändert

- **Die Reaktionszeit wird messbar und endet nicht beim Release.** Eine SSVC-Kategorie `Act` mit einer Zusage von 14 Tagen ist wertlos, wenn der Rollout drei Monate braucht. Die relevante Kennzahl ist nicht „Fix verfügbar", sondern **Zeit von der Bewertung bis zur Abdeckung eines definierten Flottenanteils**. Sie gehört ins Reporting nach Abschnitt 9.1.
- **Die Flotte konvergiert nie vollständig.** Geräte sind offline, abgeschaltet, außer Betrieb oder verweigern das Update. Es sind dauerhaft mehrere Softwarestände im Feld zu versorgen, was den Punkt aus 15.9 zusätzlich verschärft. Die Verknüpfung der Registry mit der Feldbestandsliste (Abschnitt 8) ist deshalb keine Kür: Ohne sie ist im Incident nicht bestimmbar, welche Geräte den Fix tatsächlich haben.
- **Ohne OTA verschiebt sich die Antwort früher zu kompensierenden Maßnahmen.** Wenn jeder Fix einen Werkstatt- oder Servicetechnikereinsatz bedeutet, ist die wirtschaftliche Grenze nach wenigen Kampagnen erreicht. Die in 15.10 beschriebene Verschiebung von Patch zu begründeter Nichtbehebung setzt dann nicht in der Mitte des Lebenszyklus ein, sondern fast sofort.
- **Die Update-Fähigkeit selbst muss überwacht werden.** Ein Gerät, das seit Monaten keinen Update-Check durchgeführt hat, ist ein eigener Befund, unabhängig von jeder CVE. Diese Kennzahl gehört neben die Schwachstellenkennzahlen.
- **Der Update-Weg altert mit.** Server-Endpunkte, TLS-Konfigurationen, Zertifikate und Protokollversionen halten keine 25 Jahre. Der Client auf dem Gerät muss mit einem Backend sprechen können, das mehrfach modernisiert wurde; das ist ein Kompatibilitätsversprechen, das beim Entwurf gegeben und dokumentiert werden muss.
- **Slot-Größe begrenzt die Wartungsdauer.** Die A/B-Aufteilung verdoppelt den Flash-Bedarf und wird zur Produktionseinführung festgelegt. Zusammen mit dem Punkt aus 15.2 folgt daraus: Die zum Serienstart reservierte Slot-Reserve bestimmt, wie lange Fixes überhaupt noch ausrollbar sind.

### 18.5 Konsequenzen für das Referenz-Setup

- **Das Update-Bundle ist ein Release-Artefakt.** Es gehört signiert und unveränderlich in das Registry-Bündel aus Abschnitt 8, zusammen mit der Bundle-Signatur, der verwendeten Schlüsselkennung und der Zielversionsangabe. Ein SBOM ohne das zugehörige Bundle beschreibt einen Stand, der nie ausrollbar war.
- **Die getrennte Security-Release-Linie aus Abschnitt 12 muss sich im Kanal abbilden.** Getrennte Bundles und getrennte Freigabewege, nicht nur getrennte Git-Zweige. Sonst ist die Trennung gegenüber Zulassungsstelle und Kunde nicht belegbar, und die Freistellung aus 15.6 geht verloren.
- **Rollout-Telemetrie speist die Feldbestandsliste.** Welche Version läuft auf welchem Gerät, seit wann, mit welchem Ergebnis. Das ist die Datenquelle, die die Registry-Verknüpfung aus Abschnitt 8 überhaupt erst füllt.
- **Der Update-Weg wird geübt.** Wie die Trockenübung des 24-Stunden-Meldewegs (Abschnitt 10) gehört auch ein vollständiger Durchlauf aus Bundle-Bau, Rollout, Fehlerfall und Rückfall in die jährliche Kadenz. Ein Update-Mechanismus, der in Jahr 8 zum ersten Mal ernsthaft benutzt wird, funktioniert erfahrungsgemäß nicht.
- **Erweiterung des Registry-Bündels:**

```
registry/my-product/1.4.2/
├── ...                       # wie Abschnitt 8
├── update-bundle.raucb       # bzw. .swu / Mender-Artefakt
├── update-bundle.sig         # Signatur und Schlüsselkennung
└── rollout-policy.json       # Zielgruppe, Staffelung, Zustandsbedingungen
```

### 18.6 Stolperfallen

- **Update-Mechanismus erst nach dem Sicherheitskonzept entworfen.** Anti-Rollback, Schlüsselerneuerung und Slot-Größe sind danach nicht mehr korrigierbar.
- **Signaturprüfung im Userspace ohne verankerte Kette.** Ohne Secure Boot bis zum prüfenden Code ist die Bundle-Signatur eine Formalie.
- **Kein Rückfall bei fehlgeschlagenem Start.** Ein Update, das das Gerät unbootbar macht, ist bei Feldgeräten der teuerste denkbare Fehler und in Volumenprodukten nach 15.2 nicht durch Hardwaretausch reparierbar.
- **Rollout ohne Staffelung.** Ein fehlerhaftes Update, das die gesamte Flotte gleichzeitig erreicht, hat kein Korrektiv mehr. Kanarienvogel-Gruppe und Abbruchkriterium gehören in die Rollout-Policy.
- **Reaktionszeitzusage ohne Rollout-Anteil.** Zusagen gegenüber Kunden und Prüfern, die nur die Fix-Bereitstellung messen, sind im Incident nicht haltbar.
- **Bundle nicht archiviert.** Ein Release, dessen Update-Artefakt nicht aufbewahrt wurde, lässt sich später weder erneut ausrollen noch forensisch nachvollziehen.

## Quellen

- [Yocto Project 6.0 „Wrynose" Release Notes](https://docs.yoctoproject.org/6.0/migration-guides/release-notes-6.0.html)
- [Yocto Project – Creating a Software Bill of Materials](https://docs.yoctoproject.org/6.0/dev-manual/sbom.html)
- [Yocto Project Security Manual – Checking for Vulnerabilities](https://docs.yoctoproject.org/6.0/security-manual/vulnerabilities.html)
- [Yocto Project – Migration notes for 6.0](https://docs.yoctoproject.org/6.0/migration-guides/migration-6.0.html)
- [BitBake User Manual: Setting Up The Environment With `bitbake-setup`](https://docs.yoctoproject.org/bitbake/dev/bitbake-user-manual/bitbake-user-manual-environment-setup.html)
- [OpenEmbedded Configuration Fragments](https://docs.yoctoproject.org/ref-manual/fragments.html)
- [Yocto Project Releases (LTS-Übersicht)](https://wiki.yoctoproject.org/wiki/Releases)
- [openembedded-core: `meta/conf/cve-check-map.conf`](https://git.openembedded.org/openembedded-core/tree/meta/conf/cve-check-map.conf?h=wrynose)
- [Bootlin: Announcing sbom-cve-check](https://bootlin.com/blog/announcing-sbom-cve-check-a-lightweight-cve-analysis-tool-for-your-sbom/)

Zum langen Horizont (Abschnitt 15):

- [Civil Infrastructure Platform: SLTS-Kernel](https://www.cip-project.org/) und [`isar-cip-core`](https://gitlab.com/cip-project/cip-core/isar-cip-core)
- [Kernel.org: Active kernel releases und Projektionen](https://www.kernel.org/category/releases.html)
- [Debian ELTS (Freexian)](https://www.freexian.com/lts/extended/)
- [UN-R156: Software Update and Software Update Management System](https://unece.org/transport/documents/2021/03/standards/un-regulation-no-156-software-update-and-software-update)
- [FDA: Deciding When to Submit a 510(k) for a Software Change to an Existing Device](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/deciding-when-submit-510k-software-change-existing-device)
- [NIST SP 800-208: Recommendation for Stateful Hash-Based Signature Schemes](https://csrc.nist.gov/pubs/sp/800/208/final)
- *Experiences with responsible usage of Open-Source Software*, Hartkopf, Irgang, Komenda, Much, VDA Automotive SYS / SPICE 2023, S. 5 f.

Zu Debian als Alternative (Abschnitt 16):

- [ISAR (Integration System for Automated Root filesystem generation)](https://github.com/ilbers/isar)
- [ELBE (Embedded Linux Build Environment)](https://elbe-rfs.org/)
- [debos](https://github.com/go-debos/debos)
- [Debian Security Tracker](https://security-tracker.debian.org/tracker/)
- [snapshot.debian.org](https://snapshot.debian.org/)
- [Debian Reproducible Builds](https://reproducible-builds.org/)
- [Debian LTS](https://wiki.debian.org/LTS) und [Debian Extended LTS](https://wiki.debian.org/LTS/Extended)
- [Freexian ELTS: Repository und Paketabdeckung](https://deb.freexian.com/extended-lts/)
- [Debian New Maintainers' Guide](https://www.debian.org/doc/manuals/maint-guide/) und [Debian Developer's Reference](https://www.debian.org/doc/manuals/developers-reference/) zu `quilt`, `dch` und `sbuild`

Zur eigenen Paketwartung und CI (Abschnitt 16.8):

- [sbuild](https://wiki.debian.org/sbuild) und [`mmdebstrap`](https://gitlab.mister-muffin.de/josch/mmdebstrap)
- [git-buildpackage-Handbuch](https://honk.sigxcpu.org/projects/git-buildpackage/manual-html/)
- [DEP-3: Patch Tagging Guidelines](https://dep-team.pages.debian.net/deps/dep3/)
- [reprepro](https://salsa.debian.org/brlink/reprepro) und [aptly](https://www.aptly.info/)
- [`debmirror`](https://manpages.debian.org/stable/debmirror/debmirror.1.en.html) und [`debrebuild`](https://manpages.debian.org/unstable/devscripts/debrebuild.1.en.html)
- [autopkgtest](https://salsa.debian.org/ci-team/autopkgtest) und [Lintian](https://lintian.debian.org/)
- [Security Tracker: Datenrepository](https://salsa.debian.org/security-tracker-team/security-tracker)
- [Open Build Service](https://openbuildservice.org/) als Alternative ab größerer Paketmenge

Zu Buildroot als Alternative (Abschnitt 17):

- [Buildroot](https://buildroot.org/) und [The Buildroot user manual](https://buildroot.org/downloads/manual/manual.html)
- [Buildroot: Releases und LTS-Linien](https://buildroot.org/download.html)
- [Buildroot `pkg-stats`: Paket- und CVE-Übersicht des Projekts](https://autobuild.buildroot.net/stats/)
- Buildroot-Handbuch, Abschnitte *Legal notice and licensing* (`make legal-info`), *Reproducible builds* (`BR2_REPRODUCIBLE`) und *Download infrastructure* (`BR2_PRIMARY_SITE`)
- *Mastering Embedded Linux Programming*, Vasquez/Simmonds, 3. Aufl. 2021, Kapitel 6 *Selecting a Build System*, S. 165 ff. und S. 179 zu `make legal-info`

Zu OTA-Updates (Abschnitt 18):

- [RAUC](https://rauc.io/) und [`meta-rauc`](https://github.com/rauc/meta-rauc)
- [SWUpdate](https://sbabic.github.io/swupdate/) und [`meta-swupdate`](https://github.com/sbabic/meta-swupdate)
- [Mender](https://docs.mender.io/)
- [Uptane Standard](https://uptane.org/)
- [libostree](https://ostreedev.github.io/ostree/)

Siehe auch: [SBOM](../compliance/SBOM.md), [Maintenance](./Maintenance.md), [OSS Qualification](../compliance/OSS_Qualification.md), [Ericsson yocto-security-tools](./Yocto_Security_Tools.md), [Grype](./Grype.md), [VPN, IPsec und WireGuard](./VPN_WireGuard.md), [Glossary](../Glossary.md)
