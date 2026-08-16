# Hyprland — Entwickler-Onboarding

> Stand: 2026-08-16, Repo-Version **0.56.0**, Branch `main`, Commit `6d43ce84`.
> Quelle: <https://github.com/hyprwm/Hyprland> · Wiki: <https://wiki.hypr.land>

Hyprland ist ein **dynamischer Tiling-Wayland-Compositor in modernem C++ (C++26)**.
Er ist **100 % unabhängig** — kein wlroots, kein libweston, kein KWin/Mutter. Alles, was
andere Compositors aus wlroots ziehen (Backend, Protokoll-Implementierungen, Renderer),
ist hier entweder eigener Code (`src/protocols`, `src/render`) oder liegt in einer eigenen
Bibliothek des hyprwm-Ökosystems (`aquamarine`, `hyprutils`, …).

---

## 1. Schnellstart

### 1.1 Repo & Build

```bash
git clone --recursive https://github.com/hyprwm/Hyprland
cd Hyprland

make release     # CMake Release-Build nach ./build
make debug       # Debug-Build + Tests (-DTESTS=true, HYPRLAND_DEBUG, BUILD_TESTING=ON)
make nopch       # Release ohne Precompiled Headers (das macht auch die CI)
make all         # clear + release
sudo make install
```

Alternativ direkt mit CMake — der `Makefile` ist nur ein dünner Wrapper:

```bash
cmake -DCMAKE_BUILD_TYPE=Debug -DTESTS=true -S . -B ./build
cmake --build ./build -j$(nproc)
```

Nützliche CMake-Flags:

| Flag | Wirkung |
| --- | --- |
| `-DCMAKE_BUILD_TYPE=Debug` | Definiert `HYPRLAND_DEBUG`, aktiviert Tests, `-fno-pie -fno-omit-frame-pointer` |
| `-DWITH_ASAN=ON` | AddressSanitizer (nur Debug); siehe auch `make asan` |
| `-DUSE_TRACY=ON` / `-DUSE_TRACY_GPU=ON` | Tracy-Profiler (Submodule `subprojects/tracy`) |
| `-DNO_XWAYLAND=ON` | Baut ohne XWayland-Support |
| `-DNO_SYSTEMD=ON`, `-DNO_UWSM=ON` | Ohne systemd- bzw. uwsm-Session-Integration |
| `-DNO_RTKIT=ON` | Kein sdbus-c++/rtkit (Realtime-Scheduling) |
| `-DNO_HYPRPM=ON` | Baut den Plugin-Manager nicht mit |
| `-DCMAKE_DISABLE_PRECOMPILE_HEADERS=ON` | Ohne PCH (`src/pch/pch.hpp`) |

Für Nix-Nutzer existiert ein `flake.nix` mit `packages`, `devShells` und `checks`
(inkl. Test-VM, siehe `.github/workflows/nix-test.yml`).

### 1.2 Debug-Build parallel zum laufenden System

Ein Debug-Build sucht seine Config unter `~/.config/hypr/**hyprlandd**.lua` statt
`hyprland.lua` (siehe `src/config/supplementary/jeremy/Jeremy.cpp`). Man kann also
gefahrlos einen Debug-Build mit eigener Config testen, ohne die produktive Config zu
verändern.

Typischer Test-Loop: Hyprland verschachtelt in einer laufenden Session starten —
das Aquamarine-Backend fällt automatisch auf das Wayland-Backend zurück.

```bash
./build/Hyprland -c /pfad/zur/test.lua
```

### 1.3 Wichtige CLI-Argumente (`src/main.cpp`)

| Argument | Bedeutung |
| --- | --- |
| `-c, --config FILE` | Explizite Config-Datei |
| `--verify-config` | Nur Config parsen und Fehler ausgeben, nicht starten |
| `--safe-mode` | Start im Safe Mode (Minimal-Config + Recovery-Box) |
| `--systeminfo`, `-v/--version`, `--version-json` | Diagnose-Ausgaben |
| `--socket NAME` / `--wayland-fd FD` | Wayland-Socket-Handover (beide zusammen) |
| `--watchdog-fd FD` | Wird von `start-hyprland` gesetzt |
| `--locked-cmd CMD` | Startet gesperrt mit dem angegebenen Locker |

---

## 2. Architektur-Überblick

### 2.1 Schichten

```
┌───────────────────────────────────────────────────────────────────────┐
│  Clients (Wayland / XWayland)                                         │
└───────────────▲───────────────────────────────────────────────────────┘
                │ wl_display / wl_client
┌───────────────┴───────────────────────────────────────────────────────┐
│  Protokoll-Schicht      src/protocols/*                               │
│  IWaylandProtocol-Implementierungen, generiert von hyprwayland-scanner │
│  verwaltet von CProtocolManager (NProtocols::* Globals)               │
└───────────────▲───────────────────────────────────────────────────────┘
                │
┌───────────────┴───────────────────────────────────────────────────────┐
│  Desktop-/State-Schicht                                               │
│  src/desktop  (Views: Window, LayerSurface, Popup, Subsurface)        │
│  src/state    (Monitor-/Workspace-State + Queries)                    │
│  src/layout   (Spaces, Targets, Algorithms)                           │
│  src/keybinds, src/managers/input, src/pointer                        │
└───────────────▲───────────────────────────────────────────────────────┘
                │
┌───────────────┴───────────────────────────────────────────────────────┐
│  Render-Schicht         src/render/*                                  │
│  IHyprRenderer → CHyprGLRenderer, CRenderPass + IPassElement,         │
│  CHyprOpenGLImpl (GLES3), Shader, Transformer, Decorations            │
└───────────────▲───────────────────────────────────────────────────────┘
                │
┌───────────────┴───────────────────────────────────────────────────────┐
│  Backend: **Aquamarine**                                              │
│  DRM/KMS · libinput · Wayland(nested) · Headless · DRM-Leasing        │
└───────────────────────────────────────────────────────────────────────┘
```

Querschnitt über allen Schichten:

