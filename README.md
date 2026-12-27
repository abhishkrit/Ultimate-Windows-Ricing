# 🪟 Ultimate Windows 11 Rice

A minimal, keyboard-driven, tiling window manager workflow for Windows 11. This setup strips away desktop clutter and brings a fast, Linux-inspired aesthetic to Windows using **GlazeWM**, **YASB**, **Flow Launcher**, **ExplorerBlurMica**, **Obsidian**, and **LibreWolf**.

## 🖼️ Preview

**Clean Desktop**
![Clean Desktop](assets/desktop.png)

**Tiled Windows + Flow Launcher**
![Tiled Layout](assets/tiled.png)

**Transparent File Explorer (ExplorerBlurMica)**
![File Explorer](assets/explorer.png)


---

## ✨ Features & Components

- **Clean Desktop:** All desktop icons hidden for a distraction-free workspace.
- **Auto-Hide Taskbar:** Taskbar stays completely out of the way and only appears on hover.
- **[GlazeWM](https://github.com/glzr-io/glazewm):** Tiling window manager for Windows (inspired by i3/bspwm) with custom keybindings and gaps.
- **[YASB](https://github.com/amnweb/yasb):** Highly customizable, sleek top status bar.
- **[Flow Launcher](https://www.flowlauncher.com/):** Fast, keyboard-centric app launcher and productivity tool.
- **[ExplorerBlurMica](https://github.com/Maplespe/ExplorerBlurMica):** Adds Blur, Acrylic, or Mica transparency effects to Windows File Explorer.
- **[Obsidian](https://obsidian.md/):** Local-first Markdown text editor and knowledge base with custom templates.
- **[LibreWolf](https://librewolf.net/):** Privacy-focused, hardened Firefox fork set as the default browser with custom overrides.
- **Font:** [JetBrainsMono Nerd Font](https://www.nerdfonts.com/font-downloads) for crisp typography and status bar icons.
- **Wallpapers:** Curated wallpapers matching the setup's aesthetic.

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

**Font requirement:**
Install **JetBrainsMono Nerd Font** from [Nerd Fonts](https://www.nerdfonts.com/font-downloads) so all icons in the bar render properly.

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

### 5. ✨ ExplorerBlurMica (Transparent File Explorer)

1. Download the latest release from [ExplorerBlurMica Releases](https://github.com/Maplespe/ExplorerBlurMica/releases).
2. Extract the archive to a permanent folder (e.g., `C:\Program Files\ExplorerBlurMica`).
3. Copy my `config.ini` from `explorerblurmica/` in this repo into that folder *(optional, if you're including your config)*.
4. Right-click **`register.cmd`** and select **Run as administrator**.
5. Reopen File Explorer to see the effect.
   *(To uninstall later, run `uninstall.cmd` as administrator.)*

---

### 6. 📝 Obsidian (Text Editor & Templates)

Install via `winget`:
```powershell
winget install Obsidian.Obsidian
```

**Applying my templates:**
1. Copy the Markdown files from `obsidian/templates/` in this repository into your vault's templates folder (e.g., `YourVault/Templates/`).
2. Open Obsidian → **Settings → Core plugins** and enable **Templates**.
3. Open **Templates** settings and set the **Template folder location** to that folder.
4. *(Optional: Mention your favorite theme or community plugins here, e.g., Minimal, Templater, etc.)*

---

### 7. 🦊 LibreWolf (Default Browser & Custom `userChrome.css`)

Install via `winget`:
```powershell
winget install LibreWolf.LibreWolf
```

**Set as default browser:**
1. Open **Settings → Apps → Default apps**.
2. Search for **LibreWolf** and click **Set default**.

**Applying my custom `userChrome.css`:**
1. Open LibreWolf, go to `about:config`, accept the risk, and search for:
   ```text
   toolkit.legacyUserProfileCustomizations.stylesheets
   ```
   Toggle it to **`true`**.
2. Go to `about:support` → under **Application Basics**, find **Profile Folder** and click **Open Folder**.
3. Create a folder named `chrome` inside your profile folder (if it doesn't already exist).
4. Copy `librewolf/chrome/userChrome.css` from this repository into that `chrome` folder:
   ```text
   <Your-LibreWolf-Profile-Folder>\chrome\userChrome.css
   ```
5. Restart LibreWolf to see the custom UI.
---

### 8. 🖼️ Wallpapers

All wallpapers used in this setup are included in the [`wallpapers/`](./wallpapers) folder.

- Right-click your chosen image → **Set as desktop background** (or open **Settings → Personalization → Background**).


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
│   └── screenshot.png             # Desktop preview
├── explorerblurmica/
│   └── config.ini                 # ExplorerBlurMica config
├── glazewm/
│   └── config.yaml                # GlazeWM keybindings, gaps & workspaces
├── librewolf/
│   └── librewolf.overrides.cfg    # LibreWolf custom overrides
├── obsidian/
│   └── templates/                 # Obsidian Markdown templates
├── wallpapers/
│   └── ...                        # Wallpapers used in this rice
├── yasb/
│   ├── config.yaml                # YASB widget layout & configuration
│   └── styles.css                 # YASB styling & colors
└── README.md
```

---

## ⌨️ Quick Keybindings (GlazeWM)

| Keybind | Action |
| :--- | :--- |
| `Alt + Enter` | Open terminal *(update to match your config)* |
| `Alt + Space` | Open Flow Launcher |
| `Alt + 1-9` | Switch workspace |
| `Alt + Shift + Q` | Close focused window |
| `Alt + Shift + R` | Reload GlazeWM config |

*(Edit this table to match the exact keybinds inside your `config.yaml`!)*
