# Why use kri?
1. Built for speed (see [benchmarks](https://github.com/ikozyris/yocto/wiki/Performance-&-Benchmarks)) <br>
  spoiler: by far the fastest
3. The interface is nice and easy to use
4. Simple and easy to understand code encourages contributions

What are the use cases for kri?<br>
Kri was never built to replace your IDE, these are far more complex (and slow).
It was designed as a simple text editor for simple editing tasks such as editing a config file, or a small code change.
One use case would be editing a file in a headless server or an embedded device where storage is precious and there is no space for complexity. Kri is configured at compile time to avoid putting unnecessary parts (like syntax highlighting) in the binary.
When compiled with minimum components, it can be as little as **35 kilobytes** (ed is 62kB, nano 283kB, vim.tiny 1.8MB).

Do you need anything else? Open a [discussion](https://github.com/ikozyris/yocto/discussions).

# Installation Instructions
## Build from source
Install required dependencies

Debian: `apt install libncurses-dev make gcc git` <br>
Arch: `pacman -S ncurses make gcc git` <br>
Fedora: `dnf install ncurses-devel make gcc git` <br>

Clone the repo
```
git clone https://github.com/ikozyris/yocto
cd yocto
```
Build and Install
```
make build
sudo make install
```
The binary is installed on `/usr/bin`. <br>
Alternatively, it can be installed to `~/.local/bin`, which does not exist in all distros.

## AUR Package
If you have yay installed:
```
yay -S kri
```

Or else:
```
git clone https://aur.archlinux.org/kri.git
cd kri
makepkg -si
```

# Usage
`kri file -ro` Open file in read-only mode <br>
`kri file` Open file <br>
`kri` Just start, will ask for filename on save <br>

## Basic Keybindings:
* Save: Ctrl-S
* Exit: Ctrl-X
* Go to start of line: Ctrl-A
* Go to end of line: Ctrl-E
* Enter built-in terminal: Alt-C
* Show info: Alt-I (also command _stats_ in terminal)

You can edit them in `keybindings.h`

Terminal commands:
- **scroll**      Scroll to specific line
- **resetheader** Clear the header (top bar) and write "kti" to it
- **usage**       Display memory usage (PSS), PID of process
- **stats**       Show debugging and maybe useful info (buffer size, length of line, total lines...)
- **help**        Lists these commands
advanced:
- **run**       Run a command in shell
- **shrink**    Shrink buffer sizes to just fit text (reduce RAM usage)

## images
main.cpp on kri<br>
![main.cpp on kri](https://github.com/user-attachments/assets/40355c88-4061-4ee9-8e37-678846e76d7c)
<br><br>headers/gapbuffer.hpp <br>
![gapbuffer header file in kri](https://github.com/ikozyris/yocto/assets/80053394/7781763c-7b75-4487-a54e-92110a2d196e)