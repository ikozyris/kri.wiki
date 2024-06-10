
# Why use Yocto?
Yocto is:
1. Built for speed (see benchmarks) <br>
  spoiler: by far the fastest
3. The interface is nice and easy to use.
4. Easy to understand code
5. Source code is less than 1K lines

Do you need anything else? Open a discussion.

# Installation Instructions
Install required dependencies
```
sudo apt install libncurses-dev g++ make
```
Clone the repo
```
git clone https://github.com/ikozyris/yocto
cd yocto
```
Build and Install
```
make build
make install
```
The binary is installed on `~/.local/bin` make sure that the directory exists and is in the $PATH.
Alternatively, copy it to a directory which is in the path; e.g., `/usr/bin`.

# Usage
Until a 0.8 stable is released (backport 0.7 stuff), there will be only one (optional) parameter: the file. <br>
If no file is specified, then when trying to save with Ctrl-S, you will be asked to enter the file name.<br>
Example:<br>
`yocto /etc/os-release`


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

## Related images
Makefile on Yocto<br>
![image](https://github.com/ikozyris/yocto/assets/80053394/c6e181cf-40d0-4139-8675-9732d83c93b5)
<br><br>headers/gapbuffer.hpp <br>
![image](https://github.com/ikozyris/yocto/assets/80053394/0e674d52-4a18-4ffd-a305-17ed1e2a84f2)