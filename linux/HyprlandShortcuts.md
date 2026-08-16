# Shortcuts — Hyprland und Apps

> Stand: 2026-08-16 · Host `frame` · Hyprland **0.56.2** · KooL Dots **v2.3.25**
> Setup-Beschreibung: [HyprlandDebian.md](./HyprlandDebian.md) · Compositor-Interna: [Hyprland.md](./Hyprland.md)

Vollständige Tastenreferenz für mein Setup: erst der Compositor, dann die Apps, die bei
mir tatsächlich installiert sind. Die Hyprland-Tabellen sind aus der **laufenden
Instanz** (`hyprctl binds`, 177 Binds) erzeugt, nicht aus der Doku abgeschrieben.
Vier Doppelbelegungen der Dots sind dabei aufgefallen und inzwischen aufgelöst —
Abschnitt 2.13 hält fest, was geändert wurde und warum.

---

## 1. Konventionen

| Begriff       | Bedeutung                                                             |
| ------------- | --------------------------------------------------------------------- |
| `SUPER`       | `$mainMod`, die Windows-/Meta-Taste                                   |
| „Skript"      | Bind ruft ein Shell-Skript in `~/.config/hypr/scripts` bzw. `UserScripts` auf |
| `code:10..19` | physische Tasten der Zahlenreihe 1…0 — layoutunabhängig (wichtig bei EurKEY) |

**Selbsthilfe im laufenden System:**

| Taste           | was es zeigt                                        |
| --------------- | --------------------------------------------------- |
| `SUPER H`       | KeyHints — Cheat-Sheet-Overlay (`KeyHints.sh`)      |
| `SUPER SHIFT K` | durchsuchbare Keybind-Liste in Rofi (`KeyBinds.sh`) |
| `hyprctl binds` | Rohdaten aller aktiven Binds                        |

Die Suchmenüs lesen die `bindd`-Beschreibung. Binds ohne Beschreibung (bei mir alle
`F6`-Screenshots aus `configs/Laptops.conf`) tauchen dort **nicht** auf.

**Wo die Binds herkommen:**

| Datei                             | Inhalt                                              |
| --------------------------------- | ----------------------------------------------------- |
| `configs/Keybinds.conf`           | ~160 Default-Binds der Dots — **wird bei Update überschrieben** |
| `configs/Laptops.conf`            | Helligkeit, Touchpad, F6-Screenshots, ASUS-Tasten   |
| `configs/SystemSettings.conf`     | Touchpad-Gesten (`gestures {}`)                     |
| `UserConfigs/UserKeybinds.conf`   | **meine** Binds — löst die vier Doppelbelegungen auf (2.13), updatefest |

---

## 2. Hyprland

### 2.1 Sitzung, System, Sperre

| Taste              | Aktion                        | dahinter               |
| ------------------ | ----------------------------- | ---------------------- |
| `CTRL ALT L`       | Bildschirm sperren            | `LockScreen.sh` → hyprlock |
| `CTRL ALT P`       | Powermenu                     | `Wlogout.sh`           |
| `CTRL ALT Delete`  | Hyprland beenden / Logout     | `Logout.sh`            |
| `XF86Sleep`        | Suspend                       | `systemctl suspend`    |
| `XF86RFKill`       | Flugmodus                     | `AirplaneMode.sh`      |

### 2.2 Apps starten und Menüs

| Taste               | Aktion                                    |
| ------------------- | ----------------------------------------- |
| `SUPER Return`      | Terminal (`kitty`)                        |
| `SUPER SHIFT Return`| Dropdown-Terminal (nur mit kitty zertifiziert) |
| `SUPER D`           | App-Launcher (Rofi `drun`)                |
| `SUPER E`           | Dateimanager (`thunar`)                   |
| `SUPER B`           | Default-Browser öffnen (`xdg-open https://`) |
| `SUPER S`           | Websuche (Google)                         |
| `SUPER CTRL S`      | Fenster-Switcher (`rofi -show window`)    |
| `SUPER C`           | SSH-Session-Manager                       |
| `SUPER A`           | Desktop-Overview (Quickshell, real: AGS)  |
| `SUPER ALT C`       | Taschenrechner (`RofiCalc.sh`)            |
| `SUPER ALT E`       | Emoji-Picker                              |
| `SUPER ALT V`       | Clipboard-History (cliphist)              |
| `SUPER SHIFT M`     | Online-Musik (`RofiBeats.sh`)             |
| `SUPER SHIFT N`     | Notification-Panel (swaync)               |
| `SUPER SHIFT E`     | Quick Settings (`Kool_Quick_Settings.sh`) |

