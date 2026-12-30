# PulseBench

PulseBench is an open-source benchmark of 16 desktop UI frameworks (Iced, Slint, Rustolonia, AwAUI, GPUI, NSH, egui, Rune, FerroUI, CUI, BUI, Dioxus, Floem, Freya, Jalium.UI and zgui) implementing the same desktop application. It compares startup, resource usage, responsiveness, rendering and UI quality to help developers choose the right framework for cross-platform desktop applications.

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

Overall and UI, UX and controls rankings reflect hands-on assessment across the tested implementations. Controls, layout, visual feedback, Fluent styling, smoothness, customization and development experience informed the UI assessment. Shared ranks are ties; these are not calculated benchmark scores.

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
| File managers | File browsing, transfer and multi-pane navigation | GPUI, NSH, Iced, Rustolonia |
| System utilities | Backup, sync, settings, devices, remote access | Iced, Rustolonia, NSH |
| Personal productivity | Notes, Markdown, tasks, calendars, organizers | Rustolonia, Iced, GPUI |
| Communication | Email, chat, RSS, AI clients | Rustolonia, Iced, GPUI |
| Business software | POS, inventory, CRM, ERP, finance | Rustolonia, AwAUI, FerroUI |
| Developer tools | IDE, Git, SQL, API, terminal, SSH, debuggers | GPUI, Rustolonia, Iced, egui |
| Cloud and infrastructure | Containers, VMs, DevOps, observability | Iced, Rustolonia, GPUI, egui |
| Creative applications | Media tools, DAW, CAD, GIS frontends | egui, GPUI, Rustolonia |
| Scientific and industrial | Plots, simulation, laboratory tools, HMI | Slint, egui, Rustolonia |
| Game and engine tools | Inspectors, asset browsers, debug panels | egui, GPUI, Slint |
| AI workstations | Inference, training, agents, model management | Iced, Rustolonia, GPUI |
| Large desktop suites | Office, spreadsheets, ERP, multi-pane systems | Rustolonia, GPUI, Iced |

### Native and hybrid applications

For native AI or mail clients, use Iced, Rustolonia or GPUI with authorized service APIs. A website wrapper needs a maintained webview such as WebView2 or Wry; it still incurs browser-engine costs. Keep network, database, AI, simulation and media work off the UI thread.

## Conclusions

### Pros and cons of each framework

| Framework | Pros | Cons |
| --- | --- | --- |
| Iced | Fast hands-on launch; lowest measured launch RAM; lean active and tray footprint; cross-platform custom UI. | Advanced controls and custom styling take effort; scrolling latency needs tuning. |
| Rustolonia | Rich Avalonia controls, polished interface, compact executable, responsive UI under load. | Higher active memory than Iced; Rust and .NET packaging and interop add complexity. |
| AwAUI | Low measured CPU during active use; fast interactions and broad controls; strong overall usability. | Higher active RAM than the first two choices; young ecosystem; text rendering defects in the tested build. |
| GPUI | Strong custom editors and multi-pane interfaces; responsive under load; low launch memory. | Custom controls may need additional development; Windows accessibility requires validation. |
| NSH | Mature-looking controls, smooth workloads, low CPU and strong background behavior. | Slower measured warm readiness; selection highlighting needed attention in the tested build. |
| egui | Great interaction and control flexibility; rapid development of inspectors and visualization tools. | Higher active RAM, commit and reported GPU allocation in this build. |
| Slint | Excellent active-memory efficiency, smooth scroll pacing; suitable for constrained devices. | Slow page switching in this implementation; complex desktop workflows can require custom integration. |
| Rune | Fast warm readiness; GPU-native custom UI and animations. | Higher active memory; slow page and theme switches in this build. |
| BUI | Compact executable and a lightweight interface for prototypes. | Scroll progress was not confirmed; smaller control ecosystem. |
| FerroUI | High-quality Fluent-style appearance, responsive controls and Windows-oriented UX. | Relatively large executable and active RAM footprint. |
| CUI | Smallest executable; fast page switching. | Native C/FFI safety boundary, reported bugs and high active CPU. |
| Jalium.UI | Rich Windows-style controls and flexible layouts. | High active RAM and peak commit; less suitable on constrained hardware. |
| Floem | Reactive architecture for custom desktop interfaces. | Visible loading glitches and lag; high active RAM and commit. |
| Freya | Reactive custom interfaces and modest measured active CPU. | Recurring background CPU activity; tested experience and control maturity fall short of the leading options. |
| Dioxus | Familiar web-based development model and hybrid UI. | WebView2 overhead, high memory retention, and a pronounced scroll stall in the tested build. |
| zgui | GPU-rendered tooling and debug-interface potential. | Slow startup, high active RAM and commit; the tested experience is not ready for general recommendation. |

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
