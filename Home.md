# Why use kri?
1. Built for speed (see [benchmarks](https://github.com/ikozyris/kri/wiki/Benchmarks-&-Performance)) <br>
  spoiler: by far the fastest
3. The interface is nice and easy to use
4. Simple and easy to understand code encourages contributions

What are the use cases for kri?<br>
Kri was never built to replace your IDE, these are far more complex (and slow).
It is designed as a simple text editor for simple editing tasks such as editing a config file, or a small code change.
One use case would be editing a file in a headless server or an embedded device where storage is precious and there is no space for complexity. Kri is configured at compile time to avoid putting unnecessary parts (like syntax highlighting) in the binary.
When compiled with minimum components, it can be as little as **35 kilobytes** (ed is 62kB, nano 283kB, vim.tiny 1.8MB).

Do you need anything else? Open a [discussion](https://github.com/ikozyris/kri/discussions).

# Installation Instructions

### Install required dependencies

Debian: `apt install libncurses-dev make gcc git` <br>
Arch: `pacman -S ncurses make gcc git` <br>
Fedora: `dnf install ncurses-devel make gcc git` <br>

### Clone the repo
```
git clone https://github.com/ikozyris/kri.git
cd kri
```
### Build and Install
```
make build
make install
```
The binary is installed by default on `~/.local/bin/kri` ([XDG user executables location](https://specifications.freedesktop.org/basedir/latest/#variables)). Make sure the installation directory is in the PATH as some distributions violate the standard. In any case, the install directory is configurable in the (see `PATHT` variable in the Makefile), so you may as well install it at `/usr/bin/`.


------

There is a also an [AUR package](https://aur.archlinux.org/packages/kri/) which is prefered for automatic updates.