### 2.3 Fenster

| Taste             | Aktion                                    |
| ----------------- | ----------------------------------------- |
| `SUPER Q`         | Fenster schließen (`killactive`)          |
| `SUPER SHIFT Q`   | Prozess des Fensters killen               |
| `SUPER F`         | Maximieren (`fullscreen 1`)               |
| `SUPER SHIFT F`   | Echtes Vollbild                           |
| `SUPER SPACE`     | Fenster floaten/tilen                     |
| `SUPER ALT SPACE` | **alle** Fenster floaten                  |
| `SUPER P`         | Pseudo-Tiling (dwindle)                   |
| `SUPER CTRL O`    | Opazität des aktiven Fensters umschalten  |
| `SUPER SHIFT H`   | Audio des aktiven Fensters stumm schalten |
| `ALT Tab`         | nächstes Fenster + nach vorn holen        |

### 2.4 Fokus, Verschieben, Größe

| Taste                        | Aktion                                            |
| ---------------------------- | ------------------------------------------------- |
| `SUPER ←↑↓→`                 | Fokus bewegen — **layout-aware** (`LayoutKeybindDispatch.sh`) |
| `SUPER J` / `SUPER K`        | Fenster durchblättern — layout-aware              |
| `SUPER CTRL ←↑↓→`            | Fenster verschieben (`movewindow`)                |
| `SUPER ALT ←↑↓→`             | Fenster tauschen (`swapwindow`)                   |
| `SUPER SHIFT ←↑↓→`           | Größe ±50 px (wiederholend)                       |
| `SUPER LMB` / `SUPER RMB`    | Fenster mit Maus verschieben / skalieren          |

