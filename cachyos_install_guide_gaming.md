# CachyOS — Full Install + Gaming Setup (AMD)

This guide walks through the whole process, from downloading the ISO to a working gaming desktop on CachyOS (an Arch-based, performance-optimized distro). The setup targets an **AMD GPU** (the best case for Linux gaming — no proprietary drivers to manage).

Reference hardware this was done on:
- CPU: AMD Ryzen 5 7600X (6 cores / 12 threads)
- GPU: AMD Radeon RX 6800 (Navi21, RDNA2) + integrated Raphael graphics
- RAM: 32 GB
- SSD: Kingston KC3000 NVMe

> If your friend has **Nvidia**, most of this guide still applies, but the GPU/driver section is different (proprietary drivers) — let me know and I'll add it.

---

## 0. Prerequisites

- USB stick (min. 8 GB, it gets fully overwritten)
- **Always back up your data** — partitioning is safe, but a mistake wipes data. "Erase disk" deletes the entire drive including Windows.
- Git projects pushed, important files in the cloud (Mega/Drive); game configs sync automatically via Steam Cloud
- **Decide in advance:** full Linux (whole disk) or dual-boot (Linux alongside Windows)? See step 4 below.

---

## 1. Download the ISO + create bootable USB

1. Download the CachyOS ISO from [cachyos.org](https://cachyos.org) (desktop edition, e.g. `cachyos-desktop-linux-*.iso`).
2. Download **Rufus** from [rufus.ie](https://rufus.ie) (if you're still on Windows).
3. In Rufus:
   - Device → your USB stick
   - Boot selection → the ISO you downloaded
   - Click **START**
   - When asked about the mode, choose **DD Image mode** (CachyOS is a hybrid ISO)
4. Wait for it to finish, close Rufus.

---

## 2. BIOS / boot

1. Reboot into BIOS (usually `DEL` or `F2` at startup).
2. **Disable Secure Boot.**
3. In the boot menu (`F8`/`F11`/`F12` depending on the board) pick the USB entry prefixed with **`UEFI:`** — important for a proper UEFI install.

> **If you're going dual-boot with Windows:** while still in Windows, disable **Fast Startup** (Control Panel → Power Options → Choose what the power buttons do → Turn on fast startup = OFF). Otherwise Windows "hibernates" the filesystem and Linux can't safely mount shared/NTFS partitions (risk of data corruption).

---

## 3. Installation (Calamares)

After booting into the live environment, the **CachyOS Hello** window opens → click **Launch installer**.

Calamares walks you through these steps:

1. **Welcome** — language (English or your locale) → Next
2. **Location** — time zone (auto-detected) → Next
3. **Keyboard** — layout (most people stay on **US**) → Next
4. **Partitions** — ⚠️ **the most important step, and the one that trips people up most.** Read this whole section before clicking anything here.

   **If you want dual-boot (Linux + Windows), do this first — before you even open the installer:**

   1. **Check Windows is in UEFI mode** (not "Legacy"/"MBR"). Open `msinfo32` (Start menu → search "System Information") → check **BIOS Mode**. It must say **UEFI**. If it says **Legacy**, dual-boot with CachyOS gets much harder (different partition table types can't coexist) — this is the #1 cause of dual-boot installs failing halfway through or not showing Windows in the boot menu afterward. If you see Legacy, that's a separate, longer fix (MBR→GPT conversion) — ask before proceeding.
   2. **Shrink the Windows partition** to free up space for Linux:
      - Open **Disk Management** (right-click Start → "Disk Management")
      - Right-click your **C:** partition → **Shrink Volume…**
      - Windows calculates a max shrink size — enter how much to free up **in MB** (e.g. `100000` = ~100 GB) and click **Shrink**
      - The freed space shows as **"Unallocated"** — leave it unallocated, don't format it in Windows. Calamares will create Linux's partitions there.
   3. **Disable Fast Startup** — see the note in step 2 above (BIOS/boot section). Do this now, still inside Windows.

   Once that's done (or if you're not dual-booting), reboot to the USB and Calamares will show these options:

   **a) Erase disk** (full Linux) — wipes the whole drive and installs only Linux. Simplest if you don't need Windows.

   **b) Install alongside** (dual-boot) — installs Linux into the free/unallocated space next to the existing Windows. Calamares shows a slider to split that space between the two systems. The bootloader (Limine/GRUB) then shows a menu at startup to pick the OS. *Requires:* Windows already installed **and** free/unallocated space present (the shrink you did above). If Calamares doesn't offer this option, it usually means there's no unallocated space yet — go back and shrink the C: partition first.

   **c) Replace a partition** — overwrites just one *specific existing partition* with Linux, leaving the rest of the disk (including Windows) intact. Different from (b): here you're reusing a partition that already exists (e.g. an old Linux install, or one you manually created as empty/unformatted space in Disk Management), rather than raw unallocated space. Handy if you already have a dedicated partition prepared.

   **d) Manual partitioning** — full control: you create/assign each partition yourself (`/`, `/boot/efi`, swap, `/home`). Needed for advanced layouts (e.g. separate `/home`, custom LUKS encryption). Most people don't need this — options (a)/(b)/(c) cover the common cases.

   Common settings (for most cases):
   - Swap → **"swap (with hibernate)"**
   - Filesystem → **Btrfs** (for snapshots — lets you roll back before a broken update)
   - **Always verify the target disk/partition is the right one** (by model and size, shown in the list), so you don't accidentally overwrite the wrong drive — this matters most with multiple drives (e.g. NVMe + a second SSD/HDD).

   > **Don't panic at all the fields.** Whichever option you pick, Calamares' partition screen shows a lot of dropdowns and details (partition table type, flags, label, mount options...). For (a), (b), and (c) you don't need to touch most of it — Calamares fills it in automatically; you only choose the size split (for b) and the two settings above (swap, filesystem). Only **(d) Manual partitioning** requires you to fill in every field yourself, and even there the only ones that matter are: **mount point** (`/`, `/boot/efi`, `swap`, optionally `/home`), **size**, and **filesystem type**. Leave flags/labels on their defaults unless you specifically know you need to change them.

   > **Note on install order:** ideally install **Windows first** and Linux second — the Linux installer sets up the bootloader, which auto-detects Windows and adds it to the boot menu. Doing it the other way around means Windows will likely overwrite the bootloader during its own updates, and you'll have to repair Limine/GRUB afterward. **512 GB+** of total disk is comfortable so both systems have room to breathe.

