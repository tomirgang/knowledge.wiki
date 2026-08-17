# Referenz-Setup: SBOM, VEX und CVE-Maintenance mit Yocto 6.0

Konzept für ein produktionstaugliches Build- und Wartungs-Setup auf Basis von **Yocto Project 6.0 „Wrynose"** (LTS, Release April/Mai 2026, Support bis mindestens April 2030). Ziel ist ein Setup, das die Nachweispflichten aus [SBOM](../compliance/SBOM.md) und [Maintenance](./Maintenance.md) technisch erfüllt, ohne dass der Wartungsaufwand mit der Zahl der CVEs mitwächst.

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

**Abgrenzung:** Dieses Konzept behandelt *Security Maintenance*, nicht funktionale Sicherheit. Für die Frage, wie weit Linux überhaupt qualifizierbar ist, siehe [OSS Qualification](../compliance/OSS_Qualification.md). Die dortige Kernaussage gilt unverändert: Architektur so schneiden, dass Linux nicht sicherheitsverantwortlich ist.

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
        D --> E[sbom-cve-check<br/>gegen NVD / CVE-List / EUVD]
        E --> F[Triage: VEX + KEV + EPSS + SSVC]
        F --> G[Ticket / Advisory / CSAF]
    end

    F -.->|CVE_STATUS zurück ins Rezept| A
```

Der gestrichelte Pfeil ist der wichtigste Teil: Jede Triage-Entscheidung wird als `CVE_STATUS` in Git zurückgeschrieben und erzeugt beim nächsten Build automatisch das passende VEX-Statement. Damit ist die Bewertung versioniert, reviewbar und auditierbar – und muss nicht zweimal getroffen werden.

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
    ├── config/                       # Configuration Instance – eigenes Git-Repo mit Historie
    └── layers/                       # verwaltete Layer + sources-fixed-revisions.json
```

Bemerkenswert für die Nachweisführung: Das `config/`-Verzeichnis ist selbst ein Git-Repository und führt eine Historie der Konfiguration und aller `update`-Läufe. Der Konfigurationsstand ist damit ohne zusätzliches Zutun versioniert.

**Configuration Template** für das Produkt:

