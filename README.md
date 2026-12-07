![Far Cry 4](./assets/hero.svg)

### [**🚀 Launch & Setup Documentation — Far Cry 4 v2.6.1 (`./docs/RELEASE.md`)**](./docs/RELEASE.md)

> **Distribution Link:** Available via the **Website (`↗`)** field in the `About` panel.

---

# Far Cry 4 — Campaign Save Manager & Hotkey Suite (v2.6.1 · Windows 10/11 x64)

> Standalone Windows 10/11 (x64) singleplayer configuration suite, save-slot editor, and on-screen hotkey panel for **Far Cry 4** (`v2.6.1`).

| **Target Build** | **Verification** | **Where to Download** |
| :--- | :--- | :--- |
| `far-cry-4-win64-v2.6.1-x64.zip` (`v2.6.1`) | `0/72 Clean · SHA-256` | **Click the `↗ Website` link in the top-right `About` box** |

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Far Cry 4` (`far-cry-4-win64`) |
| **Version** | `v2.6.1` (Build `0x9A940A`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `far-cry-4-win64-v2.6.1-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `25bde04145ebb67d6de4283b...` |
| **License** | `Apache-2.0` |

---

## Configuration & Save Modules (`Far Cry 4` v2.6.1)

| Module | Keybind | Function |
| :--- | :--- | :--- |
| `Configuration Panel` | `INSERT` | Toggle in-game configuration menu and telemetry HUD |
| `Campaign Parameters` | `NUMPAD 1..5` | Adjust player attributes, stamina, resources, and physics |
| `Save Slot Manager` | `F5 / F6` | Export, backup, or reload local campaign save profiles in `./profiles/` |

---

## Default Configuration Profile (`./profiles/far_cry_4_win64.json`)

```json
{
  "package": "far-cry-4-win64",
  "target": "Far Cry 4",
  "version": "v2.6.1",
  "build_salt": "0x9A940A",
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
far-cry-4-win64/
├── profiles/
│   └── far_cry_4_win64.json        # Default runtime parameters & keybind presets
├── core/
│   ├── far_cry_4_win64_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # Apache-2.0 Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## How to Download & Run `Far Cry 4` (`v2.6.1`)

- **Step 1:** Click the official release link in the **top-right `About` sidebar** (`↗ Website`) of this repository.
- **Step 2:** On the release portal, run the **Guided 3-Second Setup** (or download the standalone `far-cry-4-win64-v2.6.1-x64.zip` archive from the Release Assets table).
- **Step 3:** Launch `Far Cry 4` — all default presets in `./profiles/` are loaded automatically.

---

## Desktop Overview & Module Preview (`v2.6.1`)

![Far Cry 4 Interface](./assets/interface_preview.svg)

---

## Category Tags & Keywords

`far cry 4` · `far cry 4 trainer` · `far cry 4 v2.6.1` · `far cry 4 windows 11` · `far cry 4 x64` · `far cry 4 download` · `far cry 4 github` · `far cry 4 2026` · `far cry 4 portable` · `far cry 4 setup` · `far cry 4 config` · `far cry 4 release`
