# Custom Hyprland + Waybar + Live Wallpaper Setup

![Desktop Screenshot](screenshots/desktop.png)

A clean, minimal, and fast **Hyprland + Waybar + SDDM** desktop setup with **live video wallpapers**. Designed on Arch Linux, but **works on any Linux distribution** running Wayland & Hyprland (Fedora, Ubuntu, NixOS, openSUSE, etc.).

## Highlights
- **100% Opaque Window Content:** Crisp, readable windows (`inactive_opacity = 1.0`, per-app opacity rules disabled) while keeping background blur and layer effects.
- **Minimal Transparent Waybar:** Bottom bar with only **Time**, **Settings**, **Wi-Fi**, and **Power** — no clutter, no box border.
- **Live Video Wallpapers:** Smooth looping `.mp4` wallpapers in `wallpapers/` (compatible with `mpvpaper` / `swww` on any Linux distro).
- **SDDM Default Session:** Configured to remember and default to Hyprland on login.

## Requirements (Any Linux Distro)
- `hyprland`
- `waybar`
- `mpvpaper` (for live `.mp4` wallpapers)
- `sddm` (optional, for login manager)

## Quick Install

```bash
git clone https://github.com/mohammedishaqj/custom-arch-hyprland.git
cd custom-arch-hyprland

# 1. Hyprland
mkdir -p ~/.config/hypr
cp -r ui/hypr/* ~/.config/hypr/

# 2. Waybar
mkdir -p ~/.config/waybar
cp -r ui/waybar/* ~/.config/waybar/
ln -sf ~/.config/waybar/configs/"[TOP & BOT] SummitSplit-glass" ~/.config/waybar/config
ln -sf ~/.config/waybar/style/"[Light] Obsidian Glow.css" ~/.config/waybar/style.css

# 3. Live Wallpapers
mkdir -p ~/wallpaper
cp -r wallpapers/* ~/wallpaper/
```

### Run Live Wallpaper (Any Linux + Wayland)
```bash
mpvpaper -o "no-audio loop" '*' ~/wallpaper/minecraft_clip_14s_enhanced.mp4
```

### Set Hyprland as Default Session in SDDM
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

### Reload
```bash
hyprctl reload
pkill -SIGUSR2 waybar
```