Warum Fokus und Durchblättern über ein Skript laufen statt direkt am Dispatcher hängen:
[HyprlandDebian.md §5.5](./HyprlandDebian.md#55-warum-super-jk-ein-skript-aufrufen).

### 2.5 Workspaces

| Taste                        | Aktion                                       |
| ---------------------------- | -------------------------------------------- |
| `SUPER 1…0`                  | Workspace 1…10 (per `code:`, layoutunabhängig) |
| `SUPER SHIFT 1…0`            | Fenster dorthin verschieben **und mitgehen**  |
| `SUPER CTRL 1…0`             | Fenster dorthin verschieben, **still** (bleiben) |
| `SUPER Tab` / `SUPER SHIFT Tab` | nächster / vorheriger Workspace (`m+1`/`m-1`, monitorbezogen) |
| `SUPER . / ,`                | nächster / vorheriger Workspace               |
| `SUPER Mausrad`              | nächster / vorheriger Workspace               |
| `SUPER SHIFT [` / `]`        | Fenster einen Workspace zurück / vor           |
| `SUPER CTRL [` / `]`         | dito, still                                    |
| `SUPER U`                    | Special Workspace (Scratchpad, WS `-98`) ein/aus |
| `SUPER SHIFT U`              | Fenster in den Scratchpad legen                |
| `SUPER CTRL F9…F12`          | Workspace auf Monitor links/rechts/oben/unten (nur Multi-Monitor) |

`binds { workspace_back_and_forth = true, allow_workspace_cycles = true }` — dieselbe
Workspace-Taste zweimal springt also zurück.

### 2.6 Gruppen (Fenster-Tabs)

| Taste                  | Aktion                                    |
| ---------------------- | ----------------------------------------- |
| `SUPER G`              | Gruppe an/aus (`togglegroup`)             |
| `SUPER CTRL Tab`       | im Gruppen-Stack vorwärts                 |
| `SUPER CTRL SHIFT Tab` | im Gruppen-Stack rückwärts                |
| `SUPER CTRL J` / `L`   | Fenster links / rechts in die Gruppe schieben |
| `SUPER CTRL H`         | Fenster aus der Gruppe lösen              |

### 2.7 Layout wählen

| Taste            | Aktion                                              |
| ---------------- | --------------------------------------------------- |
| `SUPER ALT 1…4`  | dwindle / master / scrolling / monocle              |
| `SUPER ALT L`    | Layouts durchtoggeln                                |

Der Wechsel wird von `PersistWorkspaceLayout.sh` in `workspaces.conf` festgeschrieben und
überlebt einen Neustart — Details in [HyprlandDebian.md §5](./HyprlandDebian.md#5-die-vier-workspace-layouts).

### 2.8 Layout-spezifische Binds

**dwindle**

| Taste           | Aktion                                    |
| --------------- | ----------------------------------------- |
| `SUPER SHIFT I` | Split-Richtung toggeln                    |
| `SUPER P`       | Pseudo                                    |
| `SUPER M`       | `splitratio 0.3` — **Delta**, kein Zielwert (Basis `default_split_ratio = 1.0`), trotz der Bind-Beschreibung „Set split ratio 0.3" |

**master**

| Taste               | Aktion                |
| ------------------- | --------------------- |
| `SUPER I`           | Master hinzufügen     |
| `SUPER CTRL D`      | Master entfernen      |
| `SUPER CTRL Return` | mit Master tauschen   |

**scrolling**

| Taste                 | Aktion                                   |
| --------------------- | ---------------------------------------- |
| `SUPER SHIFT ,` / `.` | Fenster in linke / rechte Spalte         |
| `SUPER ALT ,` / `.`   | Spalten tauschen                         |
| `SUPER R`             | Spaltenbreite durchschalten              |
| `SUPER ALT H`         | Band horizontal (`direction right`)      |
| `SUPER ALT J`         | Band vertikal (`direction down`)         |
| `SUPER ALT S`         | Richtung H/V toggeln                     |

**monocle** kennt nur `cyclenext`/`cycleprev` — also `SUPER J` / `SUPER K`.

### 2.9 Screenshots

| Taste                    | Aktion                            |
| ------------------------ | --------------------------------- |
| `ALT SHIFT S`            | Region → `~/Pictures/Screenshots` (`hyprshot.sh`) |
| `SUPER SHIFT S`          | Region, danach Editor **swappy**  |
| `SUPER Print`            | ganzer Bildschirm sofort          |
| `SUPER SHIFT Print`      | Bereich auswählen                 |
| `SUPER CTRL Print`       | ganzer Bildschirm, 5 s Verzögerung |
| `SUPER CTRL SHIFT Print` | ganzer Bildschirm, 10 s Verzögerung |
| `ALT Print`              | nur das aktive Fenster            |

Für Tastaturen ohne `Print` liegt dieselbe Reihe zusätzlich auf **F6**:
`SUPER F6`, `SUPER SHIFT F6`, `SUPER CTRL F6` (5 s), `SUPER ALT F6` (10 s), `ALT F6`
(aktives Fenster). Diese Binds haben keine Beschreibung und fehlen deshalb in `SUPER SHIFT K`.

### 2.10 Optik, Theming, Bar

| Taste                | Aktion                                       |
| -------------------- | -------------------------------------------- |
| `SUPER W`            | Wallpaper auswählen                          |
| `SUPER SHIFT W`      | Wallpaper-Effekte                            |
| `CTRL ALT W`         | zufälliges Wallpaper                         |
| `SUPER T`            | globaler Theme-Switcher (Wallust)            |
| `SUPER SHIFT A`      | Animations-Preset                            |
| `SUPER ALT O`        | Blur an/aus                                  |
| `SUPER N`            | Nachtlicht (hyprsunset)                      |
| `SUPER SHIFT B`      | statische Rainbow-Border (einmalig)          |
| `SUPER CTRL B`       | Waybar-Style-Menü                            |
| `SUPER ALT B`        | Waybar-Layout-Menü                           |
| `SUPER CTRL ALT B`   | Waybar ein/aus (`pkill -SIGUSR1 waybar`)     |
| `SUPER ALT R`        | Bar + Menüs neu laden (`Refresh.sh`)         |
| `SUPER CTRL R`       | Rofi-Theme wählen                            |
| `SUPER CTRL SHIFT R` | Rofi-Theme (modifizierte Variante)           |
| `SUPER CTRL K`       | Kitty-Theme wählen                           |
| `SUPER CTRL G`       | Ghostty-Theme wählen                         |
| `SUPER SHIFT O`      | oh-my-zsh-Theme wechseln                     |
| `SUPER SHIFT G`      | Game-Mode (Animationen/Effekte aus)          |

### 2.11 Multimedia, Helligkeit, Tastaturlayout

| Taste                        | Aktion                                    |
| ---------------------------- | ----------------------------------------- |
| `XF86AudioRaise/LowerVolume` | Lautstärke ±                              |
| `ALT` + dieselben Tasten     | Lautstärke feiner (`--inc-precise`)       |
| `XF86AudioMute` / `MicMute`  | Ton / Mikro stumm                         |
| `XF86AudioPlay/Pause/Stop`   | Wiedergabe (`MediaCtrl.sh` → playerctl)   |
| `XF86AudioNext` / `Prev`     | Titel vor / zurück                        |
| `XF86MonBrightnessUp/Down`   | Display-Helligkeit                        |
| `XF86KbdBrightnessUp/Down`   | Tastaturbeleuchtung                       |
| `XF86TouchpadToggle`         | Touchpad an/aus                           |
| `ALT_L` dann `SHIFT_L`       | Tastaturlayout global umschalten          |
| `SHIFT_L` dann `ALT_L`       | Tastaturlayout **pro Fenster** umschalten |

Alle Medien-/Systemtasten sind `bindl` — sie funktionieren auch bei gesperrtem Bildschirm.

> Aus `configs/Laptops.conf` kommen zusätzlich `XF86Launch1/3/4` → `rog-control-center`
> bzw. `asusctl`. Das ist ASUS-ROG-Zubehör und auf dem Framework **wirkungslos**;
> die Tasten existieren hier gar nicht.

### 2.12 Maus und Touchpad-Gesten

| Eingabe               | Aktion                        |
| --------------------- | ----------------------------- |
| `SUPER` + Mausrad     | Workspace wechseln            |
| `SUPER ALT` + Mausrad | Cursor-Zoom ×2 / ÷2           |
| `SUPER` + LMB ziehen  | Fenster verschieben           |
| `SUPER` + RMB ziehen  | Fenster skalieren             |
| 3 Finger horizontal   | Workspace wechseln (invertiert, legt bei Bedarf neuen an) |
| 3 Finger hoch / runter| Cursor-Zoom ×1.5 / ÷1.5       |
| 4 Finger hoch         | Desktop-Overview              |
| 4 Finger runter       | Fenster floaten               |

### 2.13 Doppelbelegungen der Dots — aufgelöst

Hyprland bricht beim ersten Treffer **nicht** ab: bei mehrfach belegten Kombinationen
laufen **alle** passenden Binds. Genau darauf beruht das gewollte Doppel-Binding von
`ALT Tab` (`cyclenext` + `bringactivetotop`) — das ist die einzige verbliebene Dublette
und bleibt so.

Vier weitere Dubletten in `configs/Keybinds.conf` waren dagegen Nebenwirkungen: `SUPER ALT V`
öffnete die Clipboard-History **und** stellte das Scrolling-Layout auf vertikal, `SUPER CTRL K`
öffnete die Kitty-Themes **und** schob das Fenster in eine Gruppe. Aufgelöst am 2026-08-16 in
`UserConfigs/UserKeybinds.conf` (updatefest) nach dem Muster `unbind` → neu binden:

| Taste                  | war doppelt                                    | jetzt                        | verschoben nach        |
| ---------------------- | ---------------------------------------------- | ---------------------------- | ---------------------- |
| `SUPER Tab`            | Gruppe vorwärts + Workspace `m+1`              | **Workspace `m+1`**          | `SUPER CTRL Tab`       |
| `SUPER SHIFT Tab`      | Gruppe rückwärts + Workspace `m-1`             | **Workspace `m-1`**          | `SUPER CTRL SHIFT Tab` |
| `SUPER ALT V`          | Clipboard-Manager + Scrolling vertikal         | **Clipboard-Manager**        | `SUPER ALT J`          |
| `SUPER CTRL K`         | Kitty-Themes + Fenster links in Gruppe         | **Kitty-Themes**             | `SUPER CTRL J`         |

Die Logik hinter der Aufteilung: `Tab` bleibt die „durchblättern"-Taste für Workspaces
(analog `ALT Tab` für Fenster), die Gruppen-Navigation zieht geschlossen auf `CTRL`.
`SUPER ALT H` (horizontal) und `SUPER ALT J` (vertikal) folgen jetzt vim, und die
Theme-Familie `SUPER CTRL` + `G` / `K` / `R` (Ghostty / Kitty / Rofi) bleibt zusammen —
ebenso die Gruppen-Familie `SUPER CTRL` + `J` / `L` / `H` (links / rechts / raus).

> `unbind` ist **case-sensitiv**: die Dots schreiben mal `Tab`, mal `tab`, deshalb steht
> in `UserKeybinds.conf` für jede Tab-Kombination beides. Und da hyprlang von oben nach
> unten liest, müssen **alle `unbind` vor den neuen `bind`-Zeilen** stehen — sonst
> entfernt der `unbind` die eigene Neubelegung gleich wieder.

Gegenprobe nach jeder Änderung:

```bash
hyprctl reload && hyprctl configerrors
hyprctl binds -j | jq -r '.[] | "\(.modmask)|\(.key|ascii_downcase)|\(.keycode)"' | sort | uniq -d
# erwartete Ausgabe: nur "8|tab|0"  (= das gewollte ALT Tab)
```

---

## 3. Apps

### 3.1 kitty — Terminal

`~/.config/kitty/kitty.conf` enthält **keine einzige `map`-Zeile**, es gelten also die
Defaults von kitty 0.48.2. Modifier ist `kitty_mod` = **`CTRL SHIFT`**.

| Taste                     | Aktion                                       |
| ------------------------- | -------------------------------------------- |
| `CTRL SHIFT C` / `V`      | Kopieren / Einfügen                          |
| `CTRL SHIFT S`            | aus der Primary Selection einfügen           |
| `CTRL SHIFT Enter`        | neues Fenster (Split im aktuellen Tab)       |
| `CTRL SHIFT N`            | neues OS-Fenster                             |
| `CTRL SHIFT W`            | Fenster schließen                            |
| `CTRL SHIFT ]` / `[`      | nächstes / vorheriges Fenster                |
| `CTRL SHIFT F` / `B`      | Fenster im Stack vor / zurück schieben       |
| `CTRL SHIFT 1…0`          | direkt zu Fenster 1…10                       |
| `CTRL SHIFT L`            | nächstes Layout                              |
| `CTRL SHIFT T` / `Q`      | Tab öffnen / schließen                       |
| `CTRL SHIFT ←` / `→`      | Tab wechseln                                 |
| `CTRL SHIFT ,` / `.`      | Tab verschieben                              |
| `CTRL SHIFT ALT T`        | Tab umbenennen                               |
| `CTRL SHIFT ↑` / `↓`      | eine Zeile scrollen (auch `K` / `J`)         |
| `CTRL SHIFT PageUp/Down`  | seitenweise scrollen                         |
| `CTRL SHIFT Home` / `End` | Anfang / Ende des Scrollbacks                |
| `CTRL SHIFT H`            | Scrollback im Pager öffnen                   |
| `CTRL SHIFT G`            | Ausgabe des letzten Befehls im Pager         |
| `CTRL SHIFT /`            | Scrollback durchsuchen                       |
| `CTRL SHIFT Z` / `X`      | zum vorigen / nächsten Shell-Prompt springen |
| `CTRL SHIFT E`            | URLs per Hints öffnen                        |
| `CTRL SHIFT P` dann `F`/`C`/`L`/`W`/`N`/`Y` | Pfad / Datei / Zeile / Wort / Zeilennummer / Hyperlink greifen |
| `CTRL SHIFT U`            | Unicode-Zeichen eingeben                     |
| `CTRL SHIFT +` / `-` / `Backspace` | Schrift größer / kleiner / zurücksetzen |
| `CTRL SHIFT F11` / `F10`  | Vollbild / Maximieren                        |
| `CTRL SHIFT R`            | Resize-Modus (5 s Timeout)                   |
| `CTRL SHIFT F2`           | `kitty.conf` bearbeiten                      |
| `CTRL SHIFT F5`           | Config neu laden                             |
| `CTRL SHIFT F3`           | Command-Palette                              |
| `CTRL SHIFT F1`           | kitty-Doku öffnen                            |
| `CTRL SHIFT Escape`       | kitty-Shell                                  |
| `CTRL SHIFT Delete`       | Terminal zurücksetzen                        |

> Kitty färbt sich **nicht** über Wallust mit (in `wallust.toml` auskommentiert) —
> Themes laufen über `SUPER CTRL K`. `confirm_os_window_close 0`: Schließen fragt nicht nach.

### 3.2 rofi — Launcher und alle Menü-Skripte

Alle `kb-*`-Optionen sind in meinen `.rasi`-Dateien auskommentiert → **Rofi-Defaults**.
Gilt überall gleich: App-Launcher, Emoji, Clipboard, Wallpaper, Themes, Keybind-Suche.

| Taste                          | Aktion                                     |
| ------------------------------ | ------------------------------------------ |
| `↑` / `↓` (auch `CTRL P` / `N`)| Eintrag wählen                             |
| `PageUp` / `PageDown`          | seitenweise                                |
| `Home` / `End`                 | erster / letzter Eintrag                   |
| `Return`                       | ausführen                                  |
| `SHIFT Return`                 | alternative Aktion                         |
| `CTRL Return`                  | Eingabe wörtlich ausführen (custom)        |
| `Tab` / `SHIFT Tab`            | nächstes / voriges Element                 |
| `CTRL Tab` / `SHIFT →`         | nächster Modus (drun → filebrowser → run → window) |
| `SHIFT ←`                      | voriger Modus                              |
| `CTRL Space`                   | Eintrag markieren                          |
| `SHIFT Delete`                 | Eintrag löschen (z. B. aus der drun-Historie) |
| `` ` ``                        | Groß-/Kleinschreibung beachten an/aus      |
| `ALT` + `` ` ``                | Sortierung umschalten                      |
| `ALT 1…0`                      | custom-Aktion 1…10 (skriptabhängig)        |
| `CTRL U` / `CTRL K`            | Eingabe bis Anfang / Ende löschen          |
| `CTRL W` … `CTRL BackSpace`    | Wort löschen                               |
| `ALT S`                        | Screenshot des Rofi-Fensters               |
| `Escape` / `CTRL G`            | abbrechen                                  |

### 3.3 yazi — TUI-Dateimanager

Die Dots liefern eine eigene `keymap.toml`; sie **überschreibt** einige Defaults.
Vollständige Liste jederzeit im Programm mit `~` oder `F1`.

**Angepasst durch die Dots** (weicht vom yazi-Standard ab):

| Taste       | Aktion                                             | überschreibt                    |
| ----------- | -------------------------------------------------- | ------------------------------- |
| `s`         | Searchjump-Modus (Plugin)                          | Standard: Suche via `fd`        |
| `S`         | Dateien per `fd` suchen                            | Standard: Inhaltssuche via `rg` |
| `f` `g` / `f` `G` | Inhaltssuche fuzzy / via ripgrep             | —                               |
| `f` `n`     | Dateinamen-Suche via fzf                           | —                               |
| `f` `f` / `f` `F` | Filter / Smart-Filter                        | Standard: `f` allein filtert    |
| `K` / `J`   | halbe Seite hoch / runter                          | Standard: Preview scrollen      |
| `ALT K` / `ALT J` | 5 Zeilen hoch / runter                       | —                               |
| `CTRL U` / `CTRL D` | Preview 5 Einheiten scrollen               | Standard: halbe Seite Cursor    |
| `CTRL S`    | Shell im aktuellen Verzeichnis öffnen              | Standard: Suche abbrechen       |
| `y`         | Yank **und** als `file://`-URI in die Wayland-Zwischenablage | reines `yank`          |
| `A`         | Verzeichnis anlegen                                | Standard: Bulk-Create           |
| `c` `a`     | Auswahl komprimieren (Plugin)                      | —                               |
| `T`         | Preview-Pane aus-/einblenden                       | —                               |
| `e` / `E`   | öffnen / interaktiv öffnen                         | ergänzt `o` / `O`               |
| `g` `n` `v` `p` `s` `D` `o` `e` | Sprung nach `~/.config/nvim`, `~/videos`, `~/pictures`, `~/pictures/screenshots`, `~/documents`, `~/documents/obsidian-vaults`, `~/dev` | — |

**Wichtigste Defaults** (unverändert):

| Taste                   | Aktion                                     |
| ----------------------- | ------------------------------------------ |
| `h` `j` `k` `l`         | hoch/runter, rein/raus (auch Pfeiltasten)  |
| `H` / `L`               | Verlauf zurück / vor                       |
| `g` `g` / `G`           | Anfang / Ende                              |
| `Space`                 | Auswahl umschalten                         |
| `CTRL A` / `CTRL R`     | alles auswählen / Auswahl invertieren      |
| `v` / `V`               | visueller Auswahlmodus (setzen / aufheben) |
| `o` / `Enter`           | öffnen · `O` / `SHIFT Enter` interaktiv    |
| `Tab`                   | Datei „spotten" (Detailansicht)            |
| `x` / `p` / `P`         | ausschneiden / einfügen / überschreibend einfügen |
| `-` / `_`               | Symlink absolut / relativ · `CTRL -` Hardlink |
| `Y` / `X`               | Yank-Status verwerfen                      |
| `d` / `D`               | in den Müll / endgültig löschen            |
| `a` / `r`               | anlegen / umbenennen                       |
| `;` / `:`               | Shell-Befehl (nicht blockierend / blockierend) |
| `.`                     | versteckte Dateien                         |
| `/` / `?` / `n` / `N`   | finden vorwärts / rückwärts / weiter / zurück |
| `z` / `Z`               | fzf / zoxide                               |
| `c` `c` / `c` `f` / `c` `d` | Pfad / Dateiname / Verzeichnis kopieren |
| `m` + `s p b m o n`     | Linemode (Größe, Rechte, Zeiten, Owner, aus) |
| `,` + Taste             | Sortierung (m/b/e/a/n/s/r, Großbuchstabe = umgekehrt) |
| `t` `t` / `t` `r`       | Tab anlegen / umbenennen                   |
| `g` `h` / `g` `c` / `g` `d` / `g` `t` | Home / `.config` / Downloads / Papierkorb |
| `q` / `Q` / `CTRL C`    | beenden / ohne cwd-Datei / Tab schließen   |
| `~` / `F1`              | **Hilfe mit allen Bindings**               |

### 3.4 thunar — GUI-Dateimanager

Aus `~/.config/Thunar/accels.scm` — durchweg Defaults.

| Taste                 | Aktion                                  |
| --------------------- | --------------------------------------- |
| `CTRL T` / `CTRL W`   | Tab öffnen / schließen                  |
| `CTRL N` / `CTRL Q`   | neues Fenster / Thunar beenden          |
| `CTRL Tab` / `CTRL PageUp/Down` | Tab wechseln                   |
| `ALT ↑` / `ALT ←` / `ALT →` | Ebene hoch / zurück / vor         |
| `ALT Home`            | Home-Verzeichnis                        |
| `CTRL L` / `ALT D`    | Pfadleiste fokussieren                  |
| `CTRL F`              | Suche                                   |
| `CTRL H`              | versteckte Dateien                      |
| `F2`                  | umbenennen                              |
| `CTRL SHIFT N`        | neuer Ordner                            |
| `Delete` / `SHIFT Delete` | in den Müll / endgültig löschen     |
| `CTRL C` `X` `V`      | kopieren / ausschneiden / einfügen      |
| `CTRL Z` / `CTRL SHIFT Z` | rückgängig / wiederholen            |
| `CTRL A` / `CTRL SHIFT I` | alles wählen / Auswahl invertieren  |
| `CTRL S`              | nach Muster auswählen                   |
| `ALT Return`          | Eigenschaften                           |
| `CTRL 1` / `2` / `3`  | Symbole / Detailliste / Kompaktliste     |
| `F3`                  | geteilte Ansicht                        |
| `F9` / `CTRL B` / `CTRL E` | Seitenleiste / Lesezeichen / Baum   |
| `CTRL M`              | Menüleiste                              |
| `CTRL +` / `CTRL -`   | Zoom                                    |
| `CTRL R` / `F5`       | neu laden                               |
| `CTRL SHIFT O` / `CTRL SHIFT P` | in neuem Fenster / Tab öffnen  |

### 3.5 swaync — Benachrichtigungen

Öffnen mit `SUPER SHIFT N` (Panel) bzw. `SUPER SHIFT E` (Quick Settings).
`"keyboard-shortcuts": true` in `swaync/config.json`, also im offenen Control-Center:

| Taste                     | Aktion                                |
| ------------------------- | ------------------------------------- |
| `↑` / `↓` / `Home` / `End`| Benachrichtigung wählen               |
| `Return`                  | Standardaktion ausführen              |
| `Delete` / `BackSpace`    | Benachrichtigung schließen            |
| `Escape`                  | Control-Center schließen              |

> `hide-on-action: true` — nach einer Aktion schließt sich das Panel von selbst.
> Zum bekannten `failed`-Status der `swaync.service` siehe
> [HyprlandDebian.md §11](./HyprlandDebian.md#11-auffälligkeiten-in-meinem-setup).

### 3.6 wlogout — Powermenu (`CTRL ALT P`)

Ein Buchstabe genügt, aus `~/.config/wlogout/layout`:

| Taste | Aktion    |
| ----- | --------- |
| `l`   | Lock      |
| `e`   | Logout    |
| `u`   | Suspend   |
| `h`   | Hibernate |
| `r`   | Reboot    |
| `s`   | Shutdown  |

### 3.7 hyprlock — Sperrbildschirm

Kein eigenes Keymap: Passwort tippen und `Return`. Jede Taste weckt das Display,
`Escape` / `BackSpace` leert das Feld. Ausgelöst wird der Locker per `CTRL ALT L`,
durch hypridle nach 10 min oder vor jedem Suspend
([HyprlandDebian.md §7.3](./HyprlandDebian.md#73-idle--lock-hypridleconf)).

### 3.8 zsh — Shell

oh-my-zsh mit `zsh-autosuggestions` und `zsh-syntax-highlighting`, Emacs-Keymap:

| Taste                | Aktion                                              |
| -------------------- | --------------------------------------------------- |
| `→` / `End`          | Autosuggestion komplett übernehmen                  |
| `ALT →`              | Autosuggestion wortweise übernehmen                 |
| `↑` / `↓`            | Verlauf                                             |
| `CTRL R`             | Verlauf rückwärts durchsuchen                       |
| `CTRL A` / `CTRL E`  | Zeilenanfang / -ende                                |
| `CTRL U` / `CTRL K`  | bis Anfang / Ende löschen                           |
| `CTRL W` / `ALT D`   | Wort links / rechts löschen                         |
| `CTRL L`             | Bildschirm leeren                                   |
| `Tab`                | Vervollständigung (oh-my-zsh-Menü)                  |

Theme wechseln: `SUPER SHIFT O`. Aliase aus `.zshrc`: `ls`→`lsd`, `l`, `la`, `lla`, `lt`.

### 3.9 waybar — Statusbar

Tastensteuerung läuft über Hyprland (`SUPER CTRL ALT B` aus/an, `SUPER CTRL B` Style,
`SUPER ALT B` Layout, `SUPER ALT R` Neustart). In der Bar selbst zählt die Maus:
Workspace anklicken zum Wechseln, Scrollen über Lautstärke-/Helligkeitsmodulen ändert den
Wert, Klick auf das Farbpipetten-Modul startet `hyprpicker | wl-copy`.

---

## 4. Eigene Shortcuts hinzufügen

Alles Eigene gehört nach **`~/.config/hypr/UserConfigs/UserKeybinds.conf`** — die Datei
überlebt ein Dots-Update, `configs/Keybinds.conf` nicht. Dort steht bereits die Auflösung
der Doppelbelegungen aus 2.13; neue Binds kommen ans Ende.

```ini
# Neuer Bind — Beschreibung nicht vergessen, sonst fehlt er in SUPER SHIFT K
bindd = $mainMod, Z, Meine App, exec, meineapp

# Bestehenden Bind der Dots ersetzen: erst unbind, dann neu binden
unbind = $mainMod, E
bindd = $mainMod, E, File manager, exec, nautilus
```

Danach `hyprctl reload` (oder `SUPER ALT R`), `hyprctl configerrors` und die
Dubletten-Gegenprobe aus 2.13.

Freie Buchstabentasten für Eigenes (Stand 2026-08-16):

| Modifier     | frei                                            |
| ------------ | ----------------------------------------------- |
| `SUPER`      | `L` `O` `V` `X` `Y` `Z`                         |
| `SUPER SHIFT`| `C` `D` `J` `L` `P` `R` `T` `V` `X` `Y` `Z`     |
| `SUPER CTRL` | `A` `C` `E` `F` `I` `M` `N` `P` `Q` `T` `U` `V` `W` `X` `Y` `Z` |
| `SUPER ALT`  | `A` `D` `F` `G` `I` `K` `M` `N` `P` `Q` `T` `U` `W` `X` `Y` `Z` |

Neu berechnen lässt sich das jederzeit:

```bash
m=64  # 64 SUPER · 65 SUPER SHIFT · 68 SUPER CTRL · 72 SUPER ALT
for c in {a..z}; do
  [ "$(hyprctl binds -j | jq --argjson m $m --arg c "$c" \
      '[.[] | select(.modmask==$m and (.key|ascii_downcase)==$c)] | length')" = 0 ] \
    && printf '%s ' "$c"
done; echo
```

**Bind-Varianten**, die in den Dots vorkommen:

| Präfix   | Bedeutung                                              |
| -------- | ------------------------------------------------------ |
| `bindd`  | mit Beschreibung — Grundform, taucht in den Suchmenüs auf |
| `binde`  | wiederholt bei gehaltener Taste (Resize, Helligkeit)   |
| `bindl`  | wirkt auch bei gesperrtem Bildschirm (Medientasten)    |
| `bindm`  | Maus-Bind (Ziehen)                                     |
| `bindn`  | ohne Modifier                                          |

Kombinationen sind üblich: `bindeld` = wiederholend + im Lock aktiv + mit Beschreibung.

---

## 5. Referenzen

- Setup-Doku: [HyprlandDebian.md](./HyprlandDebian.md) · Compositor-Interna: [Hyprland.md](./Hyprland.md)
- Dots-Keybinds upstream: <https://github.com/LinuxBeginnings/Hyprland-Dots/wiki/Keybinds>
- Hyprland Binds: <https://wiki.hypr.land/Configuring/Binds/>
- kitty: <https://sw.kovidgoyal.net/kitty/conf/#keyboard-shortcuts> · yazi: <https://yazi-rs.github.io/docs/configuration/keymap>

---

[Zurück zur Übersicht](../Home.md)
