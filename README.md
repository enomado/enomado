## Hi, I'm Ivan (`enomado`)

Rust engineer. I build things that touch real hardware and real physics: motion control
firmware, measurement rigs, geometry and numerics, and the desktop UIs that drive them.

Most of what's here follows the same pattern — a `no_std` firmware crate for the MCU, plus
host-testable crates holding the math, so the hard parts can be tested without a scope on the bench.

---

### Motion control & firmware

| | |
|---|---|
| **[lathe](https://github.com/enomado/lathe)** | Electronic leadscrew for a manual metal lathe — STM32F411CE / RTIC firmware, plus host-testable motion-profile and gear-geometry crates. Threading, feeds, gear hobbing. |
| **[windings](https://github.com/enomado/windings)** | Turns counter for a coil winding machine. STM32F103 + RTIC/Embassy, quadrature encoder (4096 counts/rev), SSD1306 OLED. |
| **[lvdt](https://github.com/enomado/lvdt)** | LVDT signal conditioner firmware — STM32G474, Rust/RTIC. |

### Measurement & instrumentation

| | |
|---|---|
| **[vibrometer](https://github.com/enomado/vibrometer)** | Laser vibrometer / rotor balancing rig: ESP32-C3 firmware (ADS1256 + keyphasor) and an egui desktop receiver, sharing the wire protocol and domain types. |
| **[meteo](https://github.com/enomado/meteo)** | Atmospheric pressure logger on ESP32-C3 / `esp-hal` — BMP390, Wi-Fi upload, NTP time sync. |
| **[smitters](https://github.com/enomado/smitters)** | Smith chart math and rendering. UI-agnostic core, with an egui integration for interactive charts. |

### Geometry & numerics

| | |
|---|---|
| **[merka](https://github.com/enomado/merka)** | 2D parametric sketch editor — Rust + Bevy + egui, with a Gauss–Newton geometric constraint solver. |
| **[pygear3](https://github.com/enomado/pygear3)** | Python 3 fork of `pygear`: involute gear geometry and gear hobbing simulation (pythonocc-core 7.x, typed). |
| **[guillotine-cutting-2d](https://github.com/enomado/guillotine-cutting-2d)** | Evolutionary algorithm for the 2D guillotine cutting problem (sheet nesting). |

### Desktop UI (egui)

| | |
|---|---|
| **[egui_dockyard](https://github.com/enomado/egui_dockyard)** | A deliberately vibe-coded docking and workspace layout system for egui. |
| **[fretboard](https://github.com/enomado/fretboard)** | Interactive fretboard visualizer — scales, tunings (cello / guitar / minor thirds), logarithmic fret spacing, hot reload. |
| **[eframe_three_d_sample](https://github.com/enomado/eframe_three_d_sample)** | Minimal `eframe` + `three-d` integration sample. |

### Measurements, benchmarks & fixes

| | |
|---|---|
| **[ron-bench](https://github.com/enomado/ron-bench)** | Throughput / conformance / scaling harnesses for the `ron` parser — RON vs `serde_json`, PEG conformance, an O(N) vs O(N²) oracle. |
| **[android-permission-lifecycle-probe](https://github.com/enomado/android-permission-lifecycle-probe)** | What `MainEvent`s actually fire around the Android runtime-permission dialog under `NativeActivity` (for [android-activity#174](https://github.com/rust-mobile/android-activity/issues/174)). |
| **[tdesktop-streaming-abort-fix](https://github.com/enomado/tdesktop-streaming-abort-fix)** | Patched Arch `telegram-desktop` build fixing the SIGABRT on media-streaming teardown ([tdesktop#30840](https://github.com/telegramdesktop/tdesktop/issues/30840)). |

---

Mostly Rust — `no_std` embedded, desktop, and the numerics in between. Issues and PRs welcome
on any of the above.
