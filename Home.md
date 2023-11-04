# Welcome to the Yocto Text Editor wiki!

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
If no file is specified then when trying to save with Ctrl-S, you will be asked to enter the file name.<br>
Example:<br>
`yocto /etc/os-release`


## Basic Keybindings:
* Save: Ctrl-S
* Exit: Ctrl-C
* Go to start of line: Ctrl-A
* Go to end of line: Ctrl-E

You can edit them in `keybindings.h`


## Legacy version (pre 0.7)
* Press 1 to read a document.
* Press 2 to overwrite a document (replace its content).
* Press 3 to write to the end of the last line of a document.
* Press 4 to quit the app (exit). 

## v0.7.x
The first argument (option) should be the mode <br>
The second argument is the file example `yocto -w hello-world`
> Warning:
> You can only insert up to 500 characters anything more will be cut.

**modes** (from --help)<br>
```
   -i,  --interacive        Interactive mode aka legacy                       
   -w   --write             Write to file                                     
   -r   --read              Read file                                         
   -rl  --read-lines        Read with the line number before each line        
   -e,  --show-ends         Display $ at end of each line                     
   -sn  --single-number     Print total line number at the start              
   -h   --help              Display this help and exit                        
   -v   --version           Output version information and exit               
Examples:                                                                     
    yocto -sn ~/text.txt    Read text.txt without printing the lines          
    yocto -i                Start program in interactive mode
```
                                                                 
## Related images (of older versions)
 
![Screenshot from 2023-07-28 21-08-18a](https://github.com/ikozyris/yocto/assets/80053394/6424927f-5dc7-49ca-8207-3afae4445447)

### License
    Copyright (C) 2023  ikozyris
    Copyright (C) 2023  gkozyris

    This program is free software: you can redistribute it and/or modify
    it under the terms of the GNU General Public License as published by
    the Free Software Foundation, either version 3 of the License, or
    (at your option) any later version.
    This program is distributed in the hope that it will be useful,
    but WITHOUT ANY WARRANTY; without even the implied warranty of
    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
    GNU General Public License for more details.
    You should have received a copy of the GNU General Public License
    along with this program.  If not, see <https://www.gnu.org/licenses/>.