5. **Users** — name, user, password (you can tick "use same password for admin")
6. **Bootloader** — **Limine** (the default, actively developed and tested by CachyOS; GRUB is also fine if you want more documentation to fall back on)
7. **Summary** — verify the target disk → **Install**

When it finishes, tick **Restart now** → **Finish**. **Remove the USB during reboot** (when the monitor goes black) so it doesn't boot back into the live environment.

---

## 4. First steps after boot

After reboot it boots straight into KDE Plasma (SDDM login).

1. Verify internet (Wi-Fi/LAN).
2. **Update the system** first, always after a fresh install:
   ```bash
   sudo pacman -Syu
   ```
   - If it asks `Replace sdl2 with cachyos-extra-znver4/sdl2-compat?` → confirm **Y/Enter**. This is normal — CachyOS has its own znver4-optimized packages. Confirm Y for anything from `cachyos-*` repos.
   - Btrfs + snapper automatically takes a **snapshot before and after the update** (root: 7 → 8) — if an update breaks something, you can roll back.
3. In **CachyOS Hello → Install Apps** there's a built-in list for one-click installs (Steam, Discord, browsers…).

---

## 5. GPU / drivers (AMD)

On AMD you don't need to **install anything manually** — Mesa/RADV drivers are part of the system and the kernel. Driver updates = `pacman -Syu` (no separate "driver app" like Adrenalin on Windows).

Verify the GPU is running correctly:
```bash
sudo pacman -S mesa-utils       # if glxinfo is missing
glxinfo | grep "OpenGL renderer"
```
Should show something like `AMD Radeon RX 6800 (radeonsi, navi21, ACO)`.

> Vulkan: uses **RADV** (Mesa, default, best for gaming). Ignore AMDVLK unless a specific game misbehaves.

---

## 6. Gaming — Steam + Proton

```bash
sudo pacman -S steam
sudo pacman -S protonup-qt
```

Steps:

1. **Launch Steam**, sign in. Let it finish updating (it creates `~/.local/share/Steam/compatibilitytools.d/`). Your Dota config downloads via Steam Cloud automatically.
2. **Open ProtonUp-Qt** → "Install for" pick **Steam** → **Add version** → newest **GE-Proton** → **Install**.
   - If ProtonUp-Qt doesn't detect Steam (`Installed compatibility tools: 0`), close it, launch Steam first, then reopen ProtonUp-Qt.
