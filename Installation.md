> Everywhere in this guide **$** means user shell and **#** means root shell.

## Prerequisites

Any system running minimal installation of [Ubuntu 20.04 LTS](https://ubuntu.com/tutorials/install-ubuntu-desktop#1-overview) with git installed. It is currently the only supported and tested distribution.

## Getting the source

Installation from source is currently the only supported method, and distribution packages are not currently planned.

To get the source, simply run:

```Shell
$ git clone https://github.com/Hipuranyhou/zigtoucher.git
```

## Installation

We provide an installation script, which should set up everything. It installs all dependencies using apt and external dependencies from source ([gr-foo](https://github.com/bastibl/gr-foo), [gr-ieee802-15-4](https://github.com/bastibl/gr-ieee802-15-4), [gr-zigbee](https://github.com/Hipuranyhou/gr-zigbee) and [scapy-radio](https://github.com/Hipuranyhou/scapy-radio)). This script is interactive and will ask along the way. Please, for minimal pain after, inspect it beforehand and answer yes to everything when running it. Do **not** run this script as root.

```Shell
$ cd zigtoucher
$ ./setup-ubuntu-20.04.4-desktop-amd64.sh
```

**We are done now!** Let's continue with [configuring](Configuration) zigtoucher.