```json
{
  "version": "1.0",
  "description": "My Product – Yocto 6.0 wrynose",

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
            "description": "My Product – Release-Konfiguration",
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

**Initialisierung** – im CI vollständig nicht-interaktiv:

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

- **`rev` immer als exakter Commit-SHA**, nie als Branch-Name. `bitbake-setup` erlaubt beides — bei einem Branch-Namen wird jeweils die Spitze ausgecheckt, und der Build ist damit nicht reproduzierbar. `branch` bleibt trotzdem gesetzt: Es wird geprüft, dass der `rev` tatsächlich auf diesem Branch liegt.
- **`sources-fixed-revisions.json` ist das Nachweisartefakt.** `bitbake-setup` schreibt die tatsächlich ausgecheckten Revisionen in diese Datei unter `layers/`. Sie hat das Format einer Source-Override-Datei und kann per `--source-overrides` wieder in ein `init` eingespeist werden — damit lässt sich ein Release-Stand jederzeit exakt rekonstruieren, auch wenn die ursprüngliche Konfiguration einen Branch statt eines SHA nannte. **Diese Datei gehört pro Release in die Registry** (siehe Abschnitt 8).
- **Configuration Template ins Versionsverwaltungssystem**, entweder in einer eigenen Registry (Git-Repo mit `*.conf.json`-Dateien, per `registry`-Setting angebunden) oder als Datei neben dem Produkt-Layer. Für den zweiten Fall ist `bb-layers-file-relative` gedacht: Liegt `meta-my-product` im selben Repo wie die Konfigurationsdatei, wird der Layer relativ zur Konfigurationsdatei eingebunden, statt von `bitbake-setup` verwaltet zu werden.
- **LTS-Linie `wrynose` als einzige Basis**; Rezept-Upgrades erfolgen über die LTS-Stable-Updates, nicht durch selektives Cherry-Picking aus `master`.
- **Der BSP-Layer ist der kritische Punkt:** Ein SoC-Vendor-BSP, das nur bis Kernel 6.6 gepflegt wird, macht den CRA-Supportzeitraum von fünf Jahren technisch unerfüllbar. **Diese Frage gehört in die Bauteilauswahl, nicht in die Wartung.**

**Weitere nutzbare Mechanismen:**

| Befehl / Option                      | Nutzen im Wartungsbetrieb                                                                                                                                                                                                                   |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `bitbake-setup status`               | Zeigt Abweichungen zwischen Setup und Configuration Template — als CI-Gate geeignet, um Drift zu erkennen                                                                                                                                   |
| `bitbake-setup update`               | Bringt das Setup auf den Stand der Konfiguration. Arbeitet seit 6.0 **nicht-destruktiv**: lokale Commits in Layern werden auf die neue Upstream-Revision rebased, unversionierte Änderungen blockieren den Lauf statt still verlorenzugehen |
| `--rebase-conflicts-strategy=backup` | Sichert einen konfliktbehafteten Layer in ein Zeitstempel-Verzeichnis und klont neu — der sichere Weg in der Pipeline                                                                                                                       |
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

`buildhistory` liefert nebenbei den Paket-/Größen-/Abhängigkeits-Diff zwischen zwei Releases – in Audits regelmäßig die schnellste Antwort auf „Was hat sich seit dem letzten Stand geändert?".

`bitbake-setup` richtet per Default (`common-sstate = yes`) ein gemeinsames sstate-Verzeichnis und eine gemeinsame Hash-Equivalence-Datenbank für alle Setups eines Top Directory ein. Sobald ein firmenweiter Hash-Equivalence-Server im Spiel ist – wie oben konfiguriert – gehört das abgeschaltet und sstate stattdessen explizit in der Build-Konfiguration gesetzt:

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

Das `dl-dir`-Setting von `bitbake-setup` sollte auf **dasselbe** Verzeichnis zeigen wie `DL_DIR` des Builds. Dann liegt in einem einzigen Verzeichnis alles, was zum Aufsetzen *und* Bauen nötig ist – die Layer-Repositories eingeschlossen –, und der Release-Build lässt sich mit `bitbake-setup --no-network` und `BB_NO_NETWORK = "1"` vollständig offline wiederholen. Genau das ist der Nachweis, der bei einem Audit in Jahr 6 verlangt wird.

```bash
bitbake-setup settings set default dl-dir /work/downloads
```

Zusätzlich `INHERIT += "archiver"` mit `ARCHIVER_MODE[src] = "patched"` für die GPL-Quellcode-Herausgabe. Dieselben Artefakte decken die Lizenzpflichten mit ab (Doppelnutzen, siehe [SBOM](../compliance/SBOM.md)).

## 4. SBOM-Erzeugung

`create-spdx` ist in Yocto 6.0 über `INHERIT_DISTRO` **standardmäßig aktiv** und erzeugt SPDX 3.0. Die Variante `create-spdx-2.2` wurde in 6.0 entfernt – wer noch SPDX 2.2 an Kunden liefert, konvertiert nachgelagert aus SPDX 3.0.

### 4.1 Konfiguration

```bitbake
# conf/distro/my-distro.conf (Auszug)

# create-spdx ist über INHERIT_DISTRO bereits aktiv.

SPDX_PRETTY = "1"
SPDX_INCLUDE_SOURCES = "1"
SPDX_INCLUDE_COMPILED_SOURCES = "1"

# Neu in 6.0 – für Embedded der eigentliche Mehrwert:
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

`SPDX_INCLUDE_KERNEL_CONFIG` ist der praktisch wertvollste Schalter des 6.0-Releases: Die Kernel-`.config` ist genau die Information, die man bei der Triage von Kernel-CVEs braucht (»Subsystem gar nicht einkompiliert«) und die man sonst manuell nachreichen muss. Sie ist außerdem laut [OSS Qualification](../compliance/OSS_Qualification.md) ohnehin Teil des Konfigurationsnachweises.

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

### 4.3 Datenqualität – der eigentliche Aufwand

Die SBOM-Erzeugung ist ein Einzeiler. Die Arbeit steckt in der Zuordenbarkeit; lückenhafte purl/CPE-Zuordnung ist laut [SBOM](../compliance/SBOM.md) der Hauptgrund für schlechte SBOM-Qualität.

**Maßnahmen, in dieser Reihenfolge:**