* **`src/event/EventBus.hpp`** — zentraler, typisierter Event-Bus (siehe 4.3)
* **`src/config`** — Lua-Config-Manager (siehe 5)
* **`src/ipc`** — Socket1 (Request/Response) & Socket2 (Event-Stream)
* **`src/plugins`** — Plugin-API, HookSystem (Funktions-Hooking via udis86)

### 2.2 Startsequenz

`main()` (`src/main.cpp`) → `CCompositor` (`src/Compositor.cpp`):

1. `main()`: Argumente parsen, Env setzen (`HYPRLAND_CMD`, `XDG_SESSION_TYPE=wayland`,
   `MOZ_ENABLE_WAYLAND` …), Root-Check, `NInit::lowerAmbientCaps()`.
2. `CCompositor` ctor.
3. `CCompositor::initServer()`:
   * `wl_display_create()`, Global-Filter, Signal-Handler (SIGSEGV/SIGABRT → CrashReporter)
   * **`initManagers(STAGE_PRIORITY)`**
   * Aquamarine-Backend erzeugen: Headless (*mandatory*), DRM (*if available*),
     Wayland (*fallback*) → `CBackend::create()` → `start()`
   * DRM-FDs + Syncobj-Timeline-Support (Explicit Sync) prüfen
   * Wayland-Socket anlegen (`wayland-1`…`wayland-32`), `WAYLAND_DISPLAY` setzen
   * **`initManagers(STAGE_BASICINIT)`** → **`initManagers(STAGE_LATE)`**
4. `CCompositor::startCompositor()`: dbus/systemd-Environment importieren,
   `sd_notify(READY=1)`, Lockfile, `Event::bus()->m_events.ready.emit()`,
   Realtime-Scheduling via rtkit, dann **`g_pEventLoopManager->enterLoop()`** (blockiert).
5. `cleanup()` beim Verlassen.

Die drei Init-Stufen (`eManagersInitStage`) legen die Abhängigkeitsreihenfolge fest:

| Stage | Was entsteht |
| --- | --- |
| `STAGE_PRIORITY` | EventLoopManager, KeybindManager, AnimationManager, DynamicPermissionManager, Monitor-/WorkspaceState, **ConfigManager**, ErrorOverlay, LayoutManager, TokenManager, Socket2, Executor, PointerManager, AsyncResourceGatherer |
| `STAGE_BASICINIT` | `CHyprOpenGLImpl`, `CHyprGLRenderer`, **ProtocolManager**, SeatManager, SessionLockManager, Window-/Layer-/View-States, History-Tracker |
| `STAGE_LATE` | Socket1, InputManager, XWaylandManager, Debug-Overlay, NotificationOverlay, **PluginSystem** (+ `handlePluginLoads()`), DecorationPositioner, CursorManager, VersionKeeper, DonationNag, WelcomeManager, ANRManager, **XWayland** |

Wer einen neuen Manager hinzufügt, trägt ihn hier ein — die Stage bestimmt, worauf er
sich im Konstruktor verlassen darf.

### 2.3 Event Loop

`CEventLoopManager` (`src/managers/eventLoop/EventLoopManager.hpp`) kapselt den
`wl_event_loop`:

* **Aquamarine-PollFDs** werden per `syncPollFDs()` in `wl_event_source`s gespiegelt
  (Listener auf `pollFDsChanged`).
* **Timer**: `addTimer(SP<CEventLoopTimer>)` — alle Timer hängen an *einer* `timerfd`,
  `scheduleRecalc()` / `nudgeTimers()` rechnen den nächsten Fire-Zeitpunkt aus.
