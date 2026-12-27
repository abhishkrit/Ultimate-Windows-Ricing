# 🪟 Ultimate Windows 11 Rice

A minimal, keyboard-driven, tiling window manager workflow for Windows 11. This setup strips away desktop clutter and brings a fast, Linux-inspired aesthetic to Windows using **GlazeWM**, **YASB**, and **Flow Launcher**.

![Desktop Screenshot](assets/screenshot.png)
*(Replace this with a screenshot of your actual setup!)*

---

## ✨ Features & Components

- **Clean Desktop:** All desktop icons hidden for a distraction-free workspace.
- **Auto-Hide Taskbar:** Taskbar stays completely out of the way and only appears on hover.
- **[GlazeWM](https://github.com/glzr-io/glazewm):** Tiling window manager for Windows (inspired by i3/bspwm) with custom keybindings and gaps.
- **[YASB](https://github.com/amnweb/yasb):** Highly customizable, sleek top status bar.
- **[Flow Launcher](https://www.flowlauncher.com/):** Fast, keyboard-centric app launcher and productivity tool.

---

## 🛠️ Setup & Installation

### 1. Clean Desktop & Taskbar Tweaks

1. **Disable Desktop Icons:**
   - Right-click anywhere on the desktop.
   - Hover over **View** → uncheck **Show desktop icons**.
2. **Auto-Hide the Taskbar:**
   - Right-click the taskbar → select **Taskbar settings**.
   - Expand **Taskbar behaviors**.
   - Check **Automatically hide the taskbar**. *(It will now only appear when you move your cursor to the bottom edge of the screen.)*

---

### 2. GlazeWM (Tiling Window Manager)

Install via `winget`:
```powershell
winget install glzr-io.glazewm
```

**Applying my config:**
1. Copy `glazewm/config.yaml` from this repository.
2. Paste it into your GlazeWM config directory (replacing the existing file):
   ```text
   %USERPROFILE%\.glzr\glazewm\config.yaml
   ```
3. Reload GlazeWM (default keybind: `Alt + Shift + R`) or restart the app.

---

### 3. YASB (Yet Another Status Bar)

Install via `winget`:
```powershell
winget install AmN.yasb
```
*(Note: Ensure you have a [Nerd Font](https://www.nerdfonts.com/) installed so icons render properly.)*

**Applying my config:**
1. Copy `config.yaml` and `styles.css` from the `yasb/` folder in this repository.
2. Paste them into:
   ```text
   %USERPROFILE%\.config\yasb\
   ```
3. Restart YASB to apply the changes.

---

### 4. Flow Launcher

Install via `winget`:
```powershell
winget install Flow-Launcher.Flow-Launcher
```

**Recommended Setup:**
- **Hotkey:** `Alt + Space` (or your preferred toggle key)
- **Theme:** Customize in *Settings → Appearance* to match your YASB/GlazeWM color palette.
- **Optional Plugins:** Install via *Plugin Store* (e.g., Everything for instant file search, Calculator, Clipboard History).

---

## 🚀 Auto-Start on Boot

To make sure everything launches automatically when you log in:
1. Press `Win + R`, type `shell:startup`, and press **Enter**.
2. Create shortcuts for **GlazeWM**, **YASB**, and **Flow Launcher** inside this folder (or enable "Start on boot" inside each app's settings).

---

## 📂 Repository Structure

```text
.
├── assets/
│   └── screenshot.png       # Desktop preview
├── glazewm/
│   └── config.yaml          # GlazeWM keybindings, gaps & workspaces
├── yasb/
│   ├── config.yaml          # YASB widget layout & configuration
│   └── styles.css           # YASB styling & colors
└── README.md
```

---

## ⌨️ Quick Keybindings (GlazeWM)

| Keybind | Action |
| :--- | :--- |
| `Alt + Enter` | Open terminal *(update to match your config)* |
| `Alt + Space ` | Open Flow Launcher | *(update to match your config i personally added as the windows key)*
| `Alt + 1-9` | Switch workspace |
| `Alt + Shift + Q` | Close focused window |
| `Alt + Shift + R` | Reload GlazeWM config |

*(Edit this table to match the exact keybinds inside your `config.yaml`!)*
