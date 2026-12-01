# Custom Arch + Hyprland System Setup

This repository contains my custom **Hyprland**, **Waybar**, **SDDM**, and **Wallpaper** configuration so I can replicate the exact same setup on any new system.

## Structure
- `ui/hypr/` — Hyprland configuration (`hyprland.conf`, `configs/`, `UserConfigs/`).
  - Windows are set to **100% opacity** (`inactive_opacity = 1.0`, per-app opacity rules disabled) while keeping blur and background effects enabled.
- `ui/waybar/` — Waybar configuration and styles (`configs/`, `style/`, `Modules*`).
  - Minimal bottom bar with only **Time** (`clock`), **Settings** (`custom/settings`), **Wi-Fi** (`network`), and **Power** (`custom/power`).
  - Transparent bar background (`background: transparent; border: none;`) with no box layout.
- `wallpapers/` — Custom wallpapers.

## How to Apply on a New System

### 1. Copy Configs
```bash
# Hyprland
mkdir -p ~/.config/hypr
cp -r ui/hypr/* ~/.config/hypr/

# Waybar
mkdir -p ~/.config/waybar
cp -r ui/waybar/* ~/.config/waybar/
ln -sf ~/.config/waybar/configs/"[TOP & BOT] SummitSplit-glass" ~/.config/waybar/config
ln -sf ~/.config/waybar/style/"[Light] Obsidian Glow.css" ~/.config/waybar/style.css

# Wallpapers
mkdir -p ~/wallpaper
cp -r wallpapers/* ~/wallpaper/
```

### 2. Set Hyprland as Default Session in SDDM
```bash
sudo mkdir -p /var/lib/sddm && sudo tee /var/lib/sddm/state.conf > /dev/null << 'EOF'
[Last]
Session=/usr/share/wayland-sessions/hyprland.desktop
EOF
sudo tee -a /etc/sddm.conf > /dev/null << 'EOF'

[Users]
RememberLastSession=true
EOF
```

### 3. Reload Hyprland & Waybar
```bash
hyprctl reload
pkill -SIGUSR2 waybar
```
