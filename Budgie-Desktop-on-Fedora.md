Budgie Desktop is officially supported and available through the Fedora repositories as of Fedora 37 and later releases. No use of COPR or other third-party repos is required to get the official Budgie Desktop experience.

If you have problems with the packaging of Budgie Desktop under Fedora, **file them on the [Red Hat issue tracker](https://bugzilla.redhat.com)** so they are able to be more easily assigned and tracked. If you have an issue with Budgie Desktop itself, it should be filed on our issue tracker.

It is recommended (*until a Fedora Budgie Spin is available - goal being F38*) to install Budgie Desktop on top of an existing Fedora Workstation installation. You can do so by following the Required section below, although our Suggestions are worth taking a look at too!

# Required

To get Budgie Desktop, run `sudo dnf install budgie-desktop`. This package will pull in a variety of dependencies and important components such as:

- `budgie-control-center`: used in lieu of GNOME Control Center
- `budgie-desktop-view`: for desktop icon support
- `budgie-screensaver`: for screen locking.
- `lightdm` and `slick-greeter`: recommended as the login greeter / manager instead of GDM. GDM requires GNOME Shell, which may be desired for removal should you wish to have only Budgie on your system, and *may* introduce conflicts with screen locking.

# Suggestions

## Removal of GDM and GNOME Shell

If you wish to remove GNOME Shell and GDM, follow the instructions below after switching over to Budgie Desktop. These steps will uninstall some of the "GNOME Stack" that will not be necessary under Budgie, as well as switches over your display manager. Do not be alarmed if during the removal of GDM and GNOME Shell that you are logged out or need to "hard reboot".

1. `sudo systemctl -f enable lightdm`
2. `sudo dnf remove --setopt protected_packages= gnome-control-center gnome-shell gdm`

## Iconography and Theming

Budgie Desktop under Fedora has `materia-gtk-theme` and `papirus-icon-theme` as `Suggests` (suggested packages). These packages can help to create a more consistent system-wide user experience.

1. `sudo dnf install materia-gtk-theme papirus-icon-theme`
2. Open up Budgie Desktop Settings by opening up the Budgie Menu and typing `Budgie Desktop Settings` (or a sufficient amount of text to narrow down the results). You can also find if under the System Tools category. Under the Style category, choose a Materia theme such as `Materia-dark` for Widgets and `Papirus` for Icons.
3. Optional: Turn off `Built-in theme`. Budgie 10.7 will introduce a brand new internal theme, so if you want to get the latest goodies as soon as 10.7 is out then you can keep the internal theme toggled on.