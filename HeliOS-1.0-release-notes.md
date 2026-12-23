# HeliOS 1.0 (Eclipse)

The first release of HeliOS, a light desktop system based on Debian 13 with XFCE, by AkashaVyom Labs.

## Which file do I need?

| Edition | File | For |
|---|---|---|
| **Standard** | `helios-1.0-eclipse-install-amd64.iso` | Most people. Choose this if you are not sure. |
| **Dev (Beta)** | `helios-1.0-eclipse-dev-install-amd64.iso` | Programmers. Same system with coding tools installed. |

## What's inside

- HeliOS boot menu and installer
- Animated eclipse login screen
- Dark HeliOS panel with its own menu button and workspace switcher
- Interview Studio and AlgoField shortcuts on the desktop

**Dev also has:** Visual Studio Code, Python 3 (pip and venv), Node.js and npm, Java, C/C++ tools with CMake and GDB, Git and SQLite.

## Before you install

- You need a 64-bit Intel or AMD PC, 2 GB of memory (4 GB is better) and 20 GB of disk space.
- **Internet is needed during installation.** It can take an hour or more on a slow connection.
- **"Use entire disk" erases everything on that disk, including Windows.** Back up first, or try HeliOS in VirtualBox.

Step-by-step guide: https://helios.akashavyomlabs.workers.dev/#install

## Check your download

Windows: `certutil -hashfile helios-1.0-eclipse-install-amd64.iso SHA256`
Linux: `sha256sum helios-1.0-eclipse-install-amd64.iso`

The result must match the `.sha256` file for your edition.

## Known issues

- Some installer screens still say Debian.
- Dev is in beta and has had less testing than Standard.
- Installing beside Windows has not been tested.

HeliOS is based on Debian. It is an independent project and is not affiliated with or endorsed by the Debian Project.
