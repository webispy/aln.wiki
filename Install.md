# Linux

## Ubuntu

Supports the following versions:

* 24.04 (Noble Numbat) - amd64
* 24.04 (Noble Numbat) - arm64
* 24.04 (Noble Numbat) - armhf
* 22.04 (Jammy Jellyfish) - amd64
* 22.04 (Jammy Jellyfish) - arm64
* 22.04 (Jammy Jellyfish) - armhf
* 20.04 (Focal Fossa) - amd64
* 20.04 (Focal Fossa) - arm64
* 20.04 (Focal Fossa) - armhf

### Ubuntu 24.04 (Noble)

Create the `/etc/apt/sources.list.d/aln.list` file with following content:

    deb [trusted=yes] https://webispy.github.io/aln/ubuntu/ noble main

Install

    sudo apt update
    sudo apt install aln libaln-dev

### Ubuntu 22.04 (Jammy)

Create the `/etc/apt/sources.list.d/aln.list` file with following content:

    deb [trusted=yes] https://webispy.github.io/aln/ubuntu/ jammy main

Install

    sudo apt update
    sudo apt install aln libaln-dev

### Ubuntu 20.04 (Focal)

Create the `/etc/apt/sources.list.d/aln.list` file with following content:

    deb [trusted=yes] https://webispy.github.io/aln/ubuntu/ focal main

Install

    sudo apt update
    sudo apt install aln libaln-dev

## Fedora

Supports the following versions:

* 40 (Released 2024-04-23) - x86_64
* 39 (Released 2023-11-07) - x86_64
 
### Fedora 40

Create the `/etc/yum.repos.d/aln.repo` file with following content:

    [aln]
    name=aln
    baseurl=https://webispy.github.io/aln/fedora/40
    enabled=1
    gpgcheck=0

Install

    dnf update
    dnf install aln aln-devel

### Fedora 39

Create the `/etc/yum.repos.d/aln.repo` file with following content:

    [aln]
    name=aln
    baseurl=https://webispy.github.io/aln/fedora/39
    enabled=1
    gpgcheck=0

Install

    dnf update
    dnf install aln aln-devel

# macOS

Add [webispy/homebrew-aln](https://github.com/webispy/homebrew-aln) Tap to Homebrew using the following command:

    brew tap webispy/aln

Install

    brew install aln

Remove

    brew uninstall aln
    brew untap webispy/aln

# Windows

The ALN supports the `vcpkg` [custom registry](https://github.com/webispy/aln-vcpkg-registry). After installing `vcpkg` by referring to the guide below, you can install the ALN through the `--overlay-ports` option.

    git clone https://github.com/webispy/aln-vcpkg-registry.git
    git clone https://github.com/microsoft/vcpkg.git

    cd vcpkg
    ./bootstrap-vcpkg.sh

    ./vcpkg install aln --overlay-ports=../aln-vcpkg-registry/ports

