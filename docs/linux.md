# Installing on Linux

Download the package for your architecture and check it against `SHA256SUMS` on the [Linux download page](https://kinode.tv/download#linux). The page lists the current filenames and commands.

The packages carry their own Node runtime and the same full ffmpeg as the Windows installer, so nothing else needs installing for playback to work. They set up a systemd service called `kinode-media-server` that starts with the machine. When it's running, open `http://localhost:5466`, or the machine's address on port 5466 from another device, and create the first account.

## What you need

- 64-bit Linux, x64 or arm64. No 32-bit build.
- systemd
- glibc 2.28 or newer: Debian 10, Ubuntu 20.04 and anything later
- The server runs as its own `kinode` user, which needs to be able to read your media folders

Tested on Ubuntu 24.04 with an NVIDIA card.

## Ubuntu, Debian, Mint

Use the `.deb` for `amd64` (Intel or AMD) or `arm64` (64-bit ARM). In the download folder, run `sudo apt install` followed by `./` and the exact downloaded filename. To update, install the new `.deb` the same way. See the [Linux download page](https://kinode.tv/download#linux) for commands with the current filenames.

## Any systemd distribution

Download the tarball for x64 (Intel or AMD) or arm64 (64-bit ARM). In the download folder, run `tar xzf` followed by the exact downloaded filename. Change into the folder that was extracted, then run `sudo ./install.sh`. See the [Linux download page](https://kinode.tv/download#linux) for commands with the current filenames.

Add `--open-firewall` to open the port in ufw or firewalld. The tarball install updates itself from Settings, Updates.

## Raspberry Pi and other ARM boards

The arm64 builds have **not** been run on real ARM hardware yet. If you try one, please [open an issue](https://github.com/KinodeLLC/KinodeMediaServer/issues/new/choose) and say how it went, even if it just worked.

What should matter:

- You need the **64-bit** Raspberry Pi OS (or another 64-bit OS). The 32-bit one won't run it. `uname -m` should say `aarch64`.
- A Pi 4 or Pi 5. Older Pis are 32-bit or too slow.
- Files that play as they are should be fine. Converting video on a Pi will be slow, so it's best with files your devices can already play.

## Docker

The downloaded Compose template references a registry image. It does not build an image from the Linux tarball. If you have registry access, follow the pull instructions. Otherwise, download the matching tarball and Docker files and follow the [maintained local build steps](https://kinode.tv/docs#linux-docker), including starting Compose with `--pull never` after building the image.

## Uninstalling

```
sudo apt remove kinode-media-server        # .deb, keeps your library
sudo /opt/kinode-media-server/uninstall.sh  # tarball, keeps your library
```

Your media files are never touched. The server only reads them.

More in the Linux section of the docs: https://kinode.tv/docs#linux
