# PulseBench

PulseBench is an open-source benchmark of 16 desktop UI frameworks (Iced, Rustolonia, AwAUI, GPUI, NSH, egui, Slint, Rune, FerroUI, CUI, BUI, Dioxus, Floem, Freya, Jalium.UI and zgui) implementing the same desktop application. It compares startup, resource usage, responsiveness, rendering and UI quality to help developers choose the right framework for cross-platform desktop applications.

![PulseBench benchmark overview](assets/visuals/01-overview.svg)

The overview highlights the separately reported Iced first-run time of 300 ms and NSH first-scroll response of 11 ms, alongside Slint’s 11.6 MB average heavy-use memory and AwAUI’s 0.9% average heavy-use CPU. These are individual results, not overall rankings.

[Full benchmark report (PDF)](docs/PulseBench_Final_Report.pdf) · [Download executables](../../releases) · [Application screenshots](#application-screenshots)

**Overall recommendations:**

1. **Iced** — lightweight, responsive desktop applications.
2. **Rustolonia** — polished, control-rich applications.
3. **AwAUI** — efficient CPU use and modern, rich interfaces.

## Contenders (16)

| Toolkit | Language | Graphics backend |
| --- | --- | --- |
| [Iced](https://iced.rs/) | Rust | CPU (tiny-skia) |
| [Slint](https://slint.dev/) | Rust | CPU (software) |
| [Rustolonia](https://github.com/Devolutions/rustolonia) | Rust and .NET | CPU (tiny-skia) |
| [AwAUI](https://github.com/AwAUI/AwAUI) | C# | Direct3D 11 |
| [GPUI](https://gpui.rs/) ([GPUI Kit](https://gpui-kit.com/)) | Rust | Direct3D 11 |
| [NSH](https://nsh.dev/) | Rust | Direct3D 11 |
| [egui](https://www.egui.rs/) | Rust | Direct3D 12 / OpenGL |
| [Rune](https://github.com/anomalyco/rune) | Rust | Direct3D 12 |
| [FerroUI](https://github.com/wieslawsoltes/FerroUI) | Rust | Direct3D 11 |
| [CUI](https://yappologistic.github.io/CUI/) ([CUI-RS](https://github.com/Inokinoki/cui-rs)) | Rust and C | OpenGL |
| [BUI](https://github.com/ppmpreetham/BUI) | Rust | Direct3D 11 |
| [Dioxus](https://dioxuslabs.com/) | Rust | WebView2 |
| [Floem](https://lap.dev/floem/) | Rust | Direct3D 12 |
| [Freya](https://freyaui.dev/) | Rust | OpenGL |
| [Jalium.UI](https://github.com/VeryJokerJal/Jalium.UI) | C# | Direct3D 12 |
| [zgui](https://zgui.zortax.de/) | Rust | Direct3D 12 / OpenGL |

## The benchmark application

PulseBench Workbench combines searchable notes, Markdown editing and live preview, task management, a sortable 10,000-row data list, Fluent controls, themes, window effects and system tray support. Each implementation uses the same Rust core and test data, providing a realistic mix of everyday interaction, data-heavy views and background behavior.

## Test environment and method

Windows 11, Intel Core i5 (8th generation), 8 GB RAM, NVIDIA GeForce MX150 (2 GB), 60 Hz display at 125% scaling, release builds.

Ten warm launches per app, first run with an empty data folder, scrolling, typing, page and theme changes, three minutes of heavy work, correctness checks, and launch/idle/taskbar/tray/restore captures with all 16 apps running together. Hands-on evaluation covers startup, responsiveness, controls and appearance. Resident memory snapshots and workload averages represent different conditions; neither is a composite speed score.

## Quick start

Requires [Rust](https://rust-lang.org/), [PowerShell 7](https://learn.microsoft.com/en-us/powershell/) (Windows) or Bash (macOS and Linux), [.NET 11 SDK](https://dotnet.microsoft.com/en-us/) for the .NET builds, and the [NSH CLI](https://nsh.dev/docs/installation/) for NSH.

| Action | Windows | macOS and Linux |
|---|---|---|
| Build apps | `./build.ps1` | `./build.sh` |
| Run tests | `./test.ps1` | `./test.sh` |
| Build selected apps | `./build.ps1 -Only iced,slint` | `./build.sh iced slint` |
| Run benchmarks | `./test.ps1 -Suite Bench` | — |
| Heavy workload | `./test.ps1 -Suite Heavy` | — |
| Hub scenarios | `./test.ps1 -Suite Hub` | — |

**Windows-only:** hub scenarios, benchmarks and heavy workload. They drive each app through Windows UI Automation and read Win32 and DWM state, so `test.sh` runs unit tests only and reports the rest as skipped. AwAUI and Jalium.UI also build only on Windows. Reports are saved to `results/bench/<run-id>/`.

## Benchmark results

### Resource efficiency

![Resource efficiency](assets/visuals/02-resource-efficiency-map.svg)

The map compares average CPU and RAM under heavy use, with bubble area representing executable size. Iced and Slint use little memory; GPUI and NSH balance CPU and RAM, while AwAUI has low CPU consumption but a larger active memory footprint. Rustolonia trades higher memory use for a richer interface.

### Performance comparison

![Performance comparison](assets/visuals/03-performance-fingerprint.svg)

Read each row across seven measurements: executable size, launch and settled tray memory, warm startup, active CPU and RAM, and UI-thread latency. Color indicates relative position within a column, not a weighted score. Iced is consistently lean, Rustolonia responds quickly under load, and AwAUI combines efficient CPU use with strong interaction latency.

### Executable size and launch memory

![Executable size and launch memory](assets/visuals/04-size-and-launch.svg)

CUI has the smallest executable at 2.6 MB, followed by Rustolonia at 3.9 MB. Iced has the lowest immediate launch memory at 14.2 MB, followed by CUI at 17.1 MB and GPUI at 20.4 MB. Executable sizes do not include separate dependencies.

### CPU and memory during heavy use

![CPU and memory during heavy use](assets/visuals/05-heavy-use.svg)

Slint averages 11.6 MB and Iced 16.1 MB of RAM. AwAUI averages 0.9% CPU with 106.9 MB of RAM, while GPUI and NSH combine low CPU use (1.8% and 1.7%) with moderate memory. Rustolonia averages 73 MB with 0.2 ms heavy-use UI-thread p95; Dioxus and Jalium.UI have substantially larger active memory footprints.

### Memory lifecycle

![Memory lifecycle](assets/visuals/06-memory-lifecycle.svg)

Across the ten launch, idle, minimization and restore states, Iced reaches 0.1 MB after extended open and tray idle; Rustolonia reaches 0.2 MB in both states. AwAUI shows 1.2 MB after tray restore. NSH also shows low residency after minimization. Iced, Rustolonia, AwAUI and NSH showed 0% CPU in the settled tray sample, while Freya repeatedly registered background CPU and Dioxus retained more memory. These snapshots complement the active-use results.

### Scrolling and UI responsiveness

![Scrolling and UI responsiveness](assets/visuals/07-responsiveness.svg)

NSH’s reported follow-up scroll response is 11 ms; AwAUI records 15.6 ms to the first scroll change and a 38 ms theme switch. Rustolonia records 0.4 ms UI-thread p95 during scrolling. The chart separates input response, page changes, theme changes and UI-thread latency; visual update rates are not display FPS.

## Overall rankings and tiers

Overall and UI, UX and controls rankings reflect hands-on assessment across the tested implementations. Controls, layout, visual feedback, Fluent styling, smoothness, customization and development experience informed the UI assessment. Shared ranks are ties.

| Rank | Overall | UI, UX and controls |
| --- | --- | --- |
| 1 | Iced | GPUI and NSH |
| 2 | Rustolonia | Rustolonia and egui |
| 3 | AwAUI | Rune |
| 4 | GPUI and NSH | FerroUI |
| 5 | egui and Slint | AwAUI and Jalium.UI |
| 6 | Rune and BUI | Slint |
| 7 | FerroUI | Iced |
| 8 | CUI and Jalium.UI | CUI and BUI |
| 9 | Floem, Freya and Dioxus | Floem, Freya and Dioxus |
| 10 | zgui | zgui |

### Overall tiers

| Tier | Frameworks |
| --- | --- |
| Leading | Iced, Rustolonia, AwAUI |
| Excellent | GPUI, NSH |
| Great | egui, Slint, Rune, BUI |
| Good | FerroUI |
| Conditional | CUI, Jalium.UI, Floem, Freya, Dioxus, zgui |

## Framework recommendations by application type

Candidates are listed in recommendation order, from primary to alternatives.

| Application type | Examples | Recommended candidates |
| --- | --- | --- |
| Tiny utilities | Clipboard, timer, calculator, launcher, tray tools | Iced, Slint, Rustolonia |
| File managers | File browsing, transfer and multi-pane navigation | GPUI, NSH, Iced, Rustolonia, AwAUI |
| System utilities | Backup, sync, settings, devices, remote access | Iced, Rustolonia, NSH, AwAUI |
| Personal productivity | Notes, Markdown, tasks, calendars, organizers | Rustolonia, Iced, GPUI, AwAUI |
| Communication | Email, chat, RSS, AI clients | Rustolonia, Iced, GPUI, AwAUI |
| Business software | POS, inventory, CRM, ERP, finance | Rustolonia, AwAUI, FerroUI |
| Developer tools | IDE, Git, SQL, API, terminal, SSH, debuggers | GPUI, Rustolonia, Iced, egui, AwAUI |
| Cloud and infrastructure | Containers, VMs, DevOps, observability | Iced, Rustolonia, GPUI, egui, AwAUI |
| Creative applications | Media tools, DAW, CAD, GIS frontends | egui, GPUI, Rustolonia |
| Scientific and industrial | Plots, simulation, laboratory tools, HMI | Slint, egui, Rustolonia |
| Game and engine tools | Inspectors, asset browsers, debug panels | egui, GPUI, Slint |
| AI workstations | Inference, training, agents, model management | Iced, Rustolonia, GPUI, AwAUI |
| Large desktop suites | Office, spreadsheets, ERP, multi-pane systems | Rustolonia, GPUI, Iced, AwAUI |

### Native and hybrid applications

For native AI or mail clients, use Iced, Rustolonia or GPUI with authorized service APIs. A website wrapper needs a maintained webview such as WebView2 or Wry; it still incurs browser-engine costs. Keep network, database, AI, simulation and media work off the UI thread.

## Conclusions

### Pros and cons of each framework

| Framework | Pros | Cons |
| --- | --- | --- |
| Iced | <ul><li>Fast startup (300 ms first run) and low launch memory (14.2 MB).</li><li>Lean under heavy use (16.1 MB average RAM); tiny settled tray footprint.</li><li>Elm-style state and messages; async tasks and GPU or software rendering.</li></ul> | <ul><li>Custom controls and polished desktop styling require additional work.</li><li>Rebuilding views after state changes can add cost in large, frequently updated interfaces.</li><li>Scrolling latency needed tuning in the tested app.</li></ul> |
| Rustolonia | <ul><li>Rich Avalonia control set for conventional desktop interfaces.</li><li>Small 3.9 MB executable (excluding separate dependencies).</li><li>Responsive under load: 0.2 ms UI-thread p95 in the heavy-use test.</li></ul> | <ul><li>Higher active memory than Iced (73 MB average under heavy use).</li><li>Rust-to-.NET interop and platform-specific NativeAOT packaging add build and deployment complexity.</li></ul> |
| AwAUI | <ul><li>Lowest reported average heavy-use CPU (0.9%); fast scroll response (15.6 ms).</li><li>C# NativeAOT support, self-drawn controls, CSS styling and built-in developer tools.</li><li>Data grids, charts and Fluent components support complex desktop interfaces.</li></ul> | <ul><li>Averaged 106.9 MB RAM during heavy use; more than Iced and Rustolonia.</li><li>Young framework with less established production adoption than mature .NET UI stacks.</li><li>Text overflow and rendering issues observed in the tested implementation.</li></ul> |
| GPUI | <ul><li>Strong GPU-rendered custom interfaces; used by the Zed editor.</li><li>GPUI Kit supplies reusable controls for multi-pane desktop applications.</li><li>Responsive under load with low measured launch memory (20.4 MB).</li></ul> | <ul><li>Core GPUI relies on explicit change notifications; large views require careful caching and state boundaries.</li><li>Advanced controls may depend on companion libraries or custom implementation.</li><li>Standalone API changes and documentation gaps can increase maintenance work.</li></ul> |
| NSH | <ul><li>Fast first-scroll response (11 ms) in the follow-up test.</li><li>Low heavy-use CPU (1.7%) and low memory residency after minimization.</li><li>Rust-first components, signals, virtualized lists and platform-specific rendering.</li></ul> | <ul><li>Warm readiness was slower in the tested build.</li><li>Selection highlighting required attention in the Workbench implementation.</li></ul> |
| egui | <ul><li>Direct Rust immediate-mode API enables rapid development of interactive tools.</li><li>Built-in controls, companion plotting libraries and extensive styling options.</li><li>Smooth scrolling and responsive interactions in hands-on testing.</li></ul> | <ul><li>Complex layouts and highly customized widgets take more work than simple tool interfaces.</li><li>Large non-virtualized lists can be expensive to lay out on each requested frame.</li><li>Higher active memory and GPU allocation in the tested build.</li></ul> |
| Slint | <ul><li>Lowest average heavy-use RAM (11.6 MB).</li><li>Smooth scroll pacing; well suited to resource-constrained and embedded interfaces.</li><li>Declarative markup separates UI presentation from application logic.</li></ul> | <ul><li>Separate markup language and generated Rust bindings add a learning step.</li><li>Slow page switching in the tested implementation.</li></ul> |
| Rune | <ul><li>Own GPU renderer, text system, layout engine and spring animations.</li><li>Strong custom visual design and fast warm readiness in the benchmark.</li><li>Shared design system across supported platforms.</li></ul> | <ul><li>Young framework; platform integration and control coverage need validation for production.</li><li>Higher active RAM and slower page and theme changes in the tested build.</li></ul> |
| BUI | <ul><li>Compact 9.5 MB executable.</li><li>CSS-style composition and GPU or software rendering options.</li><li>Supports custom drawing and familiar component syntax.</li></ul> | <ul><li>CSS behavior is not identical to a browser; some layout rules are simplified.</li><li>Smaller ecosystem and less established production history.</li></ul> |
| FerroUI | <ul><li>Strong Fluent-style interface and high-quality visual presentation.</li><li>Styled properties, bindings and extensive reusable controls.</li><li>Supports declarative Rust and compiled XAML approaches.</li></ul> | <ul><li>Relatively large 52 MB executable and higher active RAM in PulseBench.</li></ul> |
| CUI | <ul><li>Smallest executable in this test (2.6 MB).</li><li>Fast page switching and lightweight C-based native rendering without a browser runtime.</li><li>Broad control catalog.</li></ul> | <ul><li>Rust bindings do not eliminate memory-safety risks in the underlying C code.</li><li>Input and interaction bugs were observed during testing.</li><li>High active CPU for the tested workload.</li></ul> |
| Jalium.UI | <ul><li>Rich Windows-style controls and flexible layouts.</li><li>Familiar .NET approach for conventional desktop applications.</li></ul> | <ul><li>High active RAM and peak committed memory in the benchmark.</li><li>54 MB executable; the tested implementation is Windows-only.</li></ul> |
| Floem | <ul><li>Fine-grained signals let individual views respond to state changes.</li><li>Virtual lists, Flexbox and Grid layout; multiple rendering backends.</li></ul> | <ul><li>Visible lag and rendering glitches in the tested implementation.</li><li>High active RAM and commit in PulseBench.</li><li>The evolving API can introduce breaking changes.</li></ul> |
| Freya | <ul><li>Reactive native UI with Skia rendering.</li><li>Low active CPU in the tested workload.</li><li>Supports custom components and flexible layouts.</li></ul> | <ul><li>Recurring CPU activity while idle in the tested build.</li><li>Control coverage and visual polish of the tested app fell behind leading contenders.</li></ul> |
| Dioxus | <ul><li>React-style components in Rust, HTML/CSS skills and live hot reload.</li><li>Can share UI code across web, mobile and desktop applications.</li></ul> | <ul><li>WebView2 adds browser-engine overhead to the tested desktop build.</li><li>High retained memory and a pronounced scroll stall in PulseBench.</li></ul> |
| zgui | <ul><li>Fine-grained signals, retained layout and CSS styling without a browser.</li><li>Incremental rendering designed to limit redraws to changed areas.</li></ul> | <ul><li>API is not yet stable.</li><li>Slow startup and high active RAM and commit in the tested build.</li><li>Hands-on UI experience fell below the leading contenders.</li></ul> |

Results apply to these Windows release builds and the tested hardware. Before production, validate macOS and Linux separately, larger lists and documents, sustained CPU and memory, keyboard and screen-reader accessibility, DPI scaling, and packaging.

## Application screenshots

All 16 original Windows screenshots show the running Workbench implementations. The captured views differ by framework; they illustrate the interface rather than a controlled visual comparison. Click any screenshot to view its original PNG.

### Iced

[![Iced — Notes editor with live Markdown preview](assets/screenshots/iced.png)](assets/screenshots/iced.png)

### Slint

[![Slint — Controls and accessibility](assets/screenshots/slint.png)](assets/screenshots/slint.png)

### Rustolonia

[![Rustolonia — Data list](assets/screenshots/rustolonia.png)](assets/screenshots/rustolonia.png)

### AwAUI

[![AwAUI — Notes editor and preview](assets/screenshots/awaui.png)](assets/screenshots/awaui.png)

### GPUI

[![GPUI — Notes editor and preview](assets/screenshots/gpui.png)](assets/screenshots/gpui.png)

### NSH

[![NSH — Notes editor and preview](assets/screenshots/nsh.png)](assets/screenshots/nsh.png)

### egui

[![egui — Data list](assets/screenshots/egui.png)](assets/screenshots/egui.png)

### Rune

[![Rune — Task list](assets/screenshots/rune.png)](assets/screenshots/rune.png)

### FerroUI

[![FerroUI — Appearance settings](assets/screenshots/ferroui.png)](assets/screenshots/ferroui.png)

### CUI

[![CUI — Notes editor and preview](assets/screenshots/cui.png)](assets/screenshots/cui.png)

### BUI

[![BUI — Data list](assets/screenshots/bui.png)](assets/screenshots/bui.png)

### Dioxus

[![Dioxus — Task list](assets/screenshots/dioxus.png)](assets/screenshots/dioxus.png)

### Floem

[![Floem — Notes editor and preview](assets/screenshots/floem.png)](assets/screenshots/floem.png)

### Freya

[![Freya — Data list](assets/screenshots/freya.png)](assets/screenshots/freya.png)

### Jalium.UI

[![Jalium.UI — Controls](assets/screenshots/jalium-ui.png)](assets/screenshots/jalium-ui.png)

### zgui

[![zgui — Task list](assets/screenshots/zgui.png)](assets/screenshots/zgui.png)


## License

[MIT](LICENSE), except BUI’s implementation and executable, which are GPL-3.0-or-later. Vendored components retain their respective licenses.
