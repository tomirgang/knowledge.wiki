# Hyprland auf Debian — mein Setup

> Stand: 2026-08-16 · Host `frame` · Debian **forky/sid** · Hyprland **0.56.2** (Source-Build)  
> Installiert mit [LinuxBeginnings/Debian-Hyprland](https://github.com/LinuxBeginnings/Debian-Hyprland) („KooL Dots")  
> Repo lokal: `~/git/Debian-Hyprland` · Compositor-Interna: [Hyprland](./Hyprland.md)

---

## 1. System-Steckbrief

|                   |                                                                                |
| ----------------- | ------------------------------------------------------------------------------ |
| **Hardware**      | Framework Laptop, Intel Raptor Lake-P **Iris Xe** (`i915`), Panel BOE 0x0BCA   |
| **Display**       | `eDP-1`, **2256x1504@60Hz**, Scale 1, XRGB8888, sRGB-Preset                    |
| **Distro**        | Debian GNU/Linux **forky/sid**, Kernel `7.1.7+deb14-amd64`                     |
| **Compositor**    | Hyprland **v0.56.2**, Commit `efb50993`, aus **Quellcode** gebaut              |
| **Login-Manager** | **GDM** (`gdm3 50.1-2`)                                                        |
| **Session**       | Wayland, `gdm-password`, Session-File aus `/usr/local/share/wayland-sessions/` |
| **Config-Format** | **Legacy `hyprland.conf**` (hyprlang) — Lua-Config vorhanden, aber deaktiviert |
| **Tastatur**      | `kb_layout = eu` → **EurKEY (US)**                                             |
| **Dotfiles**      | KooL Hyprland-Dots **v2.3.25** (Debian-Branch)                                 |

Bibliotheks-Versionen (alle passgenau gegen den Build, kein ABI-Drift):

```
Hyprgraphics 0.5.1 · Hyprutils 0.14.0 · Hyprcursor 0.1.13 · Hyprlang 0.6.8 · Aquamarine 0.14.0
ABI-String: efb50993…_aq_0.14_hu_0.14_hg_0.5_hc_0.1_hlg_0.6
```

Der ABI-String ist relevant für `hyprpm`: Plugins müssen exakt dagegen gebaut sein.

---

## 2. Das Hyprland-Ökosystem

„Hyprland" ist im Alltag nicht ein Programm, sondern **fünf Schichten**, die von  
verschiedenen Leuten gepflegt werden. Wer das trennt, weiß bei jedem Problem sofort,  
wo er suchen muss — und wen er fragen kann.

```
┌─ 5 ── Distro-Installer ──────────────────────────────────────────────────┐
│   LinuxBeginnings/Debian-Hyprland                                        │
│   (Schwesterprojekte: Arch-, Fedora-, NixOS-, Ubuntu-Hyprland)           │
└──────────────────────────────▲───────────────────────────────────────────┘
┌─ 4 ── Dotfiles / „Rice" ─────┴───────────────────────────────────────────┐
│   LinuxBeginnings/Hyprland-Dots (KooL Dots) v2.3.25, Branch Debian-Dots  │
│   → ~/.config/{hypr,waybar,rofi,swaync,quickshell,wallust,kitty,…}       │
└──────────────────────────────▲───────────────────────────────────────────┘
┌─ 3 ── Desktop-Umgebung (3rd party, nicht von hyprwm) ────────────────────┐
│   Waybar · Rofi · swaync · AGS · Quickshell · awww · wallust · nwg-…     │
└──────────────────────────────▲───────────────────────────────────────────┘
┌─ 2 ── hypr*-Anwendungen (hyprwm) ────────────────────────────────────────┐
│   hyprlock · hypridle · hyprlauncher · hyprshutdown · hyprpicker · …     │
└──────────────────────────────▲───────────────────────────────────────────┘
┌─ 1 ── Compositor + Kernbibliotheken (hyprwm) ────────────────────────────┐
│   Hyprland · aquamarine · hyprutils · hyprlang · hyprgraphics · …        │
└──────────────────────────────────────────────────────────────────────────┘
```

Faustregel für Bugs: **Fenster verhält sich falsch** → Schicht 1/2 (hyprwm).  
**Bar/Menü/Farben kaputt** → Schicht 3/4 (Dots). **Baut nicht** → Schicht 5 (Installer).

### 2.1 Schicht 1 — Compositor und Kernbibliotheken

Alles von **hyprwm** (Vaxry & Co.), alles bei mir aus Quellen gebaut.  
Interna dazu: [Hyprland.md](./Hyprland.md).

| Projekt                 | Rolle                                                                                                   |
| ----------------------- | ------------------------------------------------------------------------------------------------------- |
| **Hyprland**            | der Compositor selbst                                                                                   |
| **aquamarine**          | Backend: DRM/KMS, libinput, Wayland-nested, Headless                                                    |
| **hyprutils**           | Fundament: Smart Pointer, Signals, Math, String, OS                                                     |
| **hyprgraphics**        | „graphics / resource related utilities used across the hypr* ecosystem" — Bild-Decoding, Text-Rendering |
| **hyprlang**            | Parser der klassischen `.conf`-Syntax                                                                   |
| **hyprcursor**          | Cursor-Theme-Format                                                                                     |
| **hyprwayland-scanner** | Wayland-XML → C++-Bindings                                                                              |
| **hyprland-protocols**  | Hyprland-eigene Wayland-Protokolle                                                                      |

### 2.2 Schicht 2 — die hypr*-Anwendungen

Eigenständige Programme, die Hyprland zu einem Desktop machen. Sie sind **optional** —  
man kann jedes durch ein Fremdprojekt ersetzen (statt `hyprlock` z. B. `swaylock`).

| Programm                        | Zweck                                                                 | bei mir                                                   |
| ------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------- |
| **hyprlock**                    | Lockscreen                                                            | aktiv (3 Auflösungs-Profile)                              |
| **hypridle**                    | Idle-Management, ruft den Locker                                      | aktiv, läuft                                              |
| **hyprpaper**                   | Wallpaper-Daemon                                                      | **nicht** installiert → `awww` statt dessen               |
| **hyprsunset**                  | Nachtlicht / Farbtemperatur                                           | aktiv (`SUPER N`)                                         |
| **hyprpicker**                  | Farbpipette                                                           | installiert                                               |
| **hyprshutdown**                | „graceful shutdown/logout utility, which prevents apps from crashing" | installiert                                               |
| **hyprlauncher**                | „multipurpose and versatile launcher / picker"                        | installiert — bei mir aber **Rofi** als Launcher gebunden |
| **hyprsysteminfo**              | GUI für Systeminfos/Diagnose ohne Terminal                            | installiert                                               |
| **hyprpwcenter**                | PipeWire-Control-Center (GUI)                                         | installiert                                               |
| **hyprpolkitagent**             | Polkit-Agent (Passwortdialoge)                                        | aktiv via `Polkit.sh`                                     |
| **xdg-desktop-portal-hyprland** | Portal: Screenshare, Filepicker                                       | aktiv als User-Unit                                       |
| **hyprpm**                      | Plugin-Manager des Compositors                                        | vorhanden                                                 |

**Der Unterbau dieser Apps** — Bibliotheken, die man nie direkt aufruft, die aber in  
`hypr-tags.env` auftauchen und deshalb erklärt gehören:

| Projekt                 | Was es ist                                                                                                                                                     |
| ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **hyprtoolkit**         | „A modern C++ Wayland-native GUI toolkit" — die neue GUI-Basis der hypr*-Apps (hyprsysteminfo, hyprpwcenter bauen darauf)                                      |
| **hyprland-guiutils**   | Dialoge/Fenster für den Compositor (ANR-Dialog, Permissions). Explizit „**successor to hyprland-qtutils**" — deshalb stehen in `hypr-tags.env` noch beide Tags |
| **hyprland-qt-support** | Qt6/QML-Style-Provider für die älteren Qt-basierten hypr*-Apps                                                                                                 |
| **hyprwire**            | „A fast and consistent wire protocol for IPC" — neues IPC-Fundament                                                                                            |
| **hyprtavern**          | „Let your apps meet and chat with each other" — Session-Bus für IPC-Discovery auf Basis von hyprwire                                                           |

> `hyprwire` und `hyprtavern` sind die jüngsten und am wenigsten stabilen Teile —  
> passend dazu sind sie die einzigen **ungepinnten** Einträge (`main` / `auto`) in  
> meiner `hypr-tags.env`.

### 2.3 Schicht 3 — der Desktop drumherum (nicht von hyprwm)

Hyprland bringt bewusst **keine** Bar, kein Menü, keine Benachrichtigungen mit. Das  
kommt alles aus dem breiteren Wayland-Ökosystem:

| Komponente                      | Herkunft                                        | Rolle bei mir                                                                                        |
| ------------------------------- | ----------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| **Waybar**                      | `Alexays/Waybar`                                | Statusbar, als systemd-User-Unit, aus Quellen gebaut                                                 |
| **Rofi** (wayland-Fork)         | `davatorium/rofi`                               | Launcher, Fenster-Switcher, alle Menü-Skripte                                                        |
| **swaync**                      | `ErikReider/SwayNotificationCenter`             | Notifications + Control-Center                                                                       |
| **AGS v1**                      | `Aylur/ags` (Fork `LinuxBeginnings/ags_v1.9.0`) | Desktop-Overview — läuft als `gjs`-Prozess                                                           |
| **Quickshell**                  | `git.outfoxxed.me/quickshell`                   | QtQuick-Shell, alternative Overview                                                                  |
| **awww**                        | `codeberg.org/LGFae/awww`                       | Wallpaper-Daemon, **umbenannter Nachfolger von `swww**` („An Answer to your Wayland Wallpaper Woes") |
| **wallust**                     | Rust                                            | erzeugt Farbpaletten aus dem Wallpaper → speist das ganze Theming                                    |
| **nwg-displays**                | `nwg-piotr`                                     | GUI für Monitor-/Workspace-Layout, schreibt `monitors.conf`                                          |
| **cliphist / wl-clipboard**     |                                                 | Clipboard-History                                                                                    |
| **kitty**, **yazi**, **thunar** |                                                 | Terminal, TUI-Dateimanager, GUI-Dateimanager                                                         |

Dass Waybar und Rofi hier **aus Quellen** gebaut werden statt aus APT, ist eine  
Entscheidung des Installers — im Log steht für Waybar explizit  
*„required for Hyprland Lua workflow"*.

### 2.4 Schicht 4 — die Dotfiles (KooL Dots)

Die eigentliche „Persönlichkeit" des Desktops: Configs, Themes, ~100 Shell-Skripte,  
Keybinds, Wallpaper. Bei mir **v2.3.25** aus `LinuxBeginnings/Hyprland-Dots`,  
Branch `Debian-Dots`, Commit `bca86bb`.

Dieses Projekt ist der Grund, warum mein `~/.config/hypr` so aussieht, wie es aussieht —  
die Zweiteilung `configs/` (Default, wird überschrieben) vs. `UserConfigs/` (meins,  
bleibt) ist eine Konvention der Dots, **nicht** von Hyprland. Details in Abschnitt 4.

Charakteristisch für diese Dots:

- **Skript-getrieben statt Config-getrieben.** Fast jeder Keybind ruft ein Shell-Skript  
in `scripts/` auf, nicht einen Hyprland-Dispatcher. Das macht sie flexibel und  
gleichzeitig zur häufigsten Fehlerquelle (siehe meine zwei Waybar-Bugfixes).
- **Wallust als Farb-Zentrale** — ein Wallpaper-Wechsel färbt Hyprland, Waybar, Rofi,  
Cava, Ghostty und Quickshell gleichzeitig um (Abschnitt 8).
- **Doppelte Config-Welt**: zu jeder `.conf` liegt bereits eine `.lua`-Variante bereit,  
damit man auf Hyprlands neues Lua-Format umsteigen kann (Abschnitt 4.2).

### 2.5 Schicht 5 — die Distro-Installer

Die Dots brauchen einen aktuellen Hyprland-Stack, den kaum eine Distro fertig  
mitbringt. Dafür gibt es je Distribution ein Installer-Repo derselben Gruppe:

`Arch-Hyprland` · **`Debian-Hyprland`** · `Fedora-Hyprland` · `NixOS-Hyprland` ·  
`Ubuntu-Hyprland`

Alle ziehen dieselben Dots aus Schicht 4 und unterscheiden sich nur darin, wie sie den  
Stack aus Schicht 1–3 auf die jeweilige Distro bekommen. Auf Debian heißt das:  
fast alles selbst kompilieren (Abschnitt 3).

### 2.6 Einordnung: Was ist eigentlich „ein Hyprland-Setup"?

KooL Dots sind **eine** von mehreren bekannten Sammlungen. Das Feld reicht von  
„fertige Distro-artige Erfahrung" bis „Baukasten für Selbstbauer" — nützlich zu wissen,  
falls ich später wechseln oder vergleichen will. Was davon zu einem passt, ist reine  
Geschmacksfrage; funktional bauen alle auf demselben Compositor auf.

Für mich heißt das konkret: **mein Setup ist zu ~95 % fremder Code.** Eigen sind nur  
die vier Änderungen aus Abschnitt 6. Alles andere kommt bei einem Update potenziell neu  
— entsprechend diszipliniert gehört Eigenes nach `UserConfigs/` und `UserScripts/`.

---

## 3. Das Installer-Repo `~/git/Debian-Hyprland`

Ein Fork der KooL-Skripte, zugeschnitten auf Debian 13+ (Trixie/Forky/SID).  
Es ist **kein Paket-Repo**, sondern ein Orchestrator, der die komplette  
Hyprland-Landschaft aus Git-Tags **selbst kompiliert**.

### 3.1 Aufbau

| Datei / Ordner               | Funktion                                                                                                                                                                                                                                             |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `install.sh` (60 KB)         | Interaktiver Orchestrator (whiptail oder `--tty`). Erzwingt Nicht-Root, repariert APT-Sources (`deb-src`, `non-free`, `non-free-firmware`), entfernt Distro-Hyprland-Pakete vor Source-Builds, lädt `hypr-tags.env`, ruft dann die Modul-Skripte auf |
| `hypr-tags.env`              | **Zentrale Versions-Pins** des gesamten Stacks. Wert `auto`/`latest` darf von den Refresh-Skripten überschrieben werden, feste Tags bleiben stehen                                                                                                   |
| `install-scripts/`           | Ein Skript pro Komponente (`hyprland.sh`, `aquamarine.sh`, `waybar.sh`, …). Alle sourcen `Global_functions.sh` (Logging, apt-Helper, `BUILD_ROOT`/`SRC_ROOT`, Spinner) und respektieren `DRY_RUN=1`                                                  |
| `update-hyprland.sh` (58 KB) | Rebuild/Update **nur** des Hyprland-Stacks, ohne die volle Installation                                                                                                                                                                              |
| `refresh-hypr-tags.sh`       | Holt aktuelle Release-Tags von GitHub in `hypr-tags.env` (mit `.bak-<TS>`)                                                                                                                                                                           |
| `dry-run-build.sh`           | Kompiliert alles ohne zu installieren, gibt PASS/FAIL je Modul aus                                                                                                                                                                                   |
| `preset.sh`                  | Antwortdatei für nicht-interaktive Läufe (`--preset preset.sh`)                                                                                                                                                                                      |
| `auto-install.sh`            | One-Liner-Bootstrap: klont das Repo nach `~/Debian-Hyprland` und startet `install.sh`                                                                                                                                                                |
| `uninstall.sh`               | Deinstallation                                                                                                                                                                                                                                       |
| `build/`                     | **Alle Quellbäume + Build-Artefakte** (bei mir 4.4 GB)                                                                                                                                                                                               |
| `Install-Logs/`              | Ein Log je Modul und Lauf (bei mir 127 Dateien)                                                                                                                                                                                                      |
| `debs/libinput-testing/`     | Vorgehaltene `.deb`s für libinput ≥ 1.29 (Hyprland-Anforderung)                                                                                                                                                                                      |
| `assets/`                    | Patches (`0001-fix-hyprland-compile-issue.patch`, `0002-start-hyprland-no-nixgl.patch`), gepackte Deps, Config-Seeds                                                                                                                                 |

### 3.2 Meine gepinnten Versionen (`hypr-tags.env`)

```
HYPRLAND_TAG=v0.56.2          AQUAMARINE_TAG=v0.14.0        HYPRUTILS_TAG=v0.14.0
HYPRLANG_TAG=v0.6.8           HYPRGRAPHICS_TAG=v0.5.1       HYPRCURSOR_TAG=v0.1.13
HYPRWAYLAND_SCANNER_TAG=v0.4.6  HYPRLAND_PROTOCOLS_TAG=v0.7.0  WAYLAND_PROTOCOLS_TAG=1.49
HYPRLOCK_TAG=v0.9.6           HYPRIDLE_TAG=v0.1.8           HYPRPICKER_TAG=v0.4.7
HYPRLAUNCHER_TAG=v0.1.6       HYPRSUNSET_TAG=v0.4.0         HYPRSHUTDOWN_TAG=v0.1.1
HYPRSYSTEMINFO_TAG=v0.2.0     HYPRPWCENTER_TAG=v0.1.2       HYPRTOOLKIT_TAG=v0.5.4
HYPRLAND_GUIUTILS_TAG=v0.2.2  HYPRLAND_QT_SUPPORT_TAG=v0.1.0  HYPRLAND_QTUTILS_TAG=v0.1.5
XDPH_TAG=v1.4.1               HYPRWIRE_TAG=main             HYPRTAVERN_TAG=auto
```

`HYPRWIRE_TAG=main` und `HYPRTAVERN_TAG=auto` sind **nicht gepinnt** — die beiden  
folgen dem Upstream und sind damit die wahrscheinlichsten Kandidaten, wenn nach einem  
Update plötzlich etwas nicht mehr baut.

### 3.3 Was bei meiner Installation passiert ist

Aus `Install-Logs/01-Hyprland-Install-Scripts-15-201213.log`:

```
Hyprland-Versionen erkannt:
  Debian-Paket (hyprland):  0.56.2+ds-1
  hypr-tags.env:            v0.56.2
  Upstream-Release:         v0.56.2
→ Defaulting to source build.
```

Obwohl Debian dasselbe 0.56.2 als Paket anbietet, hat das Skript den **Source-Build**  
gewählt (Default). Danach:

1. Bereits installierte Hyprland-`.deb`s gepurged (`qml6-module-org-hyprland-style`)
2. Alte Source-Artefakte aus `/usr/local` entfernt (Hyprland, hyprctl, hyprpm,
  start-hyprland, Session-Files, `hyprtoolkit.pc`)
3. Dependencies + Fonts (JetBrainsMono, VictorMono, FantasqueSansMono)
4. libinput-Check: `1.31.3-1 ≥ 1.29` ✔ (die mitgelieferten `.deb`s wurden nicht gebraucht)
5. Kompletter Hypr-Stack aus Quellen
6. Waybar aus Quellen — *„required for Hyprland Lua workflow"*
7. Yazi, GTK-Themes, Bluetooth, Thunar, AGS v1, Quickshell, Pokemon-Colorscripts, Dotfiles

**Nicht** installiert wurden (im Gegensatz zu `preset.sh`, das also nicht 1:1 verwendet  
wurde): **SDDM** und **SDDM-Theme** — daher läuft weiterhin GDM. NVIDIA und ROG sind  
korrekt aus (Intel-only Framework).

### 3.4 Installations-Layout: `/usr/local` vs. `/usr`

Alles selbst Gebaute landet in **`/usr/local/bin`** — damit kollidiert es nicht mit APT:

```
/usr/local/bin:  Hyprland  hyprctl  hyprpm  start-hyprland  hyprlock  hypridle
                 hyprpicker  hyprsunset  hyprlauncher  hyprshutdown  hyprsysteminfo
                 hyprpwcenter  hyprland-dialog  hyprland-welcome  hyprwire-scanner
                 waybar  rofi  ags  quickshell/qs  wallust*  pokemon-colorscripts
/usr/bin:        yazi  kitty  nwg-displays  swaync  awww  awww-daemon
~/.cargo/bin:    wallust   ← ACHTUNG: schattet ggf. /usr/local/bin/wallust
```

> **Merker:** `wallust` existiert zweimal (Cargo-Install + `/usr/local/bin`). Welcher  
> greift, hängt von der `PATH`-Reihenfolge ab — bei mir gewinnt `~/.cargo/bin`.

`awww` / `awww-daemon` ist der bei KooL verwendete **swww-Nachfolger** für Wallpaper  
(kein `swww` installiert). `WallpaperCmd.sh` erkennt automatisch, welcher da ist.

---

## 4. Config-Architektur der KooL Dots

### 4.1 Einstiegspunkt und Source-Kette

Hyprland lädt `~/.config/hypr/hyprland.conf`. Die Datei enthält fast keine Settings,  
sondern nur die **Include-Reihenfolge** — und das Muster ist überall gleich:  
**erst der Default aus `configs/`, dann die Überschreibung aus `UserConfigs/`.**

```
~/.config/hypr/hyprland.conf
├── exec-once  initial-boot.sh          (einmalig, danach .initial_startup_done)
├── configs/Keybinds.conf               ← Default-Keybinds
├── configs/Startup_Apps.conf           → UserConfigs/Startup_Apps.conf
├── configs/ENVariables.conf            → UserConfigs/ENVariables.conf
├── configs/Laptops.conf                → UserConfigs/Laptops.conf, LaptopDisplay.conf
├── configs/WindowRules.conf            → UserConfigs/WindowRules.conf
├── configs/LayerRules.conf             → UserConfigs/LayerRules.conf
├── configs/SystemSettings.conf         ← die eigentlichen Hyprland-Settings
├── UserConfigs/UserDecorations.conf    ← Rahmen, Blur, Schatten (sourced wallust!)
├── UserConfigs/UserAnimations.conf
├── UserConfigs/UserKeybinds.conf       ← eigene Keybinds + $mainMod-Definition
├── UserConfigs/UserSettings.conf       ← eigene Hyprland-Settings (bei mir leer)
├── UserConfigs/01-UserDefaults.conf    ← $term, $files, $EDITOR, Suchmaschine
├── monitors.conf                       ← von nwg-displays überschreibbar
└── workspaces.conf                     ← von nwg-displays überschreibbar
```

**Die Update-Regel:** `configs/` und `scripts/` werden bei einem Dots-Update  
**überschrieben**, `UserConfigs/` und `UserScripts/` **bleiben**. Alles Eigene gehört  
deshalb nach `UserConfigs/` bzw. `UserScripts/`.

### 4.2 Legacy-Config vs. Lua — Status bei mir

Hyprland 0.56.x unterstützt beide Formate. Im Log steht explizit:

```
[cfg] Regular config at /home/tom/.config/hypr/hyprland.conf
[cfg] Lua config not found, using legacy config at /home/tom/.config/hypr/hyprland.conf
```

Die Lua-Variante liegt komplett vorbereitet daneben, ist aber **abgeschaltet**:

| Datei                                                           | Rolle                                                                                          |
| --------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `hyprland.lua.disable`                                          | Lua-Entrypoint — durch die Endung inaktiv. Umbenennen zu `hyprland.lua` aktiviert den Lua-Pfad |
| `lua/`, `configs/system_keybinds.lua`, `UserConfigs/user_*.lua` | Lua-Pendants zu jeder `.conf`                                                                  |
| `hl.meta.lua` (47 KB)                                           | LuaLS-Stubs für Autovervollständigung der `hl.*`-API                                           |
| `.luarc.json`                                                   | Bindet die Stubs ein, deklariert `hl` als Global                                               |
| `animations/*.lua`, `Monitor_Profiles/*.lua`                    | Lua-Varianten der Presets                                                                      |

Zum Umschalten müssen *beide* Seiten stimmen — der Lua-Entrypoint lädt  
`user_defaults`, `user_overrides`, `monitors`, `workspaces` aus `lua/`, nicht die  
`.conf`-Kette. Details zur `hl.*`-API stehen in [Hyprland.md](./Hyprland.md#5-config-system-lua).

### 4.3 Die zentralen Settings (`configs/SystemSettings.conf`)

Auszug dessen, was mein Verhalten prägt:

```ini
general  { layout = dwindle, resize_on_border = true }
input    { kb_layout = eu, follow_mouse = 1, numlock_by_default = true, repeat_rate = 50
           touchpad { natural_scroll = true, disable_while_typing = true, tap-to-click = true } }
master   { orientation = left, mfact = 0.55, new_status = slave }
scrolling{ column_width = 0.80, direction = right, follow_focus = true }
misc     { vrr = 0, enable_swallow = off, enable_anr_dialog = true, anr_missed_pings = 15
           allow_session_lock_restore = true }
xwayland { force_zero_scaling = true }
cursor   { enable_hyprcursor = true, warp_on_change_workspace = 2, no_warps = true }
gestures { gesture = 3, horizontal, workspace ; gesture = 4, up → OverviewToggle.sh }
```

Bemerkenswert: `anr_missed_pings = 15` (Default 1 ist zu aggressiv),  
`vrr = 0` bewusst aus (sonst MPV-Blackscreen), `enable_swallow = off`.

### 4.4 Optik (`UserConfigs/UserDecorations.conf`)

Sourced als erste Zeile `~/.config/hypr/wallust/wallust-hyprland.conf` und benutzt danach  
nur noch `$color0`…`$color15` — deshalb ändert ein Wallpaper-Wechsel automatisch die  
Fensterrahmen:

```ini
general    { border_size = 1, gaps_in = 4, gaps_out = 6
             col.active_border = $color12, col.inactive_border = $color10 }
decoration { rounding = 10, inactive_opacity = 0.9, dim_inactive = true, dim_strength = 0.1
             blur { size = 6, passes = 3, xray = true, special = true } }
```

---

## 5. Die vier Workspace-Layouts

Hyprland bringt vier **Tiling-Algorithmen** mit. Entscheidend und leicht zu übersehen:  
**das Layout gilt pro Workspace, nicht global.** `general:layout = dwindle` ist nur der  
Default für neue Workspaces; jeder Workspace kann davon abweichen und behält seine  
Einstellung.

Aktueller Stand bei mir (`hyprctl -j workspaces | jq -r '.[] | "\(.id) \(.tiledLayout)"'`):

```
WS 1    dwindle     WS 3    master      WS -98  dwindle   (Scratchpad)
WS 2    dwindle     WS 4    dwindle
```

Workspace 3 steht per Regel in `workspaces.conf` auf `master` — genau darauf baut mein  
`AutostartLayout.sh` auf (Abschnitt 6.1).

**Umschalten:**

| Aktion                  | Taste / Befehl                                               |
| ----------------------- | ------------------------------------------------------------ |
| direkt wählen           | `SUPER ALT 1/2/3/4` → dwindle / master / scrolling / monocle |
| durchtoggeln            | `SUPER ALT L`                                                |
| dauerhaft festschreiben | `workspace = N, layout:master` in `workspaces.conf`          |
| Zustand abfragen        | `hyprctl -j activeworkspace                                  |

Hinter den Tasten steckt `scripts/ChangeLayout.sh`. Das Skript wechselt nicht nur, es  
ruft anschließend `PersistWorkspaceLayout.sh` auf, das die passende  
`workspace = …, layout:…`-Zeile **in `workspaces.conf` schreibt** — der Wechsel  
überlebt also einen Neustart. Gut zu wissen, denn dadurch verändert sich eine  
Config-Datei, ohne dass man je einen Editor angefasst hat.

### 5.1 dwindle — binäre Teilung (mein Default)

Jedes neue Fenster halbiert das Fenster, auf dem es landet; das Ergebnis ist ein  
Binärbaum. Klassisches „BSPWM-artiges" Verhalten und der Grund, warum die Aufteilung so  
stark davon abhängt, *wo* ein Fenster geöffnet wird.

Meine Einstellungen (`configs/SystemSettings.conf`):

```ini
dwindle {
  preserve_split        = true   # Split-Richtung bleibt beim Schließen erhalten
  smart_resizing        = true   # Resize-Richtung folgt der Mausposition im Fenster
  use_active_for_splits = true   # aktives Fenster statt Mausposition als Split-Ziel
  smart_split           = false
  default_split_ratio   = 1.0    # 1.0 = 50/50
  split_bias            = 0
  special_scale_factor  = 0.8
}
```

**`layoutmsg`-Befehle:** `togglesplit`, `swapsplit`, `rotatesplit`, `movetoroot`,  
`preselect`, `splitratio <delta>` (auch `splitratio exact <wert>`).

Bei mir gebunden: `SUPER SHIFT I` (togglesplit), `SUPER P` (pseudo),  
`SUPER M` (`splitratio 0.3`).

> **Die Delta-Falle:** `layoutmsg splitratio` erwartet ein **Delta**, keinen Zielwert —  
> Basis ist `default_split_ratio = 1.0`. Deshalb stehen in meinem `AutostartLayout.sh`  
> krumme Werte wie `+0.26` und `-0.19` statt „63 %" und „40 %".

> **Deprecation voraus:** `dwindle:special_scale_factor` wurde upstream am 2026-08-11  
> als veraltet markiert (Hinweis: *„Use workspace rules to achieve the same effect"*).  
> Der Commit liegt **nach** meinem v0.56.2-Build, daher warnt meine Instanz noch nicht —  
> beim nächsten `update-hyprland.sh --install` taucht die Meldung auf. Betrifft in  
> meiner Config sowohl `dwindle:` als auch `master:special_scale_factor`.

### 5.2 master — ein großes Fenster, Rest daneben

Ein (oder mehrere) Master-Fenster nehmen den Hauptbereich ein, alle weiteren stapeln  
sich im Slave-Bereich. Gut für „ein Hauptfenster + Hilfsfenster".

```ini
master {
  new_status                    = slave   # neue Fenster werden Slave, nicht Master
  new_on_top                    = false
  orientation                   = left    # Master-Bereich links
  mfact                         = 0.55    # Master nimmt 55 % der Breite
  slave_count_for_center_master = 2
  center_master_fallback        = left
  smart_resizing                = true
  drop_at_cursor                = true
}
```

**`layoutmsg`-Befehle:** `addmaster`, `removemaster`, `swapwithmaster`, `focusmaster`,  
`cyclenext`/`cycleprev`, `swapnext`/`swapprev`, `rollnext`/`rollprev`,  
`orientation <left|right|top|bottom|center>` bzw. `orientationnext`/`-prev`/`-cycle`,  
`mfact <delta>` **und `mfact exact <wert>**`.

Bei mir gebunden: `SUPER I` (addmaster), `SUPER CTRL D` (removemaster),  
`SUPER CTRL Return` (swapwithmaster).

> Anders als dwindle kennt master ein **`exact`** — deshalb setzt mein Startskript auf  
> Workspace 3 die Breite direkt mit `layoutmsg mfact exact 0.662`, ohne Deltas und ohne  
> Mausposition. Genau dafür steht WS3 auf `layout:master`.

### 5.3 scrolling — endloses horizontales Band

Fenster liegen in Spalten auf einem Band, das seitlich weiterscrollt, statt sich immer  
weiter zu teilen. Statt Fenster zu verkleinern, verschiebt man den sichtbaren  
Ausschnitt. Bekannt aus PaperWM / Niri.

```ini
scrolling {
  column_width             = 0.80   # eine Spalte nimmt 80 % der Breite
  fullscreen_on_one_column = true
  direction                = right  # Band läuft horizontal
  follow_focus             = true
}
```

Weitere verfügbare Optionen (in meiner Config nicht gesetzt):  
`explicit_column_widths`, `focus_fit_method`, `follow_min_visible`, `wrap_focus`,  
`wrap_swapcol`.

**`layoutmsg`-Befehle:** `move +col`/`-col`, `swapcol l`/`r`, `focus next`/`prev`,  
`colresize`, `promote`, `expand`, `consume`/`expel` (`consume_or_expel`),  
`fit` (`active`, `visible`, `all`, `toend`, `tobeg`), `center`,  
`direction <up|down|left|right>`.

Bei mir gebunden: `SUPER SHIFT ,`/`.` (Spalte nach links/rechts),  
`SUPER ALT ,`/`.` (Spalten tauschen), `SUPER R` (Spaltenbreite durchschalten,  
`ScrollCycleColumnWidth.sh`), `SUPER ALT S` (Richtung V/H umschalten),  
`SUPER ALT H`/`V` (fest auf horizontal bzw. vertikal).

### 5.4 monocle — eins nach dem anderen

Alle Fenster bekommen die volle Arbeitsfläche und liegen übereinander; sichtbar ist  
immer nur das fokussierte. Effektiv ein Vollbild-Stapel — auf einem 13"-Laptop  
durchaus praktisch.

`monocle {}` steht in meiner Config **leer** da, und das ist korrekt: Hyprland kennt  
keine `monocle:*`-Config-Optionen.

**`layoutmsg`-Befehle:** nur `cyclenext` und `cycleprev`.

### 5.5 Warum `SUPER J`/`K` ein Skript aufrufen

Die vier Algorithmen verstehen **unterschiedliche** `layoutmsg`-Befehle: master kennt  
`cyclenext`, dwindle nicht; scrolling arbeitet mit Spalten statt mit Fenstern. Ein  
fester Keybind würde also je nach Layout ins Leere laufen.

Deshalb hängen `SUPER J`/`SUPER K` nicht direkt an einem Dispatcher, sondern an  
`scripts/LayoutKeybindDispatch.sh cycle-next|cycle-prev`. Das Skript liest erst  
`hyprctl -j activeworkspace | jq .tiledLayout` und schickt dann den Befehl, der zum  
aktuellen Layout passt. Dieselbe Layout-Erkennung nutzen `ChangeLayout.sh`,  
`ScrollCycleColumnWidth.sh` und `KeybindsLayoutInit.sh`.

Das ist die Layout-Variante des Musters aus Abschnitt 2.4: **skript-getrieben statt**  
**config-getrieben** — flexibel, aber eine Abstraktionsebene mehr, die man bei Fehlern  
mitprüfen muss.

---

## 6. Meine eigenen Änderungen gegenüber den Original-Dots

Ermittelt per Diff gegen `~/git/Debian-Hyprland/build/src/Hyprland-Dots-Debian/config/hypr`  
(Dots-Commit `bca86bb`). Das ist die vollständige Liste — alles andere ist Original.

**Updatefest** — liegt in `UserConfigs/` bzw. `UserScripts/`, überlebt `KooLsDotsUpdate.sh`:

| Datei                            | Änderung                                                      | Warum                              |
| -------------------------------- | ------------------------------------------------------------- | ---------------------------------- |
| `UserConfigs/UserSettings.conf`  | `input { kb_layout = eu }`                                    | EurKEY (US) statt deutsches Layout |
| `UserConfigs/UserKeybinds.conf`  | `unbind` + Neubelegung von 4 doppelt vergebenen Kombinationen | siehe 6.3                          |
| `UserConfigs/Startup_Apps.conf`  | ruft **`UserScripts/AutostartLayout.sh`** auf                 | eigenes Startlayout                |
| `UserScripts/AutostartLayout.sh` | **neu** (eigenes Skript)                                      | siehe 6.1                          |
| `workspaces.conf`                | `workspace = 3, monitor:eDP-1, layout:master` (+ WS1 dwindle) | WS3 fest auf Master-Layout         |

**Nicht updatefest** — steckt in Dots-Dateien, wird bei jedem Dots-Update überschrieben:

| Datei                         | Änderung                                                          | gesichert als             |
| ----------------------------- | ----------------------------------------------------------------- | ------------------------- |
| `configs/Startup_Apps.conf`   | `exec-once = qs` → **`qs -c overview`**                           | Patch im dotfiles-Repo    |
| `scripts/DarkLight.sh`        | Waybar-Style-Regex erweitert + waybar aus der Kill-Liste entfernt | Fork-Branch, siehe 6.2    |
| `scripts/Refresh.sh`          | Waybar-Neustart als **transiente systemd-Unit**                   | Fork-Branch, siehe 6.2    |
| `scripts/ToggleWaybarTime.sh` | schaltet **alle** Clock-Module um (inkl. `ModulesVertical`), Glyphen als Codepoint | Fork-Branch, siehe 6.2 |

**Generiert, kein Handwerk** (gehört in keine Sicherung): `wallust/wallust-hyprland.conf`,
`wallpaper_effects/.wallpaper_base_eDP-1`, `waybar/Modules` (Laufzeit-Zustand des
12h/24h-Umschalters), `monitors.conf` (schreibt nwg-displays) sowie die Wallust-Farbdateien
von waybar, rofi, cava, kitty und quickshell.

> `kb_layout` stand ursprünglich in `configs/SystemSettings.conf` und wurde deshalb bei
> jedem Dots-Update auf `de` zurückgesetzt. Seit 2026-08-16 steht es in
> `UserConfigs/UserSettings.conf`; `SystemSettings.conf` ist damit wieder byte-identisch
> mit Upstream. Wie das gesichert ist: Abschnitt 10.5.

### 6.1 `AutostartLayout.sh` — mein Startlayout

Baut nach dem Login deterministisch drei Workspaces auf:

| WS  | Layout     | Fenster                                                      |
| --- | ---------- | ------------------------------------------------------------ |
| 1   | dwindle    | Chrome links (~63 %), zwei kitty rechts (oben ~46 %)         |
| 2   | dwindle    | TickTick links (~40 %), Logseq rechts (beide Flatpak)        |
| 3   | **master** | VS Code (`knowledge.wiki`) links (mfact 0.662), kitty rechts |

Die Mechanik ist der interessante Teil:

- `wait_for <class> <count>` pollt `hyprctl clients -j | jq` bis das Fenster wirklich da  
ist — kein blindes `sleep`.
- dwindle splittet **an der Mauszeigerposition**, deshalb wird vor jedem Start  
`hyprctl dispatch movecursor` gesetzt.
- `layoutmsg splitratio` kennt nur **Deltas** (Basis `default_split_ratio = 1.0`),  
daher die krummen `+0.26` / `-0.19` / `-0.08`.
- Bei master geht es einfacher: `layoutmsg mfact exact 0.662` — absoluter Wert,  
Mausposition egal. Genau dafür steht WS3 in `workspaces.conf` auf `layout:master`.

### 6.2 Die Waybar-Bugfixes

Alle drei liegen als Branches in meinem Fork
[tomirgang/Hyprland-Dots](https://github.com/tomirgang/Hyprland-Dots) — dort und nicht im
dotfiles-Repo, weil sie upstream gehören:

| Branch                    | Inhalt                                    |
| ------------------------- | ----------------------------------------- |
| `fix/waybar-restart-cgroup` | `Refresh.sh` + `DarkLight.sh`           |
| `fix/waybar-clock-toggle`   | `ToggleWaybarTime.sh`                   |

`ToggleWaybarTime.sh` erwischte nur `waybar/Modules`, nicht `ModulesVertical` — beim
vertikalen Layout blieb die Uhr also im 12h-Format hängen. Die Fassung im Branch fasst alle
Clock-Module an und schreibt die Nerd-Font-Glyphen als Codepoint (`$''`) statt als
literales Zeichen, damit ein optisch identisches Glyph aus einem anderen Private-Use-Bereich
die Patterns nicht unbemerkt ins Leere laufen lässt.

Die anderen beiden lösen dasselbe Grundproblem: **Skripte, die aus einem Waybar-Modul heraus**  
**gestartet werden, laufen in der cgroup von `waybar.service`.** Killt so ein Skript  
waybar, reißt systemd die ganze Unit ab — inklusive des Skripts selbst. Der Neustart  
kam damit nie an, die Bar blieb weg.

- `DarkLight.sh`: `waybar` aus der `killall`-Schleife entfernt (nur noch  
`rofi swaync ags swaybg`) und der Style-Regex akzeptiert jetzt beide  
Namensschemata — `[Light]Foo.css` (alt) und `Light-Foo.css` (aktuell).
- `Refresh.sh`: startet waybar als **transiente systemd-Unit** neu, damit der Neustart  
außerhalb der sterbenden cgroup passiert. Zusätzlich prüft es die Unit-Existenz jetzt  
über `LoadState` statt `is-enabled` — die Unit wird von `WaybarStartup.sh` on demand  
gestartet und bleibt `disabled`, `is-enabled` lieferte also ein falsches Negativ.

### 6.3 Aufgelöste Doppelbelegungen (`UserKeybinds.conf`)

Hyprland führt bei mehrfach belegten Kombinationen **alle** passenden Binds aus — die Dots  
hatten vier Kombis versehentlich doppelt vergeben (`SUPER ALT V` öffnete die  
Clipboard-History *und* stellte das Scrolling-Layout auf vertikal). Aufgelöst per  
`unbind` + Neubelegung in `UserConfigs/UserKeybinds.conf`, also updatefest:

| Taste             | behält              | verschoben nach        |
| ----------------- | ------------------- | ---------------------- |
| `SUPER Tab`       | Workspace `m+1`     | `SUPER CTRL Tab`       |
| `SUPER SHIFT Tab` | Workspace `m-1`     | `SUPER CTRL SHIFT Tab` |
| `SUPER ALT V`     | Clipboard-Manager   | `SUPER ALT J`          |
| `SUPER CTRL K`    | Kitty-Theme-Auswahl | `SUPER CTRL J`         |

Details, Fallstricke (`unbind` ist case-sensitiv, Reihenfolge zählt) und die  
Gegenprobe: [HyprlandShortcuts.md §2.13](./HyprlandShortcuts.md#213-doppelbelegungen-der-dots--aufgelöst).

---

## 7. Laufzeit-Komponenten

### 7.1 Was beim Hyprland-Start hochkommt

Aus `configs/Startup_Apps.conf`:

| Komponente                                  | Zweck                                                                      |
| ------------------------------------------- | -------------------------------------------------------------------------- |
| `WallpaperDaemon.sh`                        | startet `awww-daemon`, setzt Wallpaper je Monitor                          |
| `Polkit.sh`                                 | hyprpolkitagent                                                            |
| `PortalHyprland.sh`                         | xdg-desktop-portal-hyprland korrekt registrieren                           |
| `WaybarStartup.sh`                          | Statusbar (systemd user unit)                                              |
| `swaync`                                    | Notification-Center                                                        |
| `nm-applet`, `blueman-applet`               | Netzwerk / Bluetooth                                                       |
| `hypridle`                                  | Idle-Management                                                            |
| `ags` + `qs -c overview`                    | Desktop-Overview — beide konfiguriert, real läuft nur AGS (Abschnitt 11.5) |
| `Dropterminal.sh --startup kitty`           | Dropdown-Terminal vorwärmen                                                |
| `wl-paste … cliphist store` (Text + Bild)   | Clipboard-History                                                          |
| `Hyprsunset.sh init`                        | Nachtlicht                                                                 |
| `LuaAutoReload.sh`, `KeybindsLayoutInit.sh` | Config-Reload, Layout-abhängige Keybinds                                   |
| `ApplyThemeMode.sh`                         | Dark/Light anwenden                                                        |
| `hyprctl setcursor Bibata-Modern-Ice 24`    | Cursor-Theme                                                               |

### 7.2 systemd-User-Units

```
waybar.service                       active    (ExecStart=/usr/local/bin/waybar)
xdg-desktop-portal.service           active
xdg-desktop-portal-hyprland.service  active
xdg-desktop-portal-gtk.service       active
flatpak-portal / xdg-document-portal active
swaync.service                       ✗ failed (start-limit-hit)
```

### 7.3 Idle & Lock (`hypridle.conf`)

| Zeit         | Aktion                                 |
| ------------ | -------------------------------------- |
| 9 min        | `notify-send "You are idle!"`          |
| 10 min       | `loginctl lock-session` → **hyprlock** |
| 12 min       | `hyprctl dispatch dpms off`            |
| vor Suspend  | `loginctl lock-session`                |
| nach Suspend | `hyprctl dispatch dpms on`             |

`hyprlock.conf` existiert in drei Varianten (Default, `-1080p`, `-2k`) — bei  
2256x1504 greift die Default-Variante. `misc:allow_session_lock_restore = true`  
verhindert den Lockscreen-Crash beim Resume.

---

## 8. Theming-Pipeline

Ein einziger Wallpaper-Wechsel färbt das ganze System um:

```
Wallpaper (~/Pictures/wallpapers)
      │  WallpaperSelect.sh / WallpaperRandom.sh / WallpaperAutoChange.sh
      ▼
   awww-daemon  ──setzt Hintergrund──▶  eDP-1
      │
      ▼
   wallust  (extrahiert 16 Farben, ~/.config/wallust/wallust.toml)
      │
      ├─▶ ~/.config/hypr/wallust/wallust-hyprland.conf   → Rahmen, Schatten, Gruppen
      ├─▶ ~/.config/waybar/wallust/colors-waybar.css     → Statusbar
      ├─▶ ~/.config/rofi/wallust/colors-rofi.rasi        → Launcher
      ├─▶ ~/.config/cava/config                          → Audio-Visualizer
      ├─▶ ~/.config/ghostty/wallust.conf                 → Terminal
      └─▶ ~/.config/quickshell/qml_color.json            → Overview-Shell
```

Kitty und swaync sind in `wallust.toml` **auskommentiert** — die färben sich also  
nicht automatisch mit. Kitty-Themes laufen stattdessen über `SUPER CTRL K`  
(`Kitty_themes.sh`).

Waybar-Auswahl bei mir (Symlinks, gesetzt von `WaybarStyles.sh` / `WaybarLayout.sh`):

```
~/.config/waybar/config    -> configs/TOP-Default-Laptop
~/.config/waybar/style.css -> style/Dark-Latte-Wallust-combined.css
```

---

## 9. Keybinds — Kurzreferenz

`$mainMod = SUPER`. Vollständige Liste jederzeit mit **`SUPER H`** (KeyHints) oder  
**`SUPER SHIFT K`** (durchsuchbar), oder `hyprctl binds`.

> Die vollständige Referenz — alle Hyprland-Binds plus die Shortcuts von kitty, rofi,  
> yazi, thunar, swaync, wlogout und zsh — steht in  
> [HyprlandShortcuts.md](./HyprlandShortcuts.md).

**Basics**

| Taste                                           | Aktion                                      |
| ----------------------------------------------- | ------------------------------------------- |
| `SUPER Return` / `SUPER SHIFT Return`           | Terminal / Dropdown-Terminal                |
| `SUPER D` / `SUPER S` / `SUPER CTRL S`          | App-Launcher / Websuche / Fenster-Switcher  |
| `SUPER E` / `SUPER C`                           | Dateimanager / SSH-Menü                     |
| `SUPER Q` / `SUPER SHIFT Q`                     | Fenster schließen / Prozess killen          |
| `SUPER A`                                       | Desktop-Overview (Quickshell, Fallback AGS) |
| `CTRL ALT L` / `CTRL ALT P` / `CTRL ALT Delete` | Lock / Powermenu / Hyprland beenden         |
| `ALT Tab`                                       | nächstes Fenster + nach vorn                |

**Fenster & Layout** (was die Layouts jeweils tun: Abschnitt 5)

| Taste                             | Aktion                                            |
| --------------------------------- | ------------------------------------------------- |
| `SUPER F` / `SUPER SHIFT F`       | Maximieren / Vollbild                             |
| `SUPER SPACE` / `SUPER ALT SPACE` | Fenster floaten / alle floaten                    |
| `SUPER ALT 1..4`                  | Layout **dwindle / master / scrolling / monocle** |
| `SUPER ALT L`                     | Layout durchtoggeln                               |
| `SUPER J` / `SUPER K`             | Fenster durchblättern (layout-aware)              |
| `SUPER I` / `SUPER CTRL D`        | Master hinzufügen / entfernen                     |
| `SUPER CTRL Return`               | mit Master tauschen                               |
| `SUPER SHIFT I` / `SUPER P`       | Split toggeln / Pseudo (dwindle)                  |
| `SUPER SHIFT , / .`               | Spalte nach links / rechts (scrolling)            |
| `SUPER R`                         | Spaltenbreite durchschalten (scrolling)           |
| `SUPER ALT S`                     | Scrolling-Richtung V/H                            |

**System & Optik**

| Taste                                               | Aktion                                         |
| --------------------------------------------------- | ---------------------------------------------- |
| `SUPER W` / `SUPER SHIFT W` / `CTRL ALT W`          | Wallpaper wählen / Effekte / zufällig          |
| `SUPER T`                                           | Globaler Theme-Switcher (Wallust)              |
| `SUPER N`                                           | Nachtlicht (hyprsunset)                        |
| `SUPER ALT O` / `SUPER CTRL O`                      | Blur / Fenster-Opazität                        |
| `SUPER CTRL B` / `SUPER ALT B` / `SUPER CTRL ALT B` | Waybar Style / Layout / an-aus                 |
| `ALT SHIFT S`                                       | Screenshot (Region) → `~/Pictures/Screenshots` |
| `SUPER ALT V`                                       | Clipboard-History                              |
| `SUPER SHIFT N` / `SUPER SHIFT E`                   | Notification-Panel / Quick Settings            |
| `SUPER ALT R`                                       | Bar + Menüs neu laden                          |
| `ALT_L SHIFT_L`                                     | Tastaturlayout global umschalten               |

**Gesten (Touchpad)**

| Geste                | Aktion                |
| -------------------- | --------------------- |
| 3 Finger horizontal  | Workspace wechseln    |
| 3 Finger hoch/runter | Cursor-Zoom rein/raus |
| 4 Finger hoch        | Desktop-Overview      |
| 4 Finger runter      | Fenster floaten       |

---

## 10. Wartung

### 10.1 Nur den Hyprland-Stack aktualisieren

```bash
cd ~/git/Debian-Hyprland

./update-hyprland.sh --show-versions                   # Debian / lokal / Upstream vergleichen
./update-hyprland.sh --dry-run --with-deps             # Kompiliertest, nichts installieren
./update-hyprland.sh --fetch-latest --dry-run          # Tags aktualisieren, dann testen
./update-hyprland.sh --install --with-deps             # bauen + installieren
./update-hyprland.sh --only hyprland,hyprutils --install
./update-hyprland.sh --set HYPRLAND=v0.56.3 --dry-run  # einzelnen Tag setzen
./update-hyprland.sh --restore --dry-run               # letztes Tag-Backup zurückholen
```

**Immer erst `--dry-run`.** `hypr-tags.env` wird bei jeder Tag-Änderung automatisch als  
`hypr-tags.env.bak-YYYYMMDD-HHMMSS` gesichert.

### 10.2 Nach einem Debian-Release-Upgrade

> Ich bin bereits auf **forky/sid**. Bei jedem weiteren Sprung (oder nach größeren  
> Toolchain-Updates in SID) gilt: **Hyprland neu bauen**, sonst startet es nicht mehr  
> und wirft einen zurück zum Login-Manager.

```bash
cd ~/git/Debian-Hyprland
./update-hyprland.sh --install --with-deps
sudo reboot
```

### 10.3 Dotfiles aktualisieren

`~/.config/hypr/scripts/KooLsDotsUpdate.sh` — überschreibt `configs/` und `scripts/`.  
Danach `~/git/dotfiles/install.sh` laufen lassen, das holt die überschriebenen Zeilen  
zurück (Abschnitt 10.5); die Waybar-Fixes kommen aus dem Fork (6.2). Alles in  
`UserConfigs/` und `UserScripts/` bleibt ohnehin unangetastet.

Backups werden ohnehin automatisch angelegt, bei mir liegen schon:  
`~/.config/hypr-back-up_0815_1959`, `~/.config/hypr-back-up_0815_2028` und ein Dutzend  
`*-backup-back-up_0815_2028` für waybar, rofi, kitty, ags, quickshell, swaync usw.

### 10.4 Plattenplatz

`~/git/Debian-Hyprland` belegt **4.5 GB**, davon `build/` 4.4 GB  
(Quickshell allein 3.0 GB, `build/src` 1.0 GB, Hyprland 253 MB).

Der Baum ist nur für Rebuilds nötig — beim nächsten `--install` wird er ohnehin neu  
befüllt. Löschen ist also unkritisch, kostet aber Compile-Zeit. Die `Install-Logs/`  
(127 Dateien) sind dagegen klein und beim Debuggen Gold wert.

---

### 10.5 Sicherung des eigenen Anteils

Privates Repo **[tomirgang/dotfiles](https://github.com/tomirgang/dotfiles)**, lokal unter
`~/git/dotfiles`. Es spiegelt bewusst **nicht** die Dots — die zieht eine Neuinstallation
ohnehin frisch — sondern nur die Tabellen aus Abschnitt 6:

```
hypr/        eigene Dateien aus UserConfigs/ und UserScripts/
patches/     Änderungen innerhalb von Dots-Dateien (als .patch)
waybar/      gewählte Bar-Variante (Ziele der beiden Symlinks)
home/        .zshrc, .gitconfig, .ssh/config
```

```bash
cd ~/git/dotfiles
./sync.sh                  # System -> Repo, erzeugt die Patches neu
./sync.sh --check          # nur prüfen (Exit 1, wenn das Repo hinterherhinkt)
./install.sh --dry-run     # Repo -> System, erst zeigen
./install.sh               # anwenden; ersetzte Dateien landen in ~/.config/dotfiles-backup-<TS>
```

`sync.sh` diffft gegen die unveränderte Referenzkopie in
`~/git/Debian-Hyprland/build/src/Hyprland-Dots-Debian/config/hypr`. Deckt sich eine Datei
wieder mit Upstream, verschwindet ihr Patch von selbst. `install.sh` ist idempotent
(`patch --forward`), zweimal laufen lassen schadet also nicht.

**Nach jedem `KooLsDotsUpdate.sh`** genügt damit `./install.sh`, um die überschriebenen
Zeilen zurückzuholen. Die drei Waybar-Bugfixes kommen separat aus dem Fork (Abschnitt 6.2).
Die vollständige Reihenfolge für eine Neuinstallation steht in der README des Repos.

## 11. Auffälligkeiten in meinem Setup

Nichts davon ist kaputt, aber alles davon ist gut zu wissen:

1. **`swaync.service` ist `failed` (start-limit-hit) — swaync läuft trotzdem.**
  Ursache: die User-Unit ist `enabled` **und** `Startup_Apps.conf` startet swaync per  
   `exec-once`. Der exec-once-Prozess ist zuerst da, die Unit scheitert danach fünfmal  
   am belegten D-Bus-Namen und gibt auf. Funktional folgenlos, aber der rote Eintrag in  
   `systemctl --user` verschleiert echte Fehler. Fix: entweder  
   `systemctl --user disable --now swaync.service` oder das `exec-once = swaync`  
   entfernen — **nicht beides behalten**.
2. **`monitors.conf` enthält `monitor = Virtual-1, 1920x1080@60,auto,1`.**
  Ein VM-Default aus den Dots. `Virtual-1` existiert auf dem Framework nicht, die Regel  
   läuft ins Leere; aktiv ist die generische `monitor=,preferred,auto,1`. Harmlos, aber  
   wenn ich je einen echten externen Monitor konfiguriere, lieber über `nwg-displays`  
   gehen (schreibt `monitors.conf` + `workspaces.conf` neu — **meine**  
  ** `workspace = 3, …, layout:master`-Zeile geht dabei verloren**).
3. **GDM statt SDDM**, obwohl `preset.sh` `sddm="ON"` sagt. Der reale Lauf hat SDDM
  ausgelassen. Kein Problem — GDM startet die Session aus  
   `/usr/local/share/wayland-sessions/hyprland.desktop` sauber. Nur nicht wundern, dass  
   `sddm_theme.sh` und `sddm_wallpaper.sh` bei mir wirkungslos sind.
4. **`wallust` doppelt** (`~/.cargo/bin` und `/usr/local/bin`). Bei PATH-Änderungen kann
  sich unbemerkt die Version ändern. Prüfen mit `command -v wallust`.
5. **Zwei Overview-Shells konfiguriert, real läuft nur AGS.**
  `Startup_Apps.conf` startet `ags` **und** `qs -c overview` — letzteres sogar doppelt,  
   die Zeile steht zweimal in der Datei. Im laufenden System ist aber nur AGS da (als  
   `gjs`-Prozess, deshalb findet `pgrep ags` es nicht); `qs list` meldet keine Instanz.  
   `OverviewToggle.sh` probiert Quickshell zuerst, startet es bei Bedarf nach und fällt  
   sonst auf AGS zurück — die Overview funktioniert also, kommt praktisch aber von AGS.  
   Wer Quickshell wirklich will, muss klären, warum der `exec-once` nicht durchkommt;  
   wer es nicht braucht, kann beide `qs`-Zeilen streichen.
6. **`HYPRWIRE_TAG=main` / `HYPRTAVERN_TAG=auto**` sind ungepinnt — der wahrscheinlichste
  Grund, wenn ein künftiges `--install` unerwartet bricht.
7. **Session-Files liegen in `/usr/local/share/wayland-sessions/**`, nicht in
  `/usr/share/…`. Beim Aufräumen nicht übersehen.

---

## 12. Diagnose-Spickzettel

```bash
# Compositor-Zustand
hyprctl version                     # Version + ABI-String (für hyprpm)
hyprctl systeminfo                  # Version, Libs, Kernel, GPU
hyprctl monitors                    # aktive Ausgänge, Modi, Scale, VRR
hyprctl clients                     # alle Fenster (mit -j für jq)
hyprctl devices                     # Tastaturen inkl. aktivem Keymap
hyprctl binds                       # alle aktiven Keybinds
hyprctl configerrors                # Config-Fehler (leer = gut)
hyprctl rollinglog --follow         # Live-Log

# Log-Datei der laufenden Instanz
ls $XDG_RUNTIME_DIR/hypr/*/hyprland.log
# Achtung: Logs sind per Default gedrosselt.
# Für echtes Debugging in UserSettings.conf:  debug { disable_logs = false }

# Config testen ohne Neustart
Hyprland --verify-config

# Dienste
systemctl --user status waybar swaync xdg-desktop-portal-hyprland

# Installations-Historie
ls -t ~/git/Debian-Hyprland/Install-Logs/ | head
```

---

## 13. Referenzen

- Installer-Repo: [https://github.com/LinuxBeginnings/Debian-Hyprland](https://github.com/LinuxBeginnings/Debian-Hyprland)  
(lokal `~/git/Debian-Hyprland`, dort `AGENTS.md`, `README.md`,  
`Debian-Hyprland-Install-Upgrade.md`)
- Dots: [https://github.com/LinuxBeginnings/Hyprland-Dots/tree/Debian-Dots](https://github.com/LinuxBeginnings/Hyprland-Dots/tree/Debian-Dots)  
— [Keybinds](https://github.com/LinuxBeginnings/Hyprland-Dots/wiki/Keybinds) ·  
[FAQ](https://github.com/LinuxBeginnings/Hyprland-Dots/wiki/FAQ)
- Meine Sicherung: [tomirgang/dotfiles](https://github.com/tomirgang/dotfiles) (privat,  
lokal `~/git/dotfiles`) · mein Dots-Fork: [tomirgang/Hyprland-Dots](https://github.com/tomirgang/Hyprland-Dots)
- Hyprland-Wiki: [https://wiki.hypr.land](https://wiki.hypr.land)
- Compositor-Interna, Architektur, Plugin-/Lua-API → [Hyprland.md](./Hyprland.md)

---

[Zurück zur Übersicht](../Home.md)
