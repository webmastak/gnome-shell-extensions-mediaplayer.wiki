### Via extensions.gnome.org

  * https://extensions.gnome.org/extension/55/media-player-indicator/

### Via a release on GitHub (Please note that only the latest release is supported) 

  * https://github.com/JasonLG1979/gnome-shell-extensions-mediaplayer/releases

### Packages

  * Arch Linux - [AUR package](https://aur.archlinux.org/packages/gnome-shell-extension-mediaplayer-git) by Alucryd

### Manual installation

Git branch `master` works with GNOME Shell 3.18 up to 3.24.

Dependencies: automake, gnome-common, gettext, glib2 devel files

#### Installing the Dependencies in Ubuntu/Debian:

```sudo apt-get install git automake gnome-common gettext libglib2.0-dev```

#### Installing the Dependencies in Fedora:

```sudo dnf install git automake gnome-common gettext glib2-devel```

#### Clone the git repo:
```
git clone https://github.com/JasonLG1979/gnome-shell-extensions-mediaplayer.git
cd gnome-shell-extensions-mediaplayer
```

#### System-wide:

    ./autogen.sh
    make
    sudo make install

#### In your ~/.local directory:

    ./autogen.sh
    make install-zip

Restart the shell and then enable the extension.