3. In **Steam → Settings → Compatibility**:
   - Enable "Enable Steam Play for all other titles"
   - In the dropdown pick the GE-Proton you installed (it appears at the top above Proton Experimental; if not, restart Steam)
4. **Dota 2** — native Linux client, **no Proton needed**, just Install.
5. **Horror games** (Resident Evil, Silent Hill, etc.) — run automatically via GE-Proton.

> Tip: before buying/installing a game, check [ProtonDB](https://www.protondb.com) — it shows compatibility and launch options (`gamemoderun %command%`, `mangohud %command%`, etc.).

---

## 7. Graphics control (AMD Adrenalin equivalents)

Adrenalin doesn't exist on Linux, but everything it does is covered:

| Adrenalin feature | Linux tool |
|---|---|
| Driver updates | `pacman -Syu` (no separate app) |
| OC / undervolt / fan curves | **CoreCtrl** (or LACT) |
| FPS / temp / usage overlay | **MangoHud** (`mangohud %command%`) |
| Performance boost | **GameMode** (`gamemoderun %command%`) |
| Recording (ReLive) | **OBS Studio** (VAAPI/AMF HW encode) |

**CoreCtrl** (fan curves, power limit, undervolt, per-game profiles):
```bash
sudo pacman -S corectrl
```
⚠️ **Run it WITHOUT `sudo`** — just `corectrl`. It requests root rights internally via a polkit dialog (enter your normal password) only for operations that need it. Running with `sudo` throws cosmetic errors about `.cache`/`/tmp/CoreCtrl.log`.

<img src="assets/corectrl.png" alt="CoreCtrl global profile: fan curve, power limit, voltage/GPU/memory offsets" width="500">

Sensors in the terminal (quick check):
```bash
sudo pacman -S lm_sensors
sudo sensors-detect
sensors
```

---

## 8. RGB keyboard

For controlling RGB (e.g. HyperX Alloy Origins Core), use **OpenRGB**:
```bash
sudo pacman -S openrgb
```
On CachyOS it often picks up the RGB hardware automatically. Launch it, pick the device, set color/effect.

---

## 9. Bonus tweaks (optional)

```bash
sudo pacman -S gamemode lib32-gamemode mangohud
```
- **fstrim** (TRIM for SSD) — on CachyOS `fstrim.timer` is usually enabled by default, verify:
  ```bash
  systemctl status fstrim.timer
  ```
- CachyOS Hello → **Apps/Tweaks** — prebuilt gaming optimizations (kernel parameters). Look through them, but don't change anything blindly.
- **btop** — terminal system monitor (CPU/RAM/disk/network/process list, all live, with graphs). Nicer replacement for `top`/`htop`:
  ```bash
  sudo pacman -S btop
  btop
  ```
  GPU box (temp/usage/vram) doesn't show by default — press the **options** menu (`esc` or the gear, top right) → **Shown boxes** → add **gpu0** to the list (alongside `cpu mem net proc`).

  <img src="assets/BTOP.png" alt="btop with cpu/gpu0/mem/net/proc boxes" width="500">


---

## 10. KDE — global theme & widgets

### Global theme

**System Settings → Appearance → Global Theme**

- CachyOS ships with a clean default theme, but you can switch to anything from the KDE Store directly in-app.
- Click **Get New Global Themes…** (bottom right) → browse → **Install** → **Apply**.
- Popular choices: **Breeze Dark** (built-in), **Layan**, **WhiteSur**, **Catppuccin**.

> Global theme changes the window decoration, colors, icons, and cursor in one shot. You can also swap each component separately: **Colors**, **Icons**, **Cursors**, **Window Decorations** — all in the same Appearance section.

### Widgets

Right-click the desktop → **Add Widgets** (or the panel → right-click → Add Widgets).

Useful widgets to add:

| Widget | What it does |
|---|---|
| **System Monitor** | CPU / GPU / RAM usage on the desktop or panel |
| **Latte Dock** (AUR) | macOS-style animated dock (replaces the bottom panel) |
| **Event Calendar** | Clock + Google/local calendar pop-up |
| **Window Title** | Shows active window name in the panel |
| **Netspeed Widget** | Live upload/download speed in the panel |
| **Memory Usage** | RAM bar in the panel |

To get community widgets: **Add Widgets → Get New Widgets → Download New Plasma Widgets** → search → Install. They land in the widget picker immediately, no reboot needed.

```bash
# Latte Dock (if you want the dock from AUR)
paru -S latte-dock
```

### Virtual desktops (multiple screens/workspaces)

KDE supports multiple virtual desktops — separate workspaces you can switch between (e.g. one for gaming, one for dev, one for browser).

**Set them up:** System Settings → Workspace → Virtual Desktops → **Add** as many as you want, name them, set rows.

**Switch between them:**
- `Ctrl+F1` / `Ctrl+F2` / … — keyboard shortcut per desktop
- `Ctrl+Arrow` — slide left/right through desktops
- Touchpad 4-finger swipe (if configured)

**Pager widget** — shows all your virtual desktops as small boxes in the panel, click to jump:

Right-click panel → **Add Widgets** → search **Pager** → drag to panel.

> Windows are per-desktop by default. You can right-click any window's title bar → **More Actions → Move to Desktop** to send it to a specific one, or **On All Desktops** to pin it everywhere (useful for Discord, music player, etc.).

---

## 11. Dev tools (git, GitHub, editor, AUR)

**git** (and base build tools for compiling AUR packages):
```bash
sudo pacman -S git base-devel
```

Set your git identity (once):
```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

**SSH key for GitHub** — recommended over HTTPS. It avoids username/password (token) prompts entirely, which also sidesteps the credential-dialog freeze described in section 11:
```bash
ssh-keygen -t ed25519 -C "you@example.com"      # press Enter through the prompts
cat ~/.ssh/id_ed25519.pub                         # copy this
```
Then paste it into GitHub → Settings → SSH and GPG keys → New SSH key. Clone with the SSH URL afterwards:
```bash
git clone git@github.com:user/repo.git
```

**AUR helper** — CachyOS ships **paru** preinstalled (the AUR has packages not in the official repos). Usage:
```bash
paru -S package-name
```

**Editor — VS Code / Code - OSS:**
```bash
# Code - OSS (open-source build, from official repos; uses the Open VSX marketplace)
sudo pacman -S code

# OR the official Microsoft build (from AUR; full MS marketplace, includes Pylance/Remote-SSH)
paru -S visual-studio-code-bin
```
For a machine where you'll actually use the Claude Code extension, the official build (`visual-studio-code-bin`) is the smoother choice — see section 11 for why Code - OSS can freeze on sign-in.

---

## 12. FIX: Code - OSS / VS Code freezes on git clone / sign-in

**Symptom:** the whole Code - OSS freezes ("Not Responding") on a private git clone or while signing in (e.g. Claude Code sign-in). A public clone with no auth works fine, the network is fine.

**Cause:** an upstream **Electron bug** — native confirmation dialogs freeze the window on Arch-based distros with Code - OSS **1.123.0 / 1.124.0** (version 1.122.1 doesn't have the issue). Both of those operations open a native dialog (credential prompt / "open external website?"), and it's rendering that dialog that crashes. Tracked at: `microsoft/vscode#321312`, `electron/electron#51988`.

**Fix** — make VS Code draw its own in-window dialogs instead of native ones:

Command Palette (`Ctrl+Shift+P`) → **Preferences: Open User Settings (JSON)** → add:
```json
{
  "window.dialogStyle": "custom"
}
```
Then **fully quit and relaunch** (not just reload window).

Or edit from the terminal (merge the line into the existing `{ }`):
```
~/.config/Code - OSS/User/settings.json
```

> Once Electron is fixed in a future update, you can safely drop the setting (but you don't have to — custom dialogs work fine). Alternative — pin Code - OSS to 1.122.1 and add it to `IgnorePkg` in `/etc/pacman.conf` — also works, but holds updates back, so the custom-dialog setting is the cleaner option.

---

## Quick command summary

```bash
# After install
sudo pacman -Syu

# Dev tools
sudo pacman -S git base-devel
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
ssh-keygen -t ed25519 -C "you@example.com"   # add the .pub to GitHub
sudo pacman -S code                            # Code - OSS  (or: paru -S visual-studio-code-bin)

# Gaming
sudo pacman -S steam protonup-qt
# → Steam login → ProtonUp-Qt: Add GE-Proton → Steam Settings: Steam Play for all titles

# GPU check
sudo pacman -S mesa-utils
glxinfo | grep "OpenGL renderer"

# Graphics control
sudo pacman -S corectrl          # run WITHOUT sudo
sudo pacman -S lm_sensors && sudo sensors-detect

# RGB
sudo pacman -S openrgb

# Bonus
sudo pacman -S gamemode lib32-gamemode mangohud
sudo pacman -S btop
```
