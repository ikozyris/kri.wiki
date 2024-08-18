
# Why use Yocto?
Yocto is:
1. Built for speed (see [benchmarks](https://github.com/ikozyris/yocto/wiki/Performance-&-Benchmarks)) <br>
  spoiler: by far the fastest
3. The interface is nice and easy to use.
4. Easy to understand code

Do you need anything else? Open a discussion.

# Installation Instructions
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
Alternatively, it can be installed to `~/.local/bin`, which does not exit in all distros.

# Usage
`yocto file -ro` Open file in read-only mode <br>
`yocto file` Open file <br>
`yocto` Just start, will ask for filename on save <br>

## Basic Keybindings:
* Save: Ctrl-S
* Exit: Ctrl-C
* Go to start of line: Ctrl-A
* Go to end of line: Ctrl-E
* Recalculate x axis offset: Alt-U
    * the offset is created when a UTF-8 point is inserted
* Enter built-in terminal: Alt-C
* Show info: Alt-I (also command _stats_ in terminal)

You can edit them in `keybindings.h`

Terminal commands:
- **scroll**      Scroll to specific line
- **resetheader** Clear the header (top bar) and write "Yocto" to it
- **usage**       Display shared memory usage (more than actual), PID of process
- **stats**       Show debugging info (gap, buffer size, length of line...)
- **help**        Lists these commands
advanced:
- **run**       Run a command
- **shrink**    Shrink buffer sizes to fit text (reduce RAM usage)
- **setgap**    Increase the start of gap

## images
Makefile on Yocto<br>
![image](https://github.com/ikozyris/yocto/assets/80053394/22b96fd7-e82f-430e-96d4-9e8e1522d80e)
<br><br>headers/gapbuffer.hpp <br>
![image](https://github.com/ikozyris/yocto/assets/80053394/7781763c-7b75-4487-a54e-92110a2d196e)