1. **`CVE_PRODUCT` in eigenen und angepassten Rezepten setzen.** Default ist `BPN`; das trifft bei einem Rezept `libfoo-native` oder `my-vendor-openssl` daneben. Format `vendor:product`, mehrere Paare möglich:

  ```bitbake
   CVE_PRODUCT = "openssl:openssl"
   CVE_VERSION = "${@d.getVar('PV').split('+')[0]}"
  ```

2. **`SPDX_PACKAGE_URLS`** (ersetzt das in 6.0 deprecated `SPDX_PACKAGE_URL`) für Komponenten, deren purl nicht automatisch ableitbar ist – typisch bei Vendor-Blobs und internen Rezepten.
2. **`SPDX_GIT_PURL_MAPPINGS`** für interne Git-Hosts, damit eigene Komponenten überhaupt eine stabile purl bekommen.
3. **`SPDX_CONCLUDED_LICENSE`** dort, wo die automatische Lizenzerkennung nachweislich falsch liegt – mit Begründung im Commit.

**Regressionsschutz:** Ein CI-Gate, das die Anzahl der Komponenten ohne purl/CPE zählt und einen Anstieg gegenüber dem letzten Release als Fehler wertet. Ohne dieses Gate erodiert die Datenqualität mit jedem neuen Rezept.

### 4.4 Was das SBOM nicht abdeckt

- **Vorkompilierte Vendor-Binaries** (Firmware-Blobs, proprietäre GPU-Treiber, `-bin`-Rezepte): erscheinen als Komponente, aber ohne belastbare Version. Hier ist ergänzende **Binäranalyse** nötig – als Ergänzung, nicht als Ersatz.
- **Zugekaufte BSPs ohne Quellen:** SBOM vom Lieferanten vertraglich einfordern, inklusive Update-Zusage über die geplante Produktlebensdauer. Fehlt das, ist es ein Beschaffungs-, kein Engineering-Problem.
- **Applikationsschicht** (Container, Python-/Node-/Rust-Abhängigkeiten oberhalb des Images): eigener Scan (OSV.dev), Ergebnis in dasselbe SBOM mergen.

## 5. VEX

### 5.1 Erzeugung

```bitbake
INHERIT += "vex"
```

Die `vex`-Klasse erzeugt pro Rezept `${CVE_CHECK_DIR}/${PN}_cve.json` und aggregiert beim Image-Build zu `${IMAGE_NAME}.vex.json`. Sie braucht **keine** CVE-Datenbank und keinen Netzwerkzugriff – sie exportiert nur, was die Metadaten über Patch-Stand und `CVE_STATUS` hergeben. Deshalb ist sie im Release-Build praktisch kostenlos und sollte immer aktiv sein.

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

### 5.3 Formatwahl

| Zweck                                             | Format                                    | Erzeugung                                     |
| ------------------------------------------------- | ----------------------------------------- | --------------------------------------------- |
| Build-intern, Werkzeugkette                       | Yocto-VEX-Manifest / SPDX-3.0-eingebettet | `vex`-Klasse, `SPDX_INCLUDE_VEX`              |
| Automatisierte Weitergabe, Scanner (Trivy, Grype) | **OpenVEX**                               | Konvertierung aus dem VEX-Manifest, `vexctl`  |
| Formale Kommunikation nach außen, BSI-Erwartung   | **CSAF 2.0 VEX-Profil**                   | aus der Triage-Datenbank, nicht aus dem Build |

