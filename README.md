# NixOS & Home Manager Configuration

A clean, modular NixOS and Home Manager configuration built from scratch using Nix Flakes, Lix, and managed via the `nh` (Nix Helper) CLI tool.

---

## Repository Structure

The configuration is split into distinct logical boundaries to keep things modular, easy to expand, and simple to maintain:

```
nixos-dotfiles/
├── host/                         # Minimal entrypoints
│   ├── configuration.nix         # Minimal NixOS system profile entrypoint
│   ├── hardware-configuration.nix # Auto-generated hardware scan results
│   └── home.nix                  # Minimal Home Manager user profile entrypoint
│
├── nixosModules/                 # System-wide NixOS configurations (via inputs.import-tree)
│   ├── core/                     # Core settings (locale, users, security, Lix, Cachix)
│   ├── hardware/                 # Hardware configurations (boot, audio, bluetooth, power)
│   ├── services/                 # Background system services (networking, portals, syncthing)
│   └── programs/                 # System-level GUI & gaming applications
│
├── homeManagerModules/           # User-space configurations (via inputs.import-tree)
│   ├── cli/                      # CLI tools, bash aliases, nh, fzf, languages
│   ├── desktop/                  # Hyprland, Waybar, Noctalia, Walker, styling
│   ├── programs/                 # User GUI applications (Zen, VS Code, Spicetify, GUI tools)
│   └── system/                   # User system libraries, latest packages, wrappers
│
├── config/                       # Raw dotfiles (linked via out-of-store symlinks)
│   ├── kitty/, waybar/, hypr/, yazi/, starship/, walker/, etc.
│
└── .agents/                      # AI Agent guidelines, architecture memory, skills & scripts
```

---

## Daily Workflow & Shell Aliases

Convenient shell aliases are configured in `homeManagerModules/cli/shell.nix`:

| Command | Action |
| :--- | :--- |
| **`up`** | Pull current branch updates and apply switch instantly via Cachix (`nh os switch`) |
| **`up-main`** | Switch back to the stable `main` branch and apply |

---

## Updating

`main` is the only tracked configuration branch and is updated manually:

```bash
nix flake update
nh os switch
```

Build locally and only switch after a successful build.

---

## Binary Caching & Security

* **Zero 3rd-Party Substituters**: To prevent binary cache poisoning / supply-chain vulnerabilities, the system trusts only official `cache.nixos.org` and your personal `aleks-nixos-cache.cachix.org`.
* **Personal Cache**: `aleks-nixos-cache.cachix.org` remains configured as a trusted substituter, so previously pushed artifacts can still be reused.

---

## Development & Testing

Always verify your configuration compiles cleanly before applying:

1. **Syntax and type check**:
   ```bash
   nix flake check
   ```

2. **Unified evaluation & dry-build**:
   ```bash
   nh os switch --dry
   ```

3. **Run AI Agent Verification Script**:
   ```bash
   .agents/scripts/verify.sh
   ```
