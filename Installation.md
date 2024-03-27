# Installation 🔧
## Requirements ⚠️

### Compatibility 💻
- The dotfiles are compatible only with Arch based systems
- You can try to install manually the dotfiles on other distros, but some scripts just won't work.

### Dependencies 
I use some apps not pre-included in the default Garuda Linux desktop. Please install them before using my dotfiles
to avoid any potential graphical issues.
- swaylock-effects (https://github.com/mortie/swaylock-effects)
- rofi-lbonn-wayland (https://github.com/lbonn/rofi) *using wofi by default on sway*
- waybar
- neofetch
- cava
- foot
- hyprland (optional, if you don't want to use it, just remove the hypr folder)
- mpd
- mpc
- catppuccin-cursors-macchiato
- ttf-font-awesome
- nerd-fonts (I installed them all by default)
- hyprpicker
- pipewire (who still uses pulseaudio on a wayland setup ?)
- wireplumber
- nwg-launchers
- mako
- most
- pavucontrol
- swayfx (if you just want sway, comment the swayfx line in the sway/config file)

If you want to install them manually :
```bash
paru -S swaylock-effects rofi-lbonn-wayland waybar neofetch cava foot hyprland-git mpd mpc catppuccin-cursors-macchiato ttf-font-awesome nerd-fonts hyprpicker pipewire wireplumber nwg-launchers mako most pavucontrol swayfx
```

> The Install script will install the required dependencies for you.
{.is-info}


## Ctrl+C Ctrl+V 😏
You'll need to install the dependencies yourself.
After you installed the dependencies (some may be missing depending of your distro), just clone the repository and copy/paste the files in the .config directory :

*Example* :
```bash
git clone https://github.com/yurihikari/garuda-sway-config.git
cp -r garuda-sway-config/* ~/.config
```

Or simply pick what you need from the files, and use it in your own.

For the nwgbar icons, you can use the included script to install them (install.sh inside the nwgbar-icons folder)

Reboot and enjoy.

## Install Script ✈️
**Disclaimer** : This was only tested on fresh Garuda Linux Sway installs and EndeavorOs using community sway edition. I am not responsible for any damage the script may cause, even though it's unlikely.
Run the **install.sh** script located at the root of the repository directory to install the dotfiles and its dependencies.

```bash
git clone https://github.com/yurihikari/garuda-sway-config.git
cd ./garuda-sway-config
./install.sh
# You'll have some interactions sometime, it's not fully automatized
```

Reboot and enjoy.

This will work assuming you already have a working Desktop Environment. If you don't, make sure you install Sway/Hyprland first using official methods. I'll probably make a script to install Sway/Hyprland and the dotfiles on barebones Arch Linux Distro based installs later if I have the time.

Feel free to contribute and make a pull request if you want to add something to the script, or create your own script.

## Post Install
There may be some issues after the install, like the audio icon in the bar not appearing and the temperature.

**For the audio** : Make sure pipewire and wireplumber are installed and running, either as a service or in the background by launching them. You can edit the startup script in the `hypr/scripts` folder and add the line `wireplumber &` if necessary (pipewire is already written in it).

**For the temperature** : We get the temperature from hwmon. You need to locate the temp1_input somewhere in the `/sys/class/hwmon/...` and put the correct value in both backgroundless and background config of the waybar for both Hyprland and Sway (`hypr/waybar/config` and `hypr/waybar/config-background` for example) :
```json
"temperature": {
    // "thermal-zone": 2,
    "hwmon-path": "/sys/class/hwmon/hwmon1/temp1_input", // << Change the path here
    "critical-threshold": 80,
    // "format-critical": "{temperatureC}°C ",
    "format": "  {temperatureC}°C"
}
```
In my current laptop, the path is as above but on another laptop like a Dell Inspirion 2in1 I have, the path is `/sys/class/hwmon/hwmon2/temp1_input`. Take that as a hint.

**For the brightness** : As of now, if you use a desktop with a monitor, it won't appear no matter what (if it does, lucky you?). I only support laptops for now.