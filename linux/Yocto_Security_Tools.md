# Ericsson yocto-security-tools

Werkzeugsammlung von Ericsson zur **automatisierten Behebung** von CVEs in Yocto-/OpenEmbedded-Rezepten: [github.com/Ericsson/yocto-security-tools](https://github.com/Ericsson/yocto-security-tools) (MIT, Python 3.9+, PyPI-Paket `yocto-security-tools`).

## Einordnung

Das [Referenz-Setup Yocto 6.0](./Reference_Yocto.md) deckt *Erkennen*, *Bewerten* und *Berichten* ab. Was dort bewusst offen bleibt, ist der teuerste Schritt: das **Backporten** eines Upstream-Fixes auf die eingefrorene Rezeptversion. Genau dort setzt dieses Projekt an.

```
SBOM ──► sbom-cve-check ──► cve-summary.json
                                   │
                                   ▼
                    ┌──────────────────────────────┐
                    │  yocto-security-tools        │
                    │  1. Fix-Commit finden        │
                    │  2. Patch anwenden (devtool) │
                    │  3. Konflikte lösen (KI)     │
                    └──────────────────────────────┘
                                   │
                                   ▼
                Patch + SRC_URI-Update + CVE_STATUS im Meta-Layer
                                   │
                                   ▼
                       Nächster Build ──► neues VEX
```

Damit schließt es die Lücke zwischen Triage-Entscheidung („Act") und der tatsächlichen Rezeptänderung — der Teil, der bei langlebigen Produkten den Löwenanteil der Wartungsarbeit ausmacht, weil eine Version aus Jahr 1 in Jahr 6 keinen Upstream-Patch mehr sauber annimmt.

## Die drei Werkzeuge

| Werkzeug | Aufgabe |
| -------- | ------- |
| **`cve-metadata-extractor`** | Findet den/die Fix-Commit(s) zu einer CVE aus öffentlichen Quellen (Debian Security Tracker, OSV, CVEList V5, Ubuntu, NVD) |
| **`cve-corrector`** | Wendet den Fix per `devtool` auf das Rezept an: Cherry-Pick, Build, ptest, `devtool finish`, Patch-Export und Meta-Layer-Commit |
| **`cve-agent`** | Orchestriert den Ablauf und löst Cherry-Pick-Konflikte KI-gestützt auf |

Die drei sind eigenständig nutzbar und über die Datei `cve-metadata.json` gekoppelt. Der Agent ruft den Corrector ausschließlich als **Subprozess** auf — es gibt keine Python-Importe zwischen den Paketen. Ein Absturz des Correctors reißt den Agenten nicht mit.

## Installation

```bash
pip install yocto-security-tools
```

Voraussetzungen: Python 3.9+, Git, für Corrector und Agent eine **gesourcete Yocto-Build-Umgebung** (`BBPATH` muss gesetzt sein). Für den Agenten zusätzlich ein KI-Backend-CLI. Optional `patchutils` (liefert `interdiff`) — damit zeigt der Agent zusätzlich das Delta zwischen Upstream-Fix und angepasstem Backport, was das Review deutlich beschleunigt.

## Ablauf

### 1. Metadaten extrahieren

```bash
# Direkt aus dem Yocto-Scanergebnis
cve-metadata-extractor --yocto-summary cve-summary.json --output cve-metadata.json

# Einzelne CVE
cve-metadata-extractor --cve-id CVE-2024-1234 --cve-component-name openssl
```

Die Eingabe `cve-summary.json` ist genau das Format, das die `sbom-cve-check`-Klasse aus Yocto 6.0 erzeugt — die Kopplung an das Referenz-Setup ist also direkt gegeben. Alternativ VEX-Eingaben oder eine CVE-Liste.

Die Quellen werden in Registrierungsreihenfolge abgefragt, Ergebnisse zusammengeführt und Commit-Hashes dedupliziert. Optional prüft `--check-oe-status`, ob die CVE in den konfigurierten OE-Branches bereits behoben ist.

**Ausgabeformat `cve-metadata.json`:**

```json
{
  "CVE-YYYY-NNNN": {
    "name": "openssl",
    "hashes": ["<commit-sha>"],
    "hash_details": [{"hash": "…", "url": "…", "source": "debian"}],
    "series":  [{"pull_url": "…", "commits": ["…"]}],
    "patches": [{"url": "…", "tags": "…"}],
    "references": ["https://…"],
    "oe_status": "fixed-in-scarthgap"
  }
}
```

### 2. Patch anwenden

```bash
source oe-init-build-env
cve-corrector --cve-id CVE-2024-1234 --cve-info cve-metadata.json

# Nach manueller Konfliktlösung fortsetzen
cve-corrector --continue
```

Der Corrector ist eine Zustandsmaschine mit persistiertem Zustand (atomar geschrieben, `tempfile` + `os.replace`), deshalb ist `--continue` jederzeit möglich:

1. **LoadMetadata** — Eintrag validieren
2. **CheckCveStatus** — steht im Rezept bereits ein `CVE_STATUS` mit `Ignored`/`Patched`, bricht der Lauf mit Exit 16 ab
3. **SetupWorkspace** — `devtool modify <recipe>`, Upstream-Remote einrichten, CVE-Branch anlegen
4. **CheckApplicability** — per `git blame` prüfen, ob der verwundbare Code in dieser Rezeptversion überhaupt existiert
5. **CherryPick** — Strategien in dieser Reihenfolge: Einzel-Commit, Serie, Auswahl des konfliktärmsten Commits
6. **Build** — `devtool build` (abschaltbar)
7. **Ptest** — Vorher/Nachher-Vergleich der Testergebnisse (abschaltbar)
8. **Finish** — `devtool finish`, `SRC_URI` aktualisieren, Patch exportieren, Meta-Layer-Commit erzeugen

Schritt 2 ist bemerkenswert: Das Werkzeug respektiert die im Rezept hinterlegte VEX-Entscheidung. Wer nach der Konvention aus dem [Referenz-Setup](./Reference_Yocto.md) arbeitet, bekommt hier automatisch den Schutz davor, eine bereits als „nicht betroffen" bewertete CVE erneut zu bearbeiten.

Schritt 4 ist der eigentliche Gewinn gegenüber Handarbeit: Die Frage „betrifft mich das überhaupt?" wird nicht anhand der Versionsnummer, sondern anhand des tatsächlich vorhandenen Codes beantwortet — also genau die Falsch-Positiv-Klasse, die bei Backports und Vendor-Patches entsteht.

**Abhängige Commit-Ketten.** `--fix-url` ist wiederholbar. Eine URL wendet einen Fix-Commit (oder die Commits eines Pull Requests) an; mehrere URLs gelten als eine geordnete, voneinander abhängige Kette — die Reihenfolge bestimmt der Aufrufer, und **alle** Commits müssen anwendbar sein, sonst stoppt der Lauf am Konflikt:

```bash
cve-corrector --cve-id CVE-2026-XXXXX --recipe acl \
  --fix-url https://…/commit/?id=5906d286… \
  --fix-url https://…/commit/?id=0071c6d1… \
  --fix-url https://…/commit/?id=170dbd3b…
```

### 3. KI-gestützte Konfliktlösung

```bash
cve-agent --cve-id CVE-2024-1234 --cve-info cve-metadata.json --trust

# Stapelverarbeitung
cve-agent --cve-list cves.txt --cve-info cve-metadata.json --trust

# Claude Code als Backend
cve-agent --cve-id CVE-2024-1234 --cve-info cve-metadata.json --backend claude --model sonnet
```

Die Schleife: Corrector aufrufen → Exit-Code auswerten → bei behebbarem Fehler KI-Sitzung mit Kontext (Konfliktdetails, Build-Log, ptest-Ergebnis, gelernte Muster) starten → `--continue` → wiederholen bis Erfolg oder Retry-Limit.

**Backends:** `kiro` (Default, treibt [kiro-cli](https://github.com/kirodotdev/Kiro)) und `claude` (treibt die [Claude Code](https://code.claude.com) CLI direkt, muss authentifiziert auf dem `PATH` liegen). Eigene Backends lassen sich als Plugin ergänzen.

**Wissensbasis:** Erfolgreiche Konfliktlösungen werden als `ResolutionPattern` in `knowledge.json` abgelegt (Rezept, Konflikttyp, betroffene Dateien, Änderungszusammenfassung) und bei ähnlichen Fällen in den Prompt eingespeist. Bei einer Rezeptfamilie, die über Jahre immer wieder dieselbe Art Konflikt erzeugt, ist das der eigentliche Hebel.

## Exit-Codes

Der Corrector kommuniziert das Ergebnis ausschließlich über Exit-Codes — dadurch ist er ohne Weiteres in eine CI-Pipeline einhängbar, auch ohne den Agenten.

| Code | Bedeutung | Kategorie |
| ---- | --------- | --------- |
| 0 | Erfolg | — |
| 1 | Cherry-Pick-Konflikt | behebbar |
| 3 | ptest schlägt nach dem Patch fehl | behebbar |
| 4 | Build schlägt nach dem Patch fehl | behebbar |
| 2, 5–10 | Checkout-, Patch-, Metadaten-, Git-, Devtool-Fehler; Build/ptest bereits vorher defekt | nicht behebbar, Eskalation |
| 11 | Fix bereits enthalten | überspringen |
| 12 | Verwundbarer Code nicht vorhanden | überspringen |
| 13–15 | Trust abgelehnt, interner Agentenfehler, KI-Timeout | Agent |
| 16 | `CVE_STATUS` des Rezepts markiert die CVE als Ignored/Patched | nicht behebbar |

Die Codes 11, 12 und 16 sind für die Nachweisführung interessant: Sie liefern eine maschinenlesbare Begründung, die sich direkt in einen `CVE_STATUS`-Eintrag mit passendem Reason übersetzen lässt (`fix-file-included`, `not-applicable-config`, `version-not-in-range`).

## Sicherheitsmechanismen

Für ein Werkzeug, das eine KI Quellcode ändern lässt, ist die Absicherung der entscheidende Punkt. Das Projekt adressiert das explizit:

| Grenze | Mechanismus |
| ------ | ----------- |
| **Dateibereich der KI** | Git-`pre-commit`-Hook: Die KI darf nur die Dateien ändern, die der Upstream-Fix anfasst. Unautorisierte Änderungen werden zurückgesetzt. Gilt für beide Backends gleichermaßen |
| **Audit** | Jede KI-Sitzung schreibt ein Protokoll inklusive Abweichungen vom erwarteten Umfang |
| **Review** | Diff-Anzeige, Commit-Amendment und Freigabe-Workflow; ohne `--trust` mit menschlicher Zustimmung vor jedem Fortsetzen |
| **Plugin-Laden** | Verzeichnis muss dem aufrufenden Benutzer gehören und darf nicht world-writable sein; Symlinks werden abgelehnt |
| **Git-Subprozesse** | `GIT_ENV_ALLOWLIST` — nur unbedenkliche Variablen werden durchgereicht, Tokens nie |
| **Zustandsdateien** | Atomar geschrieben, um Korruption bei Abbruch zu vermeiden |

## Konfiguration

Konfiguration in `cve_metadata_extractor/config.json`, überschreibbar per `CVE_EXTRACTOR_CONFIG`. Ablage XDG-konform: Daten unter `~/.local/share/yocto-security-tools/`, Cache unter `~/.cache/yocto-security-tools/` (`CVE_TOOLS_DATA_DIR`, `CVE_TOOLS_CACHE_DIR`).

Relevante Umgebungsvariablen: `GITHUB_TOKEN` (für PR-Metadaten erforderlich), `OPENEMBEDDED_TOKEN`, `BBPATH`, `CVE_EXTRA_SOURCES_DIR`, `CVE_EXTRA_BACKENDS_DIR`.

> **Stolperfalle:** Der Konfigurationsschlüssel `oe_branches` steht per Default auf `["scarthgap"]`. Wer nach dem [Referenz-Setup](./Reference_Yocto.md) auf der LTS-Linie **Wrynose** arbeitet, muss das anpassen, sonst wird der OE-Fix-Status gegen die falsche Release-Linie geprüft.

## Bewertung für den Produktiveinsatz

**Wofür es sich anbietet:**

- Der Applikabilitätscheck per `git blame` und der `CVE_STATUS`-Respekt sparen Arbeit an genau der Stelle, an der bei Embedded Linux die meisten Falsch-Positiven entstehen.
- Der Corrector ist auch **ohne** KI-Anteil sinnvoll: Metadatensuche, Cherry-Pick, Build- und ptest-Verifikation und der fertige Meta-Layer-Commit sind der mechanische Teil der Arbeit, der sich ohnehin nicht sinnvoll von Hand erledigen lässt.
- Die Kopplung an `cve-summary.json` und `CVE_STATUS` passt ohne Adapter in das Referenz-Setup.
- Die ptest-Vorher/Nachher-Prüfung adressiert genau die Erfahrung aus dem [OSS Qualification Talk](../compliance/OSS_Qualification_Talk.md), dass OSS-Tests zur Regressionsabsicherung taugen — auch wenn sie zur Qualifikation nicht ausreichen.

**Was zu klären ist:**

- **KI-erzeugte Patches im regulierten Umfeld.** Ein Backport, dessen Konfliktlösung von einem Modell stammt, braucht im Kontext von ISO 26262 oder IEC 62304 dieselbe Review- und Freigabetiefe wie jeder andere Patch. Die Mechanismen dafür sind vorhanden (Scope-Hook, Audit-Log, Review-Workflow, `--sign-off`), aber `--trust` im Batch-Betrieb ist eine bewusste Entscheidung, die im Prozess dokumentiert gehören sollte. Empfehlung: `--trust` höchstens in einem Vorbereitungslauf, dessen Ergebnis anschließend regulär reviewt wird.
- **Reifegrad.** Das Projekt ist jung (Stand August 2026 aktiv gepflegt, mit CI, CodeQL, mypy, OpenSSF Best Practices und Scorecard, aber kleiner Nutzerbasis). Für eine Produktlinie mit 10 Jahren Wartungshorizont ist die eigene Spiegelung des Repositories und die Bereitschaft, das Werkzeug notfalls selbst zu pflegen, einzuplanen.
- **Nur Quellcode-Rezepte.** Für Vendor-Blobs und `-bin`-Rezepte greift der Ansatz naturgemäß nicht.
- **Netzwerkzugriff.** Der Extractor spricht mit externen Diensten und legt lokale Git-Mirrors an. Er gehört damit in die Monitoring-Umgebung, nicht in den netzwerkfreien Release-Build.

## Quellen

- [Ericsson/yocto-security-tools auf GitHub](https://github.com/Ericsson/yocto-security-tools) (MIT)
- [yocto-security-tools auf PyPI](https://pypi.org/project/yocto-security-tools/)
- [OpenSSF Best Practices — Projekt 13578](https://www.bestpractices.dev/projects/13578)

Siehe auch: [Referenz-Setup Yocto 6.0](./Reference_Yocto.md), [Maintenance](./Maintenance.md), [SBOM](../compliance/SBOM.md), [VEX / OpenVEX](../Glossary.md#vex--openvex)
