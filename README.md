# Linux on android: Termux Desktops
an application that can turn an Android device into a mini Linux system without requiring root access.

# Download
1. download and install termux from F-Droid https://f-droid.org/
2. download and install termux x11 https://github.com/termux/termux-x11/releases

Settings before opening the app:
1. Turn off battery saver / battery restriction for Termux and Termux-X11 apps
2. Turn on developer options, then enable "Disable Child Process Restrictions" option

# Termux Native
Run Linux directly within the Termux app on Android using Termux's native packages (without emulation layers like proot or chroot) and without requiring root access.

Open Termux and run the following commands one by one

    pkg update
    pkg upgrade
    pkg install tur-repo
    pkg install x11-repo
    pkg install termux-x11-nightly
    pkg install pulseaudio
    pkg install wget
    pkg install git
    termux-setup-storage

Install XFCE4

    pkg install xfce4
   
Credit to:

- [byfebian](https://github.com/byfebian) and [LinuxDroidMaster](https://github.com/LinuxDroidMaster) to create an amazing project.
