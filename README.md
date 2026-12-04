# Linux on android: Termux Desktops
an application that can turn an Android device into a mini Linux system without requiring root access.

# Download
1. download and install termux from F-Droid https://f-droid.org/
2. download and install termux x11 https://github.com/termux/termux-x11/releases

Settings before opening the app:
- Turn off battery saver / battery restriction for Termux and Termux-X11 apps
- Turn on developer options, then enable "Disable Child Process Restrictions" option

# Termux Native
Run Linux directly within the Termux app on Android using Termux's native packages (without emulation layers like proot or chroot) and without requiring root access.

1. Open Termux and run the following commands one by one

        pkg update
        pkg upgrade
        pkg install tur-repo
        pkg install x11-repo
        pkg install termux-x11-nightly
        pkg install pulseaudio
        pkg install wget
        pkg install git
        termux-setup-storage

2. Install XFCE4

        pkg install xfce4
   
3. Create launcher script

        nano ~/space

Copy the [launcher.handpone.sh](https://github.com/alimuchlisons/Termux-Desktops/blob/main/Documentation/Termux%20Native/launcher.handpone.sh) script for mobile use only, and the [launcher.monitor.sh](https://github.com/alimuchlisons/Termux-Desktops/blob/main/Documentation/Termux%20Native/launcher.monitor.sh) script for those who want to connect to a monitor with the appropriate DPI. Copy them from this repository, save them, and then run the following series of commands

        chmod +x space
        nano ~/.bashrc
        alias n="~/space"
        source ~/.bashrc

launch the termux native from termux and termux X11

        n

4. Create shutdown shortcut

        cd ~/Desktop
        nano shutdown.desktop

Paste [shutdown.desktop](https://github.com/alimuchlisons/Termux-Desktops/blob/main/Documentation/Termux%20Native/shutdown.desktop) command from this repo, and save

_____

Credit to:

- [byfebian](https://github.com/byfebian) and [LinuxDroidMaster](https://github.com/LinuxDroidMaster) to create an amazing project.