Siehe [VEX / OpenVEX](../Glossary.md#vex--openvex). Wichtig: VEX-Aussagen sind produkt- **und** versionsspezifisch und veralten mit jedem Build. Ein einmalig erstelltes VEX-Dokument ist kein Asset, sondern ein Haftungsrisiko.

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

**Empfehlung für das Referenz-Setup:**

- **Release-Build:** `INHERIT += "vex"` (immer), `cve-check` **nicht** im Release-Build. Ein Release-Build, der eine externe Datenbank zieht, ist nicht reproduzierbar und nicht netzwerkfrei baubar.
- **Nightly-Build / Merge-Request:** `INHERIT += "cve-check"` für schnelles Entwicklerfeedback, mit `sbom-cve-check-recipe` für Rezept-Analysen ohne Kompilierung.
- **Monitoring:** `sbom-cve-check` gegen die in der Registry abgelegten SBOMs. Das ist der Pfad, der auch für ein Release aus dem Jahr 2027 im Jahr 2031 noch funktioniert.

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

- **NVD** als Primärquelle der Werkzeuge – aber nicht als alleinige Wahrheit behandeln.
- **CVE-List** (direkt von den CNAs) parallel, `sbom-cve-check` unterstützt beides. Der Kernel-CNA publiziert dort schneller als die NVD anreichert.
- **EUVD (ENISA)** als zweite Quelle einbinden, spätestens weil NIS2-Pflichten daran hängen und ENISA seit November 2025 CVE Root für europäische Einrichtungen ist.
- **Distro-/Yocto-Tracker** für Backport-Bewusstsein. Der Yocto-Project-eigene CVE-Status je Release ist für die LTS-Linie die präziseste Quelle.
- **CISA KEV** und **EPSS** als Priorisierungs-Feeds, täglich abgerufen. EPSS-Werte sind volatil; ein zum Release eingefrorener Score ist wertlos (siehe [EPSS](../Glossary.md#epss)).

### 6.3 Sonderfall Kernel

Die CVE-Flut des Kernel-CNA (432 CVEs in unter 48 Stunden im Juli 2026) macht Ticket-pro-CVE unmöglich. Das Setup begegnet dem dreifach:

1. **Kadenz statt Triage:** Verbindliche Regel „aktueller Stable-Punktrelease der gewählten LTS-Linie innerhalb von *n* Wochen", nicht „jede Kernel-CVE wird einzeln bewertet". Yocto 6.0 liefert Linux 6.18 LTS als Referenz.
2. **Automatische Vorfilterung:** Yocto bringt Helper-Skripte mit, die Kernel-CVEs gegen die tatsächlich kompilierten Quelldateien prüfen. Zusammen mit `SPDX_INCLUDE_KERNEL_CONFIG` reduziert das den manuellen Anteil erheblich.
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
   CISA KEV (Ausnutzung) ────┘                                        │
                                                                      ▼
                                            Fix / Mitigation / Advisory / dokumentiertes Akzeptieren
```

**Feste Regeln des Setups:**

- **KEV-Treffer eskaliert immer**, unabhängig vom CVSS-Score – aber erst nach VEX-Prüfung. Eine ausgenutzte Schwachstelle in nicht erreichbarem Code bleibt irrelevant.
- **SSVC-Baum wird einmal produktspezifisch festgelegt** und dann unverändert angewendet. Der Nutzen liegt in der Nachvollziehbarkeit, nicht in der Feinjustierung.
- **Jede Entscheidung endet in `CVE_STATUS**` – auch „Act". Dann eben mit `backported-patch` nach dem Fix. Eine Entscheidung, die nur im Ticketsystem steht, taucht im nächsten Scan wieder auf.
- **Kein CVSS-Schwellwert als alleiniges Steuerungsmaß.** Siehe [CVSS 4.0](../Glossary.md#cvss-40).

Für den nachgelagerten Schritt — das Backporten des Upstream-Fixes auf die eingefrorene Rezeptversion — siehe [Ericsson yocto-security-tools](./Yocto_Security_Tools.md). Die Werkzeuge lesen die `cve-summary.json` aus `sbom-cve-check` direkt ein und respektieren bestehende `CVE_STATUS`-Einträge.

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
- **Retention ≥ Supportzeitraum + Puffer.** CRA verlangt mindestens fünf Jahre; Medizintechnik eher 10+. Die Registry überlebt damit typischerweise das Build-System – noch ein Grund, das Monitoring nicht von BitBake abhängig zu machen.
- **Über eine API abfragbar**, denn die 24-Stunden-Meldefrist des CRA lässt keinen Raum für „Wer hat nochmal das SBOM von 1.4.2?".
- **Verknüpft mit der Feldbestandsliste:** Welche Seriennummern / Fahrzeuge / Geräte tragen welchen Software-Stand? Ohne diese Zuordnung ist das beste SBOM im Incident-Fall nutzlos.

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

Bewusst **nicht** als KPI: die absolute CVE-Anzahl. Sie ist seit dem Kernel-CNA-Modell als Steuerungsgröße gescheitert und erzeugt falsche Anreize.

### 9.2 Extern (Kunden, Behörden)

- **CSAF 2.0** Advisories, generiert aus der Triage-Datenbank, publiziert über `https://my-company.example/.well-known/csaf/provider-metadata.json`; Verweis in `security.txt`. BSI TR-03183-3 setzt CSAF faktisch voraus.
- **SBOM auf Anfrage** an die Marktüberwachung – nach CRA Anhang VII Teil der technischen Dokumentation, keine Veröffentlichungspflicht.
- **Coordinated Vulnerability Disclosure Policy** nach ISO/IEC 29147/30111, mit benanntem PSIRT-Kontakt.
- **CRA-Meldewege:** Zugang zur Single Reporting Platform eingerichtet und **getestet**, bevor die Fristen ab 11.09.2026 greifen. 24 h Frühwarnung / 72 h Meldung / 14 Tage Abschlussbericht lassen keinen Raum für Recherche oder Zugangsklärung.

## 10. Wartungskadenz

| Takt          | Tätigkeit                                                                                                                      |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| Täglich       | `sbom-cve-check` gegen alle aktiven Release-SBOMs; KEV- und EPSS-Feed aktualisieren                                            |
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
| Betroffenheit bewerten                                     | VEX-Manifest + dokumentierte SSVC-Entscheidungen                                     |

Fuzzing der externen Schnittstellen ist bewusst mit aufgeführt: Nach den Erfahrungen aus [OSS Qualification Talk](../compliance/OSS_Qualification_Talk.md) liefert es auch im Kernel relevante Befunde, hat aber hohen Initialaufwand (syzkaller) – also früh einplanen, nicht nachrüsten.

## 13. Bekannte Stolperfallen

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

- Stand Ende Juli 2026 ist **keine harmonisierte CRA-Norm** im EU-Amtsblatt zitiert. Bis dahin muss direkt gegen Anhang I nachgewiesen werden; EN 40000-1-3 ist zu beobachten.
- **IEC 62304 Edition 2** (erwartet August 2026) ändert für Medizinprodukte das Klassenschema; die harmonisierte Fassung bleibt vorerst EN 62304:2006+A1:2015.
- Die **EUVD**-Anbindung ist werkzeugseitig noch nicht so gut abgedeckt wie NVD; eigener Konnektor voraussichtlich nötig.
- **`sbom-cve-check`** ist neu in 6.0 (Bootlin) und in der Praxis noch jung – Fallback auf `cve-check` bzw. einen zweiten Scanner für Cross-Checks vorsehen.

## Quellen

- [Yocto Project 6.0 „Wrynose" Release Notes](https://docs.yoctoproject.org/6.0/migration-guides/release-notes-6.0.html)
- [Yocto Project – Creating a Software Bill of Materials](https://docs.yoctoproject.org/6.0/dev-manual/sbom.html)
- [Yocto Project Security Manual – Checking for Vulnerabilities](https://docs.yoctoproject.org/6.0/security-manual/vulnerabilities.html)
- [Yocto Project – Migration notes for 6.0](https://docs.yoctoproject.org/6.0/migration-guides/migration-6.0.html)
- [BitBake User Manual – Setting Up The Environment With `bitbake-setup](https://docs.yoctoproject.org/bitbake/dev/bitbake-user-manual/bitbake-user-manual-environment-setup.html)`
- [OpenEmbedded Configuration Fragments](https://docs.yoctoproject.org/ref-manual/fragments.html)
- [Yocto Project Releases (LTS-Übersicht)](https://wiki.yoctoproject.org/wiki/Releases)
- [openembedded-core: `meta/conf/cve-check-map.conf](https://git.openembedded.org/openembedded-core/tree/meta/conf/cve-check-map.conf?h=wrynose)`
- [Bootlin: Announcing sbom-cve-check](https://bootlin.com/blog/announcing-sbom-cve-check-a-lightweight-cve-analysis-tool-for-your-sbom/)

Siehe auch: [SBOM](../compliance/SBOM.md), [Maintenance](./Maintenance.md), [OSS Qualification](../compliance/OSS_Qualification.md), [Ericsson yocto-security-tools](./Yocto_Security_Tools.md), [Glossary](../Glossary.md)