* **`doLater(fn)`** — Ausführung im nächsten Idle des Loops. Sequence-ID zum Abbestellen,
  `doLaterLock()` gibt einen RAII-Wrapper zurück. Das ist der übliche Weg, um
  Re-Entrancy-Probleme zu vermeiden (z. B. „Fenster erst nach dem aktuellen Commit
  schließen").
* **`doOnReadable(fd, fn)`** — einmalige FD-Readable-Callbacks.

Alles läuft **single-threaded** im Main Loop. Blockierende Arbeit gehört in
`CAsyncResourceGatherer` (hyprgraphics) bzw. hinter `CMainLoopExecutor`.

### 2.4 Render-Pfad

Pro Monitor treibt `CMonitorFrameScheduler` (`src/output/MonitorFrameScheduler.hpp`) den
Takt: `onFrame()` → `canRender()` → Render → `onPresented()` / `onSyncFired()`.

`IHyprRenderer::renderMonitor()` (`src/render/Renderer.hpp`) baut einen
**`CRenderPass`** (`src/render/pass/Pass.hpp`) aus `IPassElement`s:

* `CSurfacePassElement`, `CTexPassElement`, `CRectPassElement`, `CBorderPassElement`,
  `CShadowPassElement`, `CInnerGlowPassElement`, `CClearPassElement`, `CPreBlurElement`,
  `CTextureMatteElement`, `CFramebufferElement`, `CTransformedWindowPassElement`,
  `CRendererHintsPassElement`
* `CRenderPass::simplify()` verwirft verdeckte Elemente (Occlusion) und rechnet die
  Damage-Region zusammen → **nur beschädigte Bereiche werden gezeichnet**
  (`CDamageRing` in `src/output/DamageRing.hpp`).

Damage anmelden über `damageWindow()`, `damageSurface()`, `damageBox()`,
`damageMonitor()`, `damageRegion()`.

Renderer-Abstraktion: `IHyprRenderer` (API) → `CHyprGLRenderer` (GLES3-Implementierung);
GL-Details in `src/render/gl/*` und `CHyprOpenGLImpl` (`src/render/OpenGL.cpp`).
Shader liegen in `src/render/shaders/` und werden vom Build per
`scripts/generateShaderIncludes.sh` in `Shaders.hpp` eingebettet; glslang wird
gelinkt (SPIR-V).

`eRenderStage` in `src/SharedDefs.hpp` definiert die Hook-Punkte, die Plugins
über `Event::bus()->m_events.render.stage` abgreifen können
(`RENDER_PRE`, `RENDER_POST_WALLPAPER`, `RENDER_PRE_WINDOWS`, …).

---

## 3. Verwendete Libraries

### 3.1 hyprwm-Ökosystem (Kern)

| Library | Min-Version | Rolle |
| --- | --- | --- |
| **aquamarine** | 0.9.3 | Backend: DRM/KMS, libinput, Wayland-nested, Headless, DRM-Leasing, Buffer/Swapchain. Ersetzt den wlroots-Backend-Teil. |
| **hyprutils** | 0.14.0 | **Fundament**: `CSharedPointer/CWeakPointer/CUniquePointer` (→ `SP/WP/UP`), `CSignal`/`CSignalT` (Observer), Math (`Vector2D`, `CBox`, `CRegion`), String, OS (`CFileDescriptor`, `CProcess`), Path, CLI/Logger, Animation-Config |
| **hyprgraphics** | 0.5.1 | Bild-Decoding, Text-Rendering (cairo/pango), `CAsyncResourceGatherer` |
| **hyprcursor** | 0.1.7 | Cursor-Themes (Hyprcursor-Format) |
| **hyprlang** | 0.6.7 | Alte Config-Sprache. Wird **nicht mehr** als primäres Config-Format genutzt (siehe 5), aber für einige Value-Typen und die (deprecated) Plugin-Config-API weiter gelinkt. |
| **hyprwayland-scanner** | 0.3.10 | Codegen: Wayland-XML → **C++**-Bindings (statt `wayland-scanner` C). Erzeugt `protocols/*.cpp/.hpp` zur Buildzeit. |
| **hyprland-protocols** | 0.7.0 | Hyprland-eigene Protokolle (Submodule-Fallback in `subprojects/`) |

### 3.2 Externe Abhängigkeiten

**Wayland/Input/Grafik**: `wayland-server` ≥ 1.22.91, `wayland-protocols` ≥ 1.49,
`xkbcommon` ≥ 1.11, `libinput` ≥ 1.29, `libdrm`, `gbm`, `pixman-1`, `libeis-1.0`
(Emulated Input), OpenGL **GLES3** + EGL, `glslang`, `lcms2` (Color Management),
`cairo`/`pango`/`pangocairo`, `xcursor`.

**Sonstiges**: `lua` **5.5** (Config!), `re2` (Regex in Rules), `muparser`
(Mathe-Ausdrücke in der Config), `glaze` ≥ v7.2.0 (JSON, wird notfalls per FetchContent
gezogen), `gio-2.0`, `uuid`, `libcanberra` (System-Bell), `sdbus-c++` ≥ 2.0
(rtkit, Linux-only), `udis86` (Disassembler für das Function-Hooking der Plugin-API,
Submodule-Fallback), `GTest` (Unit-Tests), `Python3` (Lua-Stub-Generierung, Build-Pflicht).

**XWayland** (optional): `xcb`, `xcb-render`, `xcb-xfixes`, `xcb-icccm`,
`xcb-composite`, `xcb-res`, `xcb-errors`.

**Submodules** (`.gitmodules`): `hyprland-protocols`, `udis86`, `tracy`.

---

## 4. Codebase-Struktur & Kernkonzepte

### 4.1 Verzeichnisbaum `src/`

| Pfad | Inhalt |
| --- | --- |
| `Compositor.cpp/.hpp` | Zentrale Compositor-Klasse, Init-Stufen, Lifecycle. Globale Instanz `g_pCompositor`. |
| `main.cpp` | Entry Point, Arg-Parsing |
| `defines.hpp`, `includes.hpp`, `macros.hpp`, `SharedDefs.hpp` | Globale Includes, Makros (`RASSERT`, `UNREACHABLE`, `GLCALL`, `LIKELY`), IDs (`WINDOWID`, `MONITORID`, `WORKSPACEID`), `eRenderStage`, `SDispatchResult` |
| `animation/` | `CAnimationManager`, Workspace-/View-Animation-Controller |
| `config/` | Config-System: `IConfigManager` + Lua-Implementierung, Values, Shared-Teile (Monitor-/Workspace-Rules, Animation-Tree, inotify-Watcher), Supplementary (Executor, Config-Pfad-Auflösung „Jeremy", PropRefresher) |
| `debug/` | Logger (`Log::logger`), CrashReporter (signal-safe), Debug-Overlay, Tracy-Defines |
| `desktop/` | **Kern der Desktop-Logik**: `view/` (IView, CWindow, CLayerSurface, CPopup, CSubsurface, CWLSurface, Group), `state/` (Window-/Layer-/View-/Focus-State + Queries, Fadeouts), `rule/` (Window-/Layer-Rules + Match-Engines), `history/`, `reserved/`, `Workspace.cpp` |
| `devices/` | HID-Abstraktionen: `IHID`, `IKeyboard`, `IPointer`, `ITouch` + konkrete/virtuelle Geräte, Tablet |
| `errorOverlay/` | Overlay für Config-Fehler |
| `event/` | `CEventBus` — der zentrale Event-Bus |
| `helpers/` | Memory (`SP/WP/UP`), Signal, Math, Time, Color, Format, DRM, Env, FS, VarList, Promise, Sync (Timeline/Releaser), MiscFunctions, AsyncDialogBox |
| `i18n/` | Lokalisierung der UI-Texte (Permissions, ANR, Notifications, Safe Mode) |
| `init/` | `NInit`: Sudo-Check, Ambient-Caps, Realtime |
| `ipc/` | `s1/` Request-Response-Socket (hyprctl), `s2/` Event-Stream-Socket |
| `keybinds/` | `CKeybindManager`, `CBind`, `CRegistry`, `CInputState`, Key-Resolver, Submaps |
| `layout/` | **Layout-Engine**: `CLayoutManager`, `space/CSpace`, `target/ITarget` (Window/Group), `algorithm/` (Dwindle, Master, Monocle, Scrolling, Floating) |
| `managers/` | Querschnitts-Manager: EventLoop, Protocol, Seat, SessionLock, XWayland, XCursor, Token, ANR, Permissions, Screenshare, Fullscreen-Controller, `input/` (InputManager, TextInput/IME, Tablets, Touch, Trackpad-Gesten, EIS) |
| `notification/` | In-Compositor-Notifications + Overlay |
| `output/` | `CMonitor`, `CMonitorFrameScheduler`, `CDamageRing`, Monitor-Interfaces, Zoom-Controller |
| `pch/` | Precompiled Header |
| `plugins/` | `PluginAPI` (ABI/API für Plugins), `PluginSystem` (dlopen/Lifecycle), `HookSystem` (Function-Hooking) |
| `pointer/` | `CPointerManager`, `CPointerController`, `cursor/CCursorManager` |
| `protocols/` | **Alle Wayland-Protokoll-Implementierungen**, `core/` = wl_compositor/seat/shm/output/subcompositor/data-device, `types/` = Buffer, SurfaceState etc. |
| `render/` | Renderer, RenderPass + PassElements, OpenGL, Shader, Framebuffer/Renderbuffer/Texture, `decorations/`, `transformer/` (Wobble, MotionBlur) |
| `state/` | Monitor-/Workspace-State + Query-APIs, Placement-/Position-/Layout-Controller, FallbackState |
| `xwayland/` | Eigener XWayland-Server, XWM, XSurface, DnD |

Weitere Top-Level-Verzeichnisse:

| Pfad | Inhalt |
| --- | --- |
| `hyprctl/` | CLI-Client für Socket1 |
| `hyprpm/` | Plugin-Manager (Build/Install/Update von Plugins) |
| `start/` | `start-hyprland` — Watchdog-Prozess, der Hyprland startet und überwacht |
| `hyprtester/` | Integrationstest-Runner (startet Hyprland headless) + Test-Plugin + Test-Clients |
| `tests/` | GTest-Unit-Tests |
| `protocols/` | **generiert** — Output von hyprwayland-scanner (in `.gitignore`) |
| `example/` | Beispiel-Config `hyprland.lua`, Desktop-/systemd-Files, `layouts/` |
| `meta/` | `generateLuaStubs.py` (erzeugt `hl.meta.lua` für LuaLS) |
| `scripts/`, `debug-tools/` | Shader-Codegen, ASan-Patches, Flamegraph |

### 4.2 Smart Pointer & Typ-Aliase

Hyprland benutzt **keine** `std::shared_ptr`, sondern hyprutils-Pointer
(`src/helpers/memory/Memory.hpp`):

```cpp
template <typename T> using SP  = Hyprutils::Memory::CSharedPointer<T>;
template <typename T> using WP  = Hyprutils::Memory::CWeakPointer<T>;
template <typename T> using UP  = Hyprutils::Memory::CUniquePointer<T>;
template <typename T> using ASP = Hyprutils::Memory::CAtomicSharedPointer<T>;
```

Domänen-Aliase in `src/desktop/DesktopTypes.hpp`:

```cpp
PHLWINDOW / PHLWINDOWREF        // SP/WP<Desktop::View::CWindow>
PHLLS     / PHLLSREF            // Layer Surface
PHLVIEW   / PHLVIEWREF          // IView
PHLWORKSPACE / PHLWORKSPACEREF
PHLMONITOR   / PHLMONITORREF
```

**Faustregel**: Besitz als `SP`, alle Referenzen als `WP` (verhindert Zyklen und
Use-after-free). Objekte halten sich selbst meist als `WP<X> m_self`, damit sie ein
`SP` auf sich erzeugen können. Casts über `rc<>/sc<>/cc<>` aus hyprutils statt
C-Casts.

### 4.3 EventBus — der zentrale Nervenstrang

`src/event/EventBus.hpp`, Zugriff über `Event::bus()`. Zwei Signal-Arten:

```cpp
template <typename... Args> using Event       = CSignalT<Args...>;
template <typename... Args> using Cancellable = CSignalT<Args..., SCallbackInfo&>;
```

Bei `Cancellable` kann ein Listener `info.cancelled = true` setzen und das Event
abbrechen (z. B. Input-Events unterdrücken).

Gruppen: `window`, `layer`, `view`, `input.{mouse,keyboard,tablet,touch}`, `render`,
`screenshare`, `gesture.{swipe,pinch}`, `monitor`, `workspace`, `config`, `keybinds`
sowie `ready`/`tick`/`start`/`exit`.

Abonnieren (das Listener-Handle muss am Leben bleiben!):

```cpp
m_listeners.windowOpen = Event::bus()->m_events.window.open.listen([this](PHLWINDOW w) {
    // ...
});
```

Plugins können eigene Events registrieren: `CEventBus::CCustomEvent` +
`addPluginEvent()` / `PluginAPI::addEvent()`.

### 4.4 Singleton-Pattern

Im Repo koexistieren zwei Stile — **neuer Code nutzt den Namespace-Accessor**
(so auch in `AGENTS.md` vorgeschrieben):

```cpp
// neu (bevorzugt)
namespace Keybinds { UP<CKeybindManager>& mgr(); }
Keybinds::mgr()->onKeyEvent(...);
Desktop::focusState()->window();
State::monitorState();
Event::bus()->m_events...;

// alt (globale Variablen, historisch gewachsen)
g_pCompositor, g_pHyprRenderer, g_pInputManager, g_pSeatManager,
g_pEventLoopManager, g_layoutManager, g_pProtocolManager, ...
```

### 4.5 Desktop-Modell: Views

Alles Sichtbare implementiert `Desktop::View::IView` (`src/desktop/view/View.hpp`):

```
IView
 ├─ CWindow         (Toplevel: XDG-Shell oder XWayland)
 ├─ CLayerSurface   (wlr-layer-shell: Bars, Wallpaper, Notifications)
 ├─ CPopup          (xdg_popup)
 ├─ CSubsurface     (wl_subsurface)
 └─ SessionLock     (ext-session-lock)
```

`eViewType` unterscheidet sie zur Laufzeit. Geometrie-Verhalten ist in
`view/types/` ausgelagert (`Geometric`, `GeometricAnimated`, `GeometricMovable*`,
`GeometricStatic`, `AlphaModifiable`), Animationen in `view/animationControllers/`.

Die **State-Objekte** in `src/desktop/state/` halten die Listen und Reihenfolgen:
`Desktop::windowState()` (Z-Order, `raise`/`lower`), `layerState()`, `viewState()`,
`fadingOutState()`, `otherViewState()` — dazu passende **Query**-Klassen
(`CWindowQuery`, `CViewQuery`) für Suchen/Filter statt handgeschriebener Schleifen.

**Fokus** läuft ausschließlich über `Desktop::focusState()`
(`fullWindowFocus` / `rawWindowFocus` / `rawSurfaceFocus` / `rawMonitorFocus`) mit
einem `eFocusReason` — dieser Grund wird an vielen Stellen ausgewertet, also immer
den passenden angeben.

### 4.6 Layout-Engine

Neu strukturiert und deutlich modularer als das frühere `IHyprLayout`:

```
CLayoutManager  (global g_layoutManager)   Drag/Resize/Snap, Monitor-Recalc, layoutMsg
   └─ CSpace                (1 pro Workspace) hält Targets + Work-Area
        └─ CAlgorithm       kombiniert je ein Tiled- und ein Floating-Algorithm
             ├─ ITiledAlgorithm    → Dwindle | Master | Monocle | Scrolling
             └─ IFloatingAlgorithm → DefaultFloatingAlgorithm
   └─ ITarget               das, was platziert wird
        ├─ CWindowTarget
        └─ CWindowGroupTarget
```

`eRecalculateReason` / `eRecalculateMonitorReason` transportieren den Anlass eines
Neuberechnens (Workspace-Wechsel, Fullscreen-Toggle, Monitor-Geometrie …) — Algorithmen
verhalten sich je nach Grund unterschiedlich.

Plugins registrieren eigene Algorithmen über `addTiledAlgo()` / `addFloatingAlgo()`;
aus Lua geht das über `hl.layout` (`src/config/lua/layout/LuaLayoutProvider.cpp`).

### 4.7 Protokoll-Implementierungen

Basisklasse `IWaylandProtocol` (`src/protocols/WaylandProtocol.hpp`):

```cpp
class CMyProtocol : public IWaylandProtocol {
    void bindManager(wl_client*, void* data, uint32_t ver, uint32_t id) override;
};
```

Registrierung in `CProtocolManager` (`src/managers/ProtocolManager.cpp`):

```cpp
PROTO::viewport = makeUnique<CViewporterProtocol>(&wp_viewporter_interface, 1, "Viewporter");
```

`PROTO` ist ein Makro für den Namespace `NProtocols`. Logging innerhalb von Protokollen
über `LOGM(level, ...)` — das Makro leitet den Klassennamen automatisch ab.

**Neues Protokoll hinzufügen:**

1. `protocolnew("<pfad>", "<protokoll-name>", <external?>)` in `CMakeLists.txt`
   eintragen (Pfad relativ zu `wayland-protocols` pkgdatadir bzw. `external=true` für
   `protocols/` im Repo oder `hyprland-protocols`).
2. `src/protocols/MeinProtokoll.{cpp,hpp}` mit `IWaylandProtocol`-Ableitung anlegen.
3. In `CProtocolManager` instanziieren.

Aktuell sind über 70 Protokolle implementiert — u. a. xdg-shell, layer-shell, tablet-v2,
linux-dmabuf, linux-drm-syncobj (Explicit Sync), color-management-v1, ext-workspace,
ext-image-copy-capture, fifo-v1, commit-timing-v1, tearing-control, security-context,
ext-background-effect sowie die hyprland-eigenen (global-shortcuts, toplevel-export,
ctm-control, focus-grab, lock-notify, toplevel-mapping, input-capture, hyprland-surface).

### 4.8 Rules-Engine

`src/desktop/rule/` implementiert Window- und Layer-Rules als eigenständige Engine:

* `Rule` / `RuleWithEffects` — Bedingung + Effekt
* `matchEngine/` — `RegexMatchEngine` (re2), `BoolMatchEngine`, `IntMatchEngine`,
  `TagMatchEngine`, `WorkspaceMatchEngine`
* `windowRule/` & `layerRule/` — Applicator + Effect-Container

Damit sind Rules testbar (siehe `tests/desktop/rule/matchEngine/`) und aus Lua
strukturiert konfigurierbar.

### 4.9 Permissions & Robustheit

* **`CDynamicPermissionManager`** (`src/managers/permissions/`): Laufzeit-Abfragen für
  Screencopy, Cursor-Position, Plugin-Load, Keyboard, Input-Capture — inkl.
  Nutzer-Dialog (`ecosystem.enforce_permissions`, `hl.permission(...)`).
* **`CANRManager`**: erkennt hängende Clients („Application Not Responding") und bietet
  Terminieren/Warten an.
* **`CCrashReporter`** (`src/debug/crash/`): signal-safe Crash-Reports;
  `HYPRLAND_NO_CRASHREPORTER=1` deaktiviert ihn.
* **Safe Mode** (`--safe-mode`): startet mit Minimal-Config und Recovery-Box, wenn die
  Config kaputt ist.
* **`start-hyprland`** (`start/`): Watchdog-Prozess; Hyprland warnt beim Start, wenn es
  ohne ihn läuft.

---

## 5. Config-System: **Lua**

Das ist die größte Umstellung gegenüber älteren Hyprland-Versionen: Die Config ist
**kein hyprlang-`hyprland.conf` mehr, sondern Lua 5.5** (`~/.config/hypr/hyprland.lua`,
im Debug-Build `hyprlandd.lua`).

* Interface `Config::IConfigManager` (`src/config/ConfigManager.hpp`), Zugriff über
  `Config::mgr()`; aktuell existiert genau eine Implementierung: `CONFIG_LUA`
  (`src/config/lua/ConfigManager.cpp`).
* Bindings unter `src/config/lua/bindings/`, Objekt-Wrapper (Userdata-Metatables) unter
  `src/config/lua/objects/` (`LuaWindow`, `LuaMonitor`, `LuaWorkspace`, `LuaKeybind`,
  `LuaTimer`, `LuaNotification`, `LuaLayerSurface`, `LuaGroup`, Rules …),
  Config-Werttypen unter `src/config/lua/types/`.
* Alles hängt an der globalen Tabelle **`hl`** (`LuaBindingsRegistration.cpp`);
  `print()` wird auf den Hyprland-Logger umgebogen.

Beispiel (`example/hyprland.lua`):

```lua
hl.monitor({ output = "", mode = "preferred", position = "auto", scale = "auto" })

hl.config({
    general = {
        gaps_in = 5, gaps_out = 20, border_size = 2,
        col = {
            active_border = { colors = {"rgba(33ccffee)", "rgba(00ff99ee)"}, angle = 45 },
            inactive_border = "rgba(595959aa)",
        },
        layout = "dwindle",
    },
    decoration = { rounding = 10, shadow = { enabled = true, range = 4 } },
})

hl.env("XCURSOR_SIZE", "24")

hl.on("hyprland.start", function() hl.exec_cmd("waybar") end)
```

**Wichtige `hl.*`-Funktionen** (Auszug, generiert aus `setMgrFn`/`setFn`-Aufrufen):

| Bereich | Funktionen |
| --- | --- |
| Config | `config`, `get_config`, `device`, `monitor`, `env`, `permission`, `curve`, `animation`, `gesture` |
| Rules | `window_rule`, `layer_rule`, `workspace_rule` |
| Keybinds | `bind`, `unbind`, `submap`, `define_submap`, `get_current_submap`, `is_key_down`, `send_key_state`, `send_shortcut` |
| Events/Timer | `on`, `event`, `timer`, `signal` |
| Queries | `get_window`, `get_windows`, `get_active_window`, `get_workspace(s)`, `get_monitor(s)`, `get_monitor_at_cursor`, `get_layers`, `get_cursor_pos`, `get_loaded_plugins` |
| Aktionen | `dispatch`, `exec_cmd`, `exec_raw`, `close`, `kill`, `focus`, `move`, `resize`, `float`, `fullscreen`, `pin`, `tag`, `swap`, `toggle_special`, `lock`, `dpms`, `exit` |
| Plugins | `plugin.load` |
| Layout | `layout` (eigene Layout-Provider in Lua) |

**Sicherheitsnetze** im `CConfigManager`: eine Instruction-Watchdog-Hook
(`LUA_WATCHDOG_INSTRUCTION_INTERVAL = 10000`) plus **Timeouts pro Callback-Art** —
Reload 1500 ms, Event-Callback 50 ms, Keybind 100 ms, Timer 50 ms, Layout 50 ms,
Dispatch 100 ms, Eval 250 ms. Eine Endlosschleife in der Config friert den Compositor
also nicht ein.

Weiteres:

* `require()` wird durch eine sichere Variante ersetzt (Original als `__require`),
  damit Configs auf mehrere Dateien aufgeteilt werden können.
* **Hot Reload** über inotify (`src/config/shared/inotify/ConfigWatcher.cpp`).
* **LuaLS-Stubs**: `meta/generateLuaStubs.py` erzeugt `meta/hl.meta.lua` bei jedem Build
  (CMake-Target `generate-lua-stubs`, Prüf-Target `check-lua-stubs`). **Wer Bindings
  ändert, muss die Stubs mitgenerieren** — sonst schlägt `check-lua-stubs` fehl.
* Config-Fehler landen im `ErrorOverlay` (`src/errorOverlay/`) statt in einem Crash.

---

## 6. IPC

Zwei Unix-Sockets unter `$XDG_RUNTIME_DIR/hypr/$HYPRLAND_INSTANCE_SIGNATURE/`:

| Socket | Datei | Zweck |
| --- | --- | --- |
| **Socket1** | `.socket.sock` | Request/Response — das, was `hyprctl` spricht |
| **Socket2** | `.socket2.sock` | Event-Stream (`event>>data`) — für Bars, Skripte |

**Socket1** (`src/ipc/s1/`): `CSocket1::dispatch()` parst Flags (`/j` JSON, `/r`,
`/a`, `--follow`, Batch mit `;`) und routet auf registrierte `SCommand`s
(`COMMAND_MATCH_EXACT` oder `_PREFIX`). Antworten können ein `SP<CPromise<std::string>>`
sein (asynchron) und im `REPLY_MODE_FOLLOW` offen bleiben (z. B. `rollinglog --follow`).

Kommandos in `src/ipc/s1/Commands.cpp` — u. a. `clients`, `monitors`, `workspaces`,
`layers`, `devices`, `binds`, `activewindow`, `dispatch`, `keyword`/`getoption`,
`reload`, `notify`, `getprop`, `setprop`, `splash`, `systeminfo`, `version`,
`configerrors`, `rollinglog`, `globalshortcuts`, `plugin`, `eval`/`repl`,
`reloadshaders`, `switchxkblayout`, `setcursor`, `dismissnotify`.

Plugins registrieren eigene Kommandos via `HyprlandAPI::registerHyprCtlCommand()`.

---

## 7. Plugin-System

`src/plugins/PluginAPI.hpp` — `HYPRLAND_API_VERSION "0.1"`.

> **Keine ABI-Stabilität.** C++-Objekte werden über die Grenze gereicht; Plugins müssen
> mit demselben Compiler und idealerweise auf derselben Maschine gebaut werden.
> `__hyprland_api_get_hash()` erzwingt Commit-Gleichheit.

Pflicht-Exports eines Plugins:

```cpp
APICALL EXPORT std::string PLUGIN_API_VERSION() { return HYPRLAND_API_VERSION; }
APICALL EXPORT PLUGIN_DESCRIPTION_INFO PLUGIN_INIT(HANDLE handle) { ... }
APICALL EXPORT void PLUGIN_EXIT() { ... }   // optional
```

Was `HyprlandAPI` bietet: `addDispatcherV2`, `addConfigValueV2`, `addLuaFunction` /
`removeLuaFunction`, `addEvent` / `removeEvent`, `addTiledAlgo` / `addFloatingAlgo`,
`addWindowDecoration`, `registerHyprCtlCommand`, `createFunctionHook` /
`removeFunctionHook`, `findFunctionsByName`, `invokeHyprctlCommand`, `addNotificationV2`,
`reloadConfig`, `getHyprlandVersion`.

Mit `[[deprecated]]` markiert (Altlasten der hyprlang-Ära): `addConfigValue`,
`addConfigKeyword`, `getConfigValue`, `registerCallbackDynamic`, `unregisterCallback`,
`addLayout`/`removeLayout`, `addDispatcher`, `getFunctionAddressFromSignature`.

**Function-Hooking** (`HookSystem.cpp`) nutzt `udis86` zum Disassemblieren und
Trampolin-Bau — deshalb ist LTO im Build explizit deaktiviert (`-fno-lto`).

Header-Installation für Plugin-Entwicklung:

```bash
make all && sudo make installheaders
```

Ein vollständiges Beispiel-Plugin liegt in `hyprtester/plugin/` — dort sieht man auch
den Trick `#define private public` um Interna für Tests zugänglich zu machen.

`hyprpm/` ist der offizielle Plugin-Manager (klont, baut, lädt Plugins;
Header-Version-Check gegen den laufenden Compositor).

---

## 8. Tests

### 8.1 Unit-Tests (GTest) — `tests/`

Nur im Debug-/Testing-Build (`BUILD_TESTING` oder `-DWITH_TESTS=ON`). Sie linken gegen
`hyprland_lib` (die gesamte Codebase als Static Library — genau dafür ist der Split
`hyprland_lib` / `Hyprland`-Executable da) und laufen mit `--coverage`.

```bash
make debug
./build/hyprland_gtests          # oder: ctest --test-dir build
```

Abgedeckt: `config/lua/*`, `config/shared/*`, `desktop/rule/matchEngine/*`,
`desktop/Reserved`, `event/EventBusCustomEvent`, `keybinds/*`, `helpers/*`
(Color, Math, Format, Expression, DamageRing, TransferFunction, …), `render/`, `state/`.

### 8.2 Integrationstests — `hyprtester/`

Startet die gebaute Hyprland-Binary **headless**, lädt ein Test-Plugin und fährt
Szenarien über hyprctl + echte Wayland-Clients.

```bash
make test
# entspricht:
./build/hyprtester/hyprtester -c hyprtester/test.lua \
    -b ./build/Hyprland -p hyprtester/plugin/hyprtestplugin.so [TESTFILTER]
```

Laufzeit-Abhängigkeiten der Tests: `kitty`, `xeyes`. Test-Gruppen in
`hyprtester/src/tests/`: `main/` (animations, colors, drag, dwindle, exec, focus,
gestures, groups, hyprctl, keybinds, layer, layout, layout_custom, lua_config …),
`clients/` (eigene Wayland-Testclients in `hyprtester/clients/`), `misc/`.

### 8.3 CI (`.github/workflows/`)

| Workflow | Prüft |
| --- | --- |
| `ci.yaml` → `gcc` | Build auf Arch mit `CFLAGS=-Werror CXXFLAGS=-Werror make nopch` |
| `ci.yaml` → `clang-format` | Formatierung (`clang-format-check.sh`) |
| `nix-ci.yml` / `nix-test.yml` | Nix-Build + **Test-VM**: prüft `exit_status` (hyprtester) *und* `exit_status_gtests` |
| `security-checks.yml`, `codeownersplus.yml`, `labeler.yml`, `vouch-prs.yml` | Security, Reviewer-Zuordnung, Labels, PR-Vouching |

**Vor dem Push lokal**: `make format-check` (bzw. `make format-fix`) und `make test`.

---

## 9. Code-Style & Konventionen

Verbindlich ist `AGENTS.md` im Repo-Root plus `.clang-format` und `.clang-tidy`.

**Naming**

```cpp
class  CMyClass;      // C-Präfix
struct SMyStruct;     // S-Präfix
class  IMyInterface;  // I-Präfix
enum   eMyEnum : uint8_t { MY_VALUE = 0 };
int    m_variable;    // Member von Klassen (nicht von structs)
g_pFoo                // globale Instanz (alter Stil)
```

**Regeln, die im Review am häufigsten anschlagen**

* Formatierung: `clang-format` mit dem Repo-`.clang-format` (Spalten-Alignment!).
* Ein-Zeilen-`if`/`else` **ohne** Klammern (gilt nur für if/else, nicht für Schleifen).
* Keine Funktionskörper in Headern, wo vermeidbar. Vorwärtsdeklaration statt `#include`.
* Guard-Style bevorzugen: `if (!cond) continue;` / `return;` statt tiefer Verschachtelung.
* Includes in Headern **relativ**: `#include "../a/b.hpp"`, nicht `"a/b.hpp"`
  (Ausnahme: generierte Protokoll-Header).
* Trailing Comma in Brace-Listen; `;` in leeren Funktionskörpern (fürs Formatting).
* **Verboten**: `using namespace std;`, uninitialisierte Primitives.
* **Vermeiden**: C-Stdlib, `malloc`/`free`, rohe Zeiger (nutze `SP/WP/UP`),
  C-Style-Casts (nutze `rc<>/sc<>/cc<>`), `namespace {}` für lokale Funktionen
  (nutze `static`).
* Observer-Pattern über hyprutils-Signals statt Polling; klassische OOP-Patterns
  (Strategy, Singleton, Proxy) wo passend; SRP beachten.
* Tests schreiben, wo Unit- oder Integrationstests es hergeben.

**Config-Änderungen** (neue/entfernte Optionen) brauchen einen **separaten Wiki-PR**.
Stilles Ändern des Verhaltens einer bestehenden Option ist **nicht erlaubt** —
stattdessen deprecaten (vgl. Commit `24e23ca4 config: deprecate special_scale_factor`).

---

## 10. Debugging

| Werkzeug | Wie |
| --- | --- |
| **Log** | `Log::logger->log(Log::DEBUG, "fmt {}", x)`; in Protokollen `LOGM(...)`. Log-Datei im Instance-Verzeichnis unter `$XDG_RUNTIME_DIR/hypr/<signature>/`. Live: `hyprctl rollinglog --follow` |
| **Debug-Overlay** | `hl.config({ debug = { overlay = true } })` — FPS/Frame-Timings pro Monitor (`src/debug/Overlay.cpp`) |
| **Damage-Tracking sichtbar** | `debug.damage_blink` / `damage_tracking` |
| **Crash-Report** | automatisch bei SIGSEGV/SIGABRT; abschaltbar mit `HYPRLAND_NO_CRASHREPORTER=1` |
| **ASan** | `make asan` (nur in der TTY, baut Wayland statisch mit ASan) oder `-DWITH_ASAN=ON` |
| **Tracy** | `-DUSE_TRACY=ON` (+ `-DUSE_TRACY_GPU=ON`); Makros in `src/debug/TracyDefines.hpp` |
| **Flamegraph** | `debug-tools/flamegraph.sh` |
| **Lua-REPL** | `hyprctl repl` / `hyprctl eval "<lua>"` — Config-State live inspizieren |
| **Config prüfen** | `Hyprland --verify-config` |

Relevante Environment-Variablen: `HYPRLAND_NO_CRASHREPORTER`, `HYPRLAND_NO_RT`
(kein Realtime-Scheduling — beim Debuggen sinnvoll), `HYPRLAND_NO_SD_VARS`,
`HYPRLAND_NO_SD_NOTIFY`, `HYPRLAND_INSTANCE_SIGNATURE`.

`example/launch.json` enthält eine fertige VS-Code-Debug-Konfiguration.

---

## 11. Beitragen

1. **Vouching**: PRs von unbekannten Accounts werden **automatisch geschlossen**
   (`vouch-prs.yml`, `.github/pull_request_template.md`). Erst die
   [PR Guidelines](https://wiki.hypr.land/Contributing-and-Debugging/PR-Guidelines/)
   lesen und den Vouch-Prozess durchlaufen.
2. Branch von `main`, kleine fokussierte Commits.
3. **Commit-/PR-Titel-Konvention** (siehe `git log`): `bereich: kurze beschreibung`,
   z. B. `input/seat: check HID caps directly for focus enters`,
   `monitor: fix layer arrangement on layout changes`.
4. Lokal grün bekommen: `make format-check`, `make debug`, `./build/hyprland_gtests`,
   `make test`.
5. Bei neuen/geänderten Config-Optionen: **separater PR im Wiki-Repo** und im
   Hyprland-PR verlinken.
6. Bei geänderten Lua-Bindings: Stubs regenerieren (`check-lua-stubs` muss grün sein).
7. Review-Kriterien laut `AGENTS.md`: Korrektheit, keine Regressionen, Performance
   (keine algorithmischen Verschlechterungen in Hot Paths), API-Stabilität,
   Lesbarkeit, Testabdeckung.

Reviewer werden über `codeowners.toml` / `.codeowners` zugeordnet.
Issue-Regeln stehen in `docs/ISSUE_GUIDELINES.md`.

---

## 12. Einstiegspunkte zum Lernen

Empfohlene Lesereihenfolge, wenn man den Code zum ersten Mal aufmacht:

1. `src/main.cpp` → `src/Compositor.cpp::initServer/initManagers` — **wie startet das Ding?**
2. `src/managers/eventLoop/EventLoopManager.hpp` — **wie läuft das Ding?**
3. `src/event/EventBus.hpp` — **wie hängt alles zusammen?** (bester Überblick über die
   Domäne in einer einzigen Datei)
4. `src/desktop/DesktopTypes.hpp` + `src/desktop/view/View.hpp` + `Window.hpp` —
   **was ist ein Fenster?**
5. `src/layout/LayoutManager.hpp` → `space/Space.hpp` → `algorithm/Algorithm.hpp` —
   **wie wird gekachelt?**
6. `src/render/Renderer.hpp` + `src/render/pass/Pass.hpp` — **wie wird gezeichnet?**
7. `src/protocols/WaylandProtocol.hpp` + ein kleines Protokoll wie
   `src/protocols/SinglePixel.cpp` — **wie spricht man Wayland?**
8. `src/config/lua/bindings/LuaBindingsRegistration.cpp` — **wie kommt Config rein?**

Gute erste Aufgaben:

* Ein neuer **hyprctl-Command** in `src/ipc/s1/Commands.cpp` (klein, isoliert, testbar
  über `hyprtester/src/tests/main/hyprctl.cpp`).
* Eine neue **`hl.*`-Lua-Query** in `src/config/lua/bindings/LuaBindingsQuery.cpp`
  (+ Stub-Regenerierung + Unit-Test).
* Eine **Match-Engine-Erweiterung** in `src/desktop/rule/matchEngine/` — dort gibt es
  bereits saubere GTest-Abdeckung als Vorlage.
* Ein **kleines Wayland-Protokoll** implementieren (staging-Protokolle sind gute
  Kandidaten).
* Issues mit Label *good first issue* im Upstream-Tracker.

---

## 13. Referenzen

* Repo: <https://github.com/hyprwm/Hyprland>
* Wiki (Nutzer + Contributor): <https://wiki.hypr.land>
* Contributing & Debugging: <https://wiki.hypr.land/Contributing-and-Debugging/>
* Plugin-Entwicklung: <https://wiki.hypr.land/Plugins/Development/>
* Aquamarine: <https://github.com/hyprwm/aquamarine>
* Hyprutils: <https://github.com/hyprwm/hyprutils>
* hyprwayland-scanner: <https://github.com/hyprwm/hyprwayland-scanner>
* hyprland-protocols: <https://github.com/hyprwm/hyprland-protocols>
* Wayland-Protokolle: <https://gitlab.freedesktop.org/wayland/wayland-protocols>
* Im Repo: `AGENTS.md` (Style + Review), `docs/ISSUE_GUIDELINES.md`, `SECURITY.md`,
  `CODE_OF_CONDUCT.md`

---

[Zurück zur Übersicht](../Home.md)
