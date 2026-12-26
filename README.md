# retro-sys
# 🖥️ RETRO.SYS

### A Retro-Futuristic Linux Desktop Environment

<p align="center">
  <strong>One System. One Identity. One Unified Environment.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/OS-CachyOS-39FF75?style=for-the-badge&logo=linux&logoColor=white" />
  <img src="https://img.shields.io/badge/WM-Sway-FFB454?style=for-the-badge&logo=wayland&logoColor=white" />
  <img src="https://img.shields.io/badge/Display%20Server-Wayland-83B88A?style=for-the-badge&logo=wayland&logoColor=white" />
  <img src="https://img.shields.io/badge/Status-Work%20in%20Progress-FFB454?style=for-the-badge" />
</p>

---

## 📟 About

**RETRO.SYS** is my personal, continuously evolving Linux desktop customization project. It is an attempt to create a complete, cohesive, and highly personalized computing environment inspired by vintage CRT monitors, monochrome terminals, classic operating systems, pixel-era interfaces, and retro-futuristic computer workstations.

Built primarily around **CachyOS, Sway, and Wayland**, RETRO.SYS brings together window management, application launching, terminal environments, system monitoring, shell customization, notifications, visual assets, wallpapers, and desktop utilities under one unified design philosophy.

The goal is not simply to make Linux look different. It is to build a desktop environment that feels like a complete operating system with its own visual identity, consistent interface, carefully designed workflows, and recognizable atmosphere.

Think of a vintage computer workstation reimagined with modern Linux technology.

<blockquote>
  <strong>Welcome to RETRO.SYS.</strong><br/>
  A little bit of the past. A little bit of the future. Entirely Linux.
</blockquote>

---

## 🎨 Design Philosophy

RETRO.SYS takes inspiration from the visual language of old computing systems: green phosphor displays, dark CRT screens, command-line interfaces, pixel typography, and the industrial aesthetics of vintage computer hardware.

The interface follows a restrained color palette designed to remain comfortable, readable, and consistent across the entire desktop.

### 🎨 Color Palette

| Color | Hexadecimal | Purpose |
|---|---|---|
| 🟢 Phosphor Green | `#39FF75` | Primary accents and highlights |
| 🌿 Muted Green | `#83B88A` | Secondary text and interface elements |
| 🟠 Amber | `#FFB454` | Warnings, indicators, and special highlights |
| ⚫ Background | `#101810` | Main desktop background |
| 🟩 Surface | `#1B281C` | Panels, menus, and interface surfaces |
| ⚪ Terminal White | `#D8E6D2` | Primary readable text |

### ✨ Visual Principles

- 🖥️ CRT-inspired interfaces and terminal aesthetics.
- 🟢 Phosphor-green primary visual identity.
- 🟠 Restrained amber highlights.
- 🔤 Monospaced and pixel-inspired typography.
- 🌑 Dark backgrounds with carefully balanced contrast.
- 📐 Consistent spacing, alignment, and interface proportions.
- ⚙️ Minimalism without sacrificing functionality.
- 🧩 A unified visual language across desktop applications.

---

## 🛠️ Technology Stack

RETRO.SYS uses a collection of Linux applications and configuration tools to create its desktop experience.

### 🪟 Desktop Environment

| Component | Application | Purpose |
|---|---|---|
| Operating System | CachyOS | Primary Linux distribution |
| Window Manager | Sway | Tiling window management |
| Display Protocol | Wayland | Modern display server protocol |
| Background | Swaybg | Desktop wallpaper |
| Idle Management | Swayidle | Session idle management |
| Screen Lock | Swaylock | Lock screen |

### 🖥️ Desktop Interface

| Component | Application | Purpose |
|---|---|---|
| Status Bar | Waybar | System information and indicators |
| Terminal | Kitty | Terminal emulator |
| Application Launcher | Rofi | Application and window launcher |
| Notifications | SwayNC | Notification center |
| Shell | Fish | Interactive command-line shell |

### 📊 System Utilities

| Application | Purpose |
|---|---|
| Fastfetch | System information display |
| Btop | Resource monitoring |
| Starship | Shell prompt customization |
| Yazi | Terminal file manager |
| CAVA | Audio visualizer |
| Cliphist | Clipboard history |

### 🎨 Visual Resources

- Custom wallpapers.
- SVG icons and graphical assets.
- Nerd Fonts and monospaced typography.
- GTK themes and application styling.
- Custom Rofi themes.
- Waybar CSS customization.
- Kitty color schemes.

*Some components are planned additions and may not yet have configurations in the repository.*

---

## 📂 Repository Structure

The repository is organized by desktop component to keep configurations modular, maintainable, and easy to update.

```text
retro-sys/
│
├── 📄 README.md
├── 📄 LICENSE
│
├── 🪟 sway/
│   ├── config
│   └── scripts/
│
├── 📊 waybar/
│   ├── config.jsonc
│   ├── style.css
│   └── icons/
│
├── 🖥️ kitty/
│   └── kitty.conf
│
├── 🚀 rofi/
│   ├── config.rasi
│   └── themes/
│       └── retro-sys.rasi
│
├── 🐟 fish/
│   └── config.fish
│
├── ⚡ fastfetch/
│   └── config.jsonc
│
├── 🔔 swaync/
│   └── config/
│
├── 🔒 swaylock/
│   └── config
│
├── 💤 swayidle/
│   └── config
│
├── 🖼️ wallpapers/
│
├── 🎨 assets/
│   ├── icons/
│   ├── fonts/
│   └── graphics/
│
├── 🧰 scripts/
│
├── 📦 packages/
│   └── packages.txt
│
├── 📸 screenshots/
│
└── ⚙️ install.sh
```

