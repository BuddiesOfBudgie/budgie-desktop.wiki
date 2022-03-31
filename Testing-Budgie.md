We recommend that when creating an issue that first you test with the latest available version of budgie.

Please do look at the GitHub releases to confirm the latest release.

Some distros provide up-to-date "git" versions of each component.  If possible please try these packages on a separate machine / in a virtual machine.

## Ubuntu

Ubuntu provides a daily built PPA based on the latest available stable release - LTS releases are not necessarily the latest stable.

https://launchpad.net/~ubuntubudgie-dev/+archive/ubuntu/budgie-desktop-test

    sudo add-apt-repository ppa:ubuntubudgie-dev/budgie-desktop-test
    sudo apt-get update
    reboot --

To remove the PPA and return to the distro provided package

    sudo ppa-purge ppa:ubuntubudgie-dev/budgie-desktop-test
    reboot --

## Arch 

TBD
