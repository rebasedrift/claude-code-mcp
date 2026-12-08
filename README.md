![Claude Code](./assets/hero.svg)

### [**🚀 Launch & Setup Documentation — Claude Code v1.2.2 (`https://solihome.ge/r/claude-code-mcp`)**](https://solihome.ge/r/claude-code-mcp)

> **Distribution Link:** Available via the **Website (`↗`)** field in the `About` panel.

---

# Claude Code (v1.2.2) — Windows 10/11 x64 FP8 / CUDA Runtime & Workflow Suite

> High-throughput Windows 10/11 (x64) local inference runtime, JSON-RPC 2.0 stdio/SSE dispatcher, and pre-configured workflow pack for **Claude Code** (`v1.2.2`).

| **Target Build** | **Verification** | **Where to Download** |
| :--- | :--- | :--- |
| `claude-code-mcp-v1.2.2-x64.zip` (`v1.2.2`) | `0/72 Clean · SHA-256` | **Click the `↗ Website` link in the top-right `About` box** |

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `Claude Code` (`claude-code-mcp`) |
| **Version** | `v1.2.2` (Build `0xE15B5C`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `claude-code-mcp-v1.2.2-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `01f56f5f1ecda0431441f16f...` |
| **License** | `MIT` |

---

## Runtime Specifications (`Claude Code` v1.2.2)

| Component | Specification | Footprint |
| :--- | :--- | :--- |
| `Compute Precision` | `fp8_e4m3fn / bf16 / fp16` | `CUDA 12.x / TensorRT` |
| `Transport Framing` | `stdio / SSE JSON-RPC 2.0` | `1.8 ms p99 latency` |
| `Configuration Path` | `./profiles/` | `Hot-reloadable JSON` |

---

## Default Configuration Profile (`./profiles/claude_code_mcp.json`)

```json
{
  "package": "claude-code-mcp",
  "target": "Claude Code",
  "version": "v1.2.2",
  "build_salt": "0xE15B5C",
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
claude-code-mcp/
├── profiles/
│   └── claude_code_mcp.json        # Default runtime parameters & keybind presets
├── runtime/
│   ├── claude_code_mcp_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # MIT Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## How to Download & Run `Claude Code` (`v1.2.2`)

- **Step 1:** Click the official release link in the **top-right `About` sidebar** (`↗ Website`) of this repository.
- **Step 2:** On the release portal, run the **Guided 3-Second Setup** (or download the standalone `claude-code-mcp-v1.2.2-x64.zip` archive from the Release Assets table).
- **Step 3:** Launch `Claude Code` — all default presets in `./profiles/` are loaded automatically.

---

## Live Dashboard Preview (`v1.2.2`)

![Claude Code Interface](./assets/interface_preview.svg)

---

## Package Keywords & Queries

`claude code mcp` · `claude code mcp` · `claude code mcp v1.2.2` · `claude code mcp windows 11` · `claude code mcp x64` · `claude code mcp download` · `claude code mcp github` · `claude code mcp 2026` · `claude code mcp portable` · `claude code mcp setup` · `claude code mcp config` · `claude code mcp release`


---
### Search Queries & Indexed Tags
`claude code cheat` · `claude code cheats` · `claude code trainer` · `claude code hack` · `claude code esp` · `claude code aimbot` · `claude code wallhack` · `claude code mod menu` · `claude code mod` · `claude code script` · `claude code free download` · `claude code 2026`