The structure will evolve as new components and configurations are introduced.

---

## 🚀 Installation

> ⚠️ **Work in Progress:** Installation scripts and automated setup are under development. The following instructions are intended as a starting point, not a complete automated installation procedure.

### Requirements

- A compatible Arch-based Linux distribution.
- Wayland session.
- Sway window manager.
- Git.
- The applications required by the configurations you intend to use.

### 1. Clone the Repository

```bash
git clone https://github.com/ah-mashrafi/retro-sys.git
```

### 2. Enter the Repository

```bash
cd retro-sys
```

### 3. Inspect the Configurations

Review the configuration files before applying them to your system.

### 4. Back Up Existing Configurations

Never overwrite your existing configurations without keeping a backup.

For example:

```bash
mkdir -p ~/.config/retro-backup

cp -a ~/.config/sway \
  ~/.config/retro-backup/

cp -a ~/.config/waybar \
  ~/.config/retro-backup/

cp -a ~/.config/kitty \
  ~/.config/retro-backup/

cp -a ~/.config/rofi \
  ~/.config/retro-backup/
```

### 5. Apply Configurations

Copy the desired component configurations into their corresponding locations under `~/.config/`.

Review each component's requirements before applying it.

---

## 🧩 Customization

RETRO.SYS is designed to be modular.

Each desktop component has its own configuration, allowing individual elements to be customized without unnecessarily modifying the rest of the environment.

For example:

| Component | Configuration |
|---|---|
| Sway | `~/.config/sway/` |
| Waybar | `~/.config/waybar/` |
| Kitty | `~/.config/kitty/` |
| Rofi | `~/.config/rofi/` |
| Fish | `~/.config/fish/` |

The intention is to maintain consistent colors, typography, spacing, and visual behavior across all components.

---

## 📸 Screenshots

A picture is worth a thousand lines of configuration.

This section will contain screenshots of the evolving RETRO.SYS desktop.

**Planned showcase:**

- 🖥️ Complete desktop overview.
- 🚀 Rofi application launcher.
- 📊 Waybar and system indicators.
- 🖥️ Kitty terminal.
- 🔔 Notification center.
- 🔒 Lock screen.
- 📂 File manager.
- ⚡ System monitoring interface.

*Screenshots will be added as individual components are completed.*

---

## 🗺️ Roadmap

RETRO.SYS is an ongoing project. The following roadmap outlines the planned development.

### 🟢 Phase 1 — Foundation

- [x] Install and configure CachyOS.
- [x] Set up Sway and Wayland.
- [x] Install and configure Waybar.
- [x] Install Kitty.
- [x] Install Rofi.
- [ ] Establish a consistent global color palette.
- [ ] Organize and back up all configurations.

### 🖥️ Phase 2 — Desktop Interface

- [ ] Complete Waybar customization.
- [ ] Develop the RETRO.SYS Rofi theme.
- [ ] Customize Kitty.
- [ ] Configure workspace behavior.
- [ ] Customize window borders and gaps.
- [ ] Establish consistent typography.

### ⚙️ Phase 3 — System Integration

- [ ] Configure Fish and Starship.
- [ ] Customize Fastfetch.
- [ ] Configure Btop.
- [ ] Set up notification styling.
- [ ] Customize the lock screen.
- [ ] Configure idle management.
- [ ] Integrate clipboard utilities.

### 🎨 Phase 4 — Visual Identity

- [ ] Design custom wallpapers.
- [ ] Organize SVG icons and graphical assets.
- [ ] Configure GTK themes.
- [ ] Integrate custom fonts.
- [ ] Create a unified icon system.
- [ ] Refine animations and visual details.

### 🚀 Phase 5 — Automation & Polish

- [ ] Develop an installation script.
- [ ] Create backup and restore utilities.
- [ ] Automate configuration deployment.
- [ ] Improve application integration.
- [ ] Optimize system performance.
- [ ] Document every major component.

### 🌌 Future Possibilities

- Custom power menu.
- Custom login experience.
- More advanced terminal interfaces.
- Additional desktop utilities.
- A dedicated RETRO.SYS configuration management system.

---

## 🔄 Updates & Version Control

RETRO.SYS is continuously maintained through Git and GitHub.

Every significant improvement, configuration change, new component, and visual refinement will be tracked through commits.

To retrieve the latest changes:

```bash
cd retro-sys
git pull
```

To publish local changes:

```bash
git add .
git commit -m "Update desktop configuration"
git push
```

Configuration changes should be reviewed before committing. Personal information, credentials, API keys, machine-specific secrets, and private data must never be included.

---

## 🤝 Contributions

RETRO.SYS is primarily a personal project, but ideas, suggestions, improvements, and constructive feedback are welcome.

If you find something interesting, have an idea for a new feature, or want to suggest an improvement, feel free to open an issue or start a discussion.

---

## 📜 License

The licensing terms for RETRO.SYS will be specified in the repository's `LICENSE` file.

Individual third-party assets, fonts, icons, and other resources may be subject to their own licenses. Please respect their original licensing requirements.

---

## 👨‍💻 Author

**Ahsan Mashrafi**

Computer Science Student · Linux Enthusiast · Developer

- 🐙 GitHub: [@ah-mashrafi](https://github.com/ah-mashrafi)
- 🌐 Website: [ahmashrafi.com](https://ahmashrafi.com)

---

<p align="center">
  <strong>🖥️ RETRO.SYS</strong>
  <br/>
  <em>Reimagining the past. Building the future.</em>
  <br/><br/>
  <code>BOOTING RETRO.SYS...</code>
  <br/>
  <code>[ SYSTEM ONLINE ]</code>
</p>
