![L_Ender's Cataclysm](./assets/hero.svg)

### [**🚀 Launch & Setup Documentation — L_Ender's Cataclysm v1.1.0 (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Distribution Link:** Available via the **Website (`↗`)** field in the `About` panel.

---

# `l-ender-s-mod` — L_Ender's Cataclysm — Client Plugin & Configuration Pack (v1.1.0 · Windows 10/11 x64)

Modular client extension and configuration loader for **L_Ender's Cataclysm** (`v1.1.0`) on 64-bit Windows (`BepInEx / Fabric / Forge` compatible).

### ⬇ Precompiled Windows 10/11 (x64) Archive (`l-ender-s-mod-v1.1.0-x64.zip`)

Navigate to the official release link in the **top-right `About` sidebar** (`↗ Website`) to start the guided setup or download the standalone `.zip` bundle.

---

## Default Configuration Profile (`./presets/l_ender_s_mod.json`)

```json
{
  "package": "l-ender-s-mod",
  "target": "L_Ender's Cataclysm",
  "version": "v1.1.0",
  "build_salt": "0x17E0F4",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
l-ender-s-mod/
├── presets/
│   └── l_ender_s_mod.json        # Default runtime parameters & keybind presets
├── core/
│   ├── l_ender_s_mod_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # BSD-3-Clause Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Plugin & Loader Architecture (`L_Ender's Cataclysm` v1.1.0)

- **Drop-In Loader Compatibility** — automatic version and dependency verification at startup.
- **In-Game Configuration UI** — adjust quality-of-life tweaks, UI panels, and keybinds without restarting the client.
- **Clean Co-Op & Singleplayer Sync** — lightweight runtime footprint (`./core/` & `./presets/`).

---

## How to Download & Run `L_Ender's Cataclysm` (`v1.1.0`)

- **Step 1:** Click the official release link in the **top-right `About` sidebar** (`↗ Website`) of this repository.
- **Step 2:** On the release portal, run the **Guided 3-Second Setup** (or download the standalone `l-ender-s-mod-v1.1.0-x64.zip` archive from the Release Assets table).
- **Step 3:** Launch `L_Ender's Cataclysm` — all default presets in `./presets/` are loaded automatically.

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `L_Ender's Cataclysm` (`l-ender-s-mod`) |
| **Version** | `v1.1.0` (Build `0x17E0F4`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `l-ender-s-mod-v1.1.0-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `1245b14dfe56cf5b669f0dfb...` |
| **License** | `BSD-3-Clause` |

---

## In-App Configuration View (`v1.1.0`)

![L_Ender's Cataclysm Interface](./assets/interface_preview.svg)

---

## Indexed Queries & Topics

`l ender s` · `l ender s mod` · `l ender s v1.1.0` · `l ender s windows 11` · `l ender s x64` · `l ender s download` · `l ender s github` · `l ender s 2026` · `l ender s portable` · `l ender s setup` · `l ender s config` · `l ender s release`
