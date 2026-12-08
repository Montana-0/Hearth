# Hearth

Hearth is a living-room player. It puts a television interface on libVLC: a home screen, folders you add yourself, disc playback, and controls that make sense from a couch.

Downloads are on the [Releases](https://github.com/Montana-0/Hearth/releases) page.

## Windows

Use the setup file for a first install. It installs Hearth, then offers the matching VLC libraries when they are not already on the PC.

- `Hearth-x64-installer.exe` for 64-bit Windows
- `Hearth-arm64-installer.exe` for Windows on ARM

These two files are the programs an existing copy replaces:

- `Hearth-x64.exe`
- `Hearth-arm64.exe`

Run the installer once. Later versions replace `hearth.exe` and leave the VLC libraries, settings, and library where they are.

## Linux

`Hearth.AppImage` is the 64-bit Linux download that updates itself. It carries its own VLC libraries. Mark it executable and run it.

These four install and run. They do not update from GitHub right now. Apt, dnf, snap, and Flatpak do not watch this release, and Hearth does not download a new package for them. A newer version means downloading the new file and installing it again.

- `hearth_amd64.deb` for Debian and Ubuntu. It uses the distro `vlc` package.
- `hearth-0.2.1-1.x86_64.rpm` for Fedora and openSUSE. It uses the distro `vlc` package. The version numbers in the file name follow the release.
- `hearth_0.2.1_amd64.snap`. This snap is not in the Snap Store, so `snap refresh` will not fetch a newer one.
- `hearth.flatpak`. This bundle is not on Flathub, so `flatpak update` will not fetch a newer one.

The AppImage, snap, and Flatpak carry their own VLC libraries. Linux on ARM is not published yet.

## Updates

An AppImage or a Windows install checks [packaging/update.json](https://github.com/Montana-0/Hearth/blob/main/packaging/update.json) on this repository. That file stays at the same address. Each new release updates the version and the download links inside it. The links point at the plain Windows programs and the AppImage, not at the setup files or the other Linux packages.

A `.deb`, `.rpm`, snap, or Flatpak shows a note in Settings to use its package tool. That tool has nothing to install until Hearth is published through a real apt repository, dnf repository, the Snap Store, or Flathub.
