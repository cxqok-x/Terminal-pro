**COMING SOON**



<div align="center">

<img src="assets/svg/hero-frame.svg" alt="terminal-pro: neon terminal toolkit with live system monitor, smart prompt and ASCII art engine" width="100%"/>

<br/>

### A neon terminal toolkit for people who live in the shell
**Live system monitor · smart prompt · ASCII / ANSI art engine · local-first AI helper**
**Linux · macOS · Windows · Android (Termux)**

<br/>

[![Version](https://img.shields.io/badge/version-5.1.0-B026FF?style=for-the-badge&labelColor=0d0820)](https://github.com/qoqm/terminal-prox/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-00F0FF?style=for-the-badge&labelColor=0d0820)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.8%2B-FF2E93?style=for-the-badge&labelColor=0d0820&logo=python&logoColor=white)](https://www.python.org/)
[![Rust](https://img.shields.io/badge/rust-native%20core-ffc400?style=for-the-badge&labelColor=0d0820&logo=rust&logoColor=white)](https://www.rust-lang.org/)
[![Go](https://img.shields.io/badge/go-renderer-00F0FF?style=for-the-badge&labelColor=0d0820&logo=go&logoColor=white)](https://go.dev/)
[![Stars](https://img.shields.io/github/stars/qoqm/terminal-prox?style=for-the-badge&labelColor=0d0820&color=B026FF)](https://github.com/qoqm/terminal-prox/stargazers)
[![Issues](https://img.shields.io/github/issues/qoqm/terminal-prox?style=for-the-badge&labelColor=0d0820&color=FF2E93)](https://github.com/qoqm/terminal-prox/issues)

[**Install**](#-installation) ·
[**Architecture**](#-architecture) ·
[**Tech stack**](#-tech-stack) ·
[**Build from source**](#-build-from-source) ·
[**FAQ**](#-faq) ·
[**Coming soon**](#-coming-soon)

<img src="assets/svg/divider.svg" alt="" width="100%"/>

</div>

## ✨ What is terminal-pro?

**terminal-pro** (command: `tpro`) turns an ordinary shell into a polished, information-rich workspace. Open a terminal and you get a centered ASCII / braille banner, a two-line smart prompt (path, battery, ping, public IP, time) and, on demand, **GOD-MODE**: a live, full-width system monitor that lives above your shell while your shell keeps working underneath.

It is built for developers, sysadmins, students, Termux users on Android and anyone who wants a terminal that is fast, good-looking and genuinely useful. No accounts, no telemetry, no mandatory dependencies.

<div align="center">
<img src="assets/svg/terminal-demo.svg" alt="terminal-pro demo: one-line install, GOD-MODE live monitor, ptree and sound test" width="100%"/>
</div>

<img src="assets/svg/divider.svg" alt="" width="100%"/>

## 🚀 Highlights

| | |
|---|---|
| ⚡ **Fast by design** | Prompt data comes from a background cache, so the prompt never waits on the network. Native Rust core for the heavy lifting, pure-Python fallback everywhere else. |
| 🖥️ **Live monitor** | Responsive layouts from a one-line phone strip to a wide multi-pane dashboard with a rotating day/night Earth. |
| 🎨 **Look & feel engine** | Banner art, ANSI art, gradients, border themes, Unicode text styles, wallpapers and terminal transparency, all switchable live. |
| 🧠 **Local-first AI helper** | Plain-words commands with no model at all, optional local model, optional bring-your-own API key with every outgoing byte scrubbed first. |
| 🛡️ **Privacy-first** | No telemetry, no accounts, secrets masked by default, every network call has a timeout, location is strictly opt-in. |
| 🌍 **Cross-platform** | Linux, macOS, Windows (PowerShell), WSL and Android via Termux. Works in bash, zsh, fish and PowerShell. |
| 🈳 **Multilingual UI** | English, हिन्दी and Hinglish across menus, help and messages. |
| 🧩 **Modular** | A growing set of PRO modules for diagnostics, automation and system care. Some are intentionally undocumented until they are ready. |

> [!NOTE]
> This README describes the project at a high level. Internal module details are kept out of the public docs on purpose and will be published as each part matures.

<img src="assets/svg/divider.svg" alt="" width="100%"/>

## 🏗️ Architecture

terminal-pro is a layered system. Thin shell hooks call one Python command router, which can hand heavy or latency-critical work to optional native engines. If a native engine is missing, the Python path takes over automatically, so a plain install always works.

<div align="center">
<img src="assets/svg/architecture.svg" alt="terminal-pro architecture diagram: shell hooks, Python core, Rust and Go native engines, operating system" width="100%"/>
</div>

```mermaid
flowchart LR
    A[Terminal starts] --> B[Shell hook<br/>bash / zsh / fish / PowerShell]
    B --> C[tpro Python core]
    C --> D{Native engine<br/>installed?}
    D -- yes --> E[Rust tpro-core<br/>Go tpro-wall]
    D -- no --> F[Pure Python fallback]
    E --> G[Banner · Prompt · GOD-MODE]
    F --> G
    C --> H[(Local JSON config<br/>+ cache)]
```

### How a session works

1. **Hook.** The installer adds one clearly marked block to your shell startup file. Nothing else in your dotfiles is touched, and the original is backed up.
2. **Banner.** On launch, `tpro` renders a centered banner sized to your real terminal width. Art fits any screen using true display width, not character count.
3. **Prompt.** A two-line prompt reads cached values refreshed in the background every 10 seconds. It never blocks while waiting for the network.
4. **GOD-MODE (optional).** A live header is drawn above the shell through a pseudo-terminal host. `clear`, `Ctrl-L`, `vim`, `less` and `htop` all keep working, and the header returns afterwards.
5. **Graceful degradation.** Colours step down automatically (truecolor → 256 → 16 → mono), braille art falls back to ASCII, and anything a device hides is shown as `N/A`, never invented.

### Design principles

- **Zero required dependencies.** The Python side uses the standard library only. The Rust core uses no crates. The Go tool uses only its standard library. `psutil` is an optional extra.
- **Safe by default.** Installer edits are marked and reversible. Destructive actions always ask first. Read-only tools run automatically, anything that changes files needs confirmation.
- **Local first.** Everything works offline. Optional online features are opt-in and clearly labelled.
- **Honest output.** Missing capability is reported plainly, not faked.

<img src="assets/svg/divider.svg" alt="" width="100%"/>

## 🧰 Tech stack

| Layer | Language | Role | Approx. size |
|---|---|---|---|
| Core CLI and modules | **Python 3.8+** | Command router, prompt, dashboard menus, monitor logic, PRO modules, i18n | ~18k lines |
| Native engine | **Rust** (edition 2021, zero crates) | PTY host, live monitor header, ASCII engine, typing sound, banner | ~3.5k lines |
| Image renderer | **Go 1.18+** (stdlib only) | Wallpaper and image rendering for the terminal | ~0.8k lines |
| Installers and hooks | **Bash**, **PowerShell** | One-line installers, build UI, shell integration for bash / zsh / fish / PowerShell | ~2.8k lines |
| Data | JSON, plain-text ASCII / ANSI art, SVG | Art catalogue, offline geo data, themes | |

**Release profile (Rust):** size-optimised, LTO, single codegen unit, stripped binary. The header renderer catches panics, so a rendering bug can never take your shell down.

**Quality:** a test suite covers the CLI, core, installer, banner, live effects, sound and system layers (`make test`).

<img src="assets/svg/divider.svg" alt="" width="100%"/>

## 🌍 Platform support

| Platform | Status | Notes |
|---|---|---|
| **Linux** (Debian / Ubuntu / Kali / Arch / Fedora / Alpine) | ✅ Fully supported | Primary development and test platform |
| **Android (Termux)** | ✅ Supported | Optional `termux-api` for battery data, `--audio` installs voice and player |
| **WSL** | ✅ Supported | Same as Linux |
| **macOS** | 🟡 Partial | Most commands run. Some Linux-only kernel data is unavailable |
| **Windows** (PowerShell, Windows Terminal) | 🟡 Partial | Installer and prompt supported. Some system probes are Linux-only |

> [!IMPORTANT]
> macOS and Windows code paths have had less real-world testing than Linux. Bug reports there are very welcome.

<img src="assets/svg/divider.svg" alt="" width="100%"/>

## 📦 Installation

### One-line install (Linux, macOS, WSL, Termux)

```bash
curl -fsSL https://raw.githubusercontent.com/qoqm/terminal-prox/main/install.sh | bash
exec $SHELL
```

No `curl`? Use `wget`:

```bash
wget -qO- https://raw.githubusercontent.com/qoqm/terminal-prox/main/install.sh | bash
```

### Windows (PowerShell)

```powershell
irm https://raw.githubusercontent.com/qoqm/terminal-prox/main/install.ps1 | iex
```

### With pipx

```bash
pipx install git+https://github.com/qoqm/terminal-prox
```

### Prefer to read before you run?

Piping a script into a shell is convenient but you should be able to inspect it first:

```bash
curl -fsSL https://raw.githubusercontent.com/qoqm/terminal-prox/main/install.sh -o install.sh
less install.sh                 # read it
bash install.sh
```

You can also pin the download to a known hash: `TPRO_SHA256=<hash> bash install.sh`.

### Installer options

Pass options after `bash -s --`:

```bash
curl -fsSL https://raw.githubusercontent.com/qoqm/terminal-prox/main/install.sh | bash -s -- --audio
```

| Option | What it does |
|---|---|
| `--audio` | Installs a speech engine and audio player if missing |
| `--psutil` | Installs the optional `psutil` extra for richer process data |
| `--no-setup` | Skips first-run questions (language, name, art, colour) |
| `--root` | Also enables terminal-pro for `root` / `sudo -i` shells |
| `--no-keyrate` | Skips the X11 key-repeat tweak |
| `--plain` | No colours or animation (also honours `NO_COLOR=1`) |
| `--verbose` | Shows raw command output |

### Installer environment variables

| Variable | Default | Purpose |
|---|---|---|
| `TPRO_REPO` | `qoqm/terminal-prox` | Install from another repository |
| `TPRO_BRANCH` | `main` | Install from another branch |
| `TPRO_APP_DIR` | auto | Custom install folder |
| `TPRO_TARBALL` | none | Use another archive URL |
| `TPRO_SHA256` | none | Verify the download checksum |

### First steps

```bash
helpme        # every command, in your language
dashboard     # menu-driven settings: colours, art, sound, language
godmode on    # start the live monitor
tpro doctor   # check what works on this device
```

### Update and uninstall

- **Update:** run the install command again. It is safe to re-run and keeps your settings.
- **Uninstall:** `uninstall-pro`. Original shell files are restored from backups and only the marked block is ever removed.

<img src="assets/svg/divider.svg" alt="" width="100%"/>

## 🔧 Build from source

The one-line installer is Python only. For the fast native engines, clone the repo and compile.

```bash
git clone https://github.com/qoqm/terminal-prox.git
cd terminal-prox
./compile.sh            # builds Rust + Go, then installs everything
```

| Command | Meaning |
|---|---|
| `./compile.sh` | Build Rust and Go, then run the installer |
| `./compile.sh --build-only` | Compile into `./dist` only |
| `./compile.sh --check` | Report which toolchains are present, with versions |
| `./compile.sh --plain` | No colours or animation |
| `./compile.sh --verbose` | Raw compiler output |

**Requirements:** Rust ≥ 1.56 with a C linker, and Go ≥ 1.18. On Kali / Debian:

```bash
sudo apt install cargo golang build-essential
```

No internet is needed to compile: the Rust core has no crates and the Go tool uses only its standard library. The build UI shows live compiler output, a step bar, clear error panels with a suggested fix, and a self-test at the end. Optional parts (audio, native engines) are reported as warnings, never hard failures.

### Development

```bash
make test        # run the full test suite
make run         # render the banner
make assets      # rebuild generated art index and land mask
make clean       # remove caches
```

<img src="assets/svg/divider.svg" alt="" width="100%"/>

## 🔐 Privacy & security

- **No telemetry. No accounts.**
- **Location is opt-in.** If enabled, only your public IP is sent to a geolocation service to place a marker on the globe. The result is cached for 24 hours. `TPRO_NO_GEO=1` disables it, and an offline database is supported.
- **AI is optional and layered.** `off` uses a rule engine only. `local` talks to a model on your own machine. `api` uses your own key, stored in a private file with restricted permissions and never in config or logs. Identifiers such as IPs, MACs, emails, usernames, home paths, tokens and keys are scrubbed before anything leaves the machine, and the model can only call a small set of read-only tools.
- **Secrets are masked** in environment listings unless you explicitly reveal them.
- **Reversible installs.** Only a marked block is added to shell files, with backups.

Found a security issue? Please open a private security advisory on GitHub rather than a public issue.

<img src="assets/svg/divider.svg" alt="" width="100%"/>

## ⚙️ Configuration

Settings live in a single JSON file, edited through `dashboard` or from the CLI:

```bash
tpro config path
tpro config get
tpro config set language hinglish
tpro theme export mytheme.json
```

Useful environment variables: `NO_COLOR`, `TPRO_COLOR=256|16|mono`, `TPRO_NO_SOUND=1`, `TPRO_NO_GEO=1`, `TPRO_PLAIN=1`, `TPRO_HOME=/path`.

<img src="assets/svg/divider.svg" alt="" width="100%"/>

## ❓ FAQ

<details>
<summary><b>What is terminal-pro?</b></summary>

A cross-platform terminal customisation and monitoring toolkit. It adds an ASCII art banner, a smart prompt, a live system monitor (GOD-MODE), theming, and optional local-first AI assistance to bash, zsh, fish and PowerShell.
</details>

<details>
<summary><b>Does it work on Android / Termux?</b></summary>

Yes. Use the one-line installer inside Termux. Add `--audio` for the voice and player, and install `termux-api` plus the Termux:API app for battery data.
</details>

<details>
<summary><b>Do I need Rust or Go?</b></summary>

No. The Python install works on its own. Rust and Go are optional accelerators that you get by running `./compile.sh`.
</details>

<details>
<summary><b>Does it send my data anywhere?</b></summary>

No telemetry and no accounts. Optional features that use the network (geolocation marker, API-mode AI) are off or opt-in, and API mode scrubs identifiers before sending.
</details>

<details>
<summary><b>It looks broken, I see boxes or dots.</b></summary>

Your font probably lacks braille glyphs. Run `tpro config set art.charset ascii`, or install a coding font with `tpro font install`.
</details>

<details>
<summary><b>The install link gives 404.</b></summary>

The files must sit at the repository root (`install.sh`, `install.ps1` and `tpro/` at the top level). If they are inside a folder, add the folder name to the URL.
</details>

<details>
<summary><b>How do I remove it completely?</b></summary>

Run `uninstall-pro`. If it is already broken, run the standalone `uninstall.sh` (or `uninstall.ps1` on Windows) from this repository.
</details>

<img src="assets/svg/divider.svg" alt="" width="100%"/>

## 🔮 Coming soon

<div align="center">
<img src="assets/svg/coming-soon.svg" alt="Coming soon: the next release of terminal-pro" width="100%"/>
</div>

New engines and modules are in active development. Details stay under wraps until they are ready.
Star ⭐ and **Watch → Releases** on this repository to be notified the moment the next version ships.

<img src="assets/svg/divider.svg" alt="" width="100%"/>

## 🤝 Contributing

Issues, ideas and pull requests are welcome.

1. Fork the repository and create a branch.
2. Make your change and run `make test`.
3. If you edit the installer UI, edit `scripts/tpro-ui.sh` and run `make ui` (a test fails if the copies drift).
4. Open a pull request describing what changed and why.

Testing on **macOS** and **Windows** is especially valuable right now.

## 📄 License

Released under the [MIT License](LICENSE). © 2026 NYRZ.

<details>
<summary><sub>🔎 Keywords</sub></summary>

<sub>terminal customization, custom terminal prompt, ASCII art banner, ANSI art terminal, braille art, neon terminal theme, system monitor CLI, live system dashboard terminal, htop alternative, neofetch alternative, zsh prompt, bash prompt, fish prompt, PowerShell prompt, Termux customization, Android terminal setup, Kali Linux terminal, hacker terminal theme, cyberpunk terminal, terminal wallpaper, terminal transparency, network monitor terminal, Rust CLI, Go CLI, Python CLI, cross-platform terminal toolkit, developer productivity, dotfiles, shell enhancement, terminal UI, TUI dashboard, local AI terminal assistant, Ollama terminal.</sub>

</details>

<div align="center">
<br/>
<sub>Built with Python, Rust and Go · Made for the terminal</sub>
</div>
