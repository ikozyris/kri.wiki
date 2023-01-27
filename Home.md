# Welcome to the Yocto Text Editor wiki!

# Installation Instructions

**Download the latest release:**

_Source Code (Recommended)_
<br>
https://github.com/ikozyris/yocto/archive/refs/tags/v0.7.2.zip
<br>
## Compile
 > unless you have downloaded precompiled binaries

locate the folder which you have downloaded the file (Usually it is on /home/USERNAME/Downloads/) 
<br>
```
unzip yocto-0.7.2.zip
make build
sudo make install
```
## Run the executable

### For Linux
Open terminal with Ctrl+Alt+T and type;
`yocto`
### For windows
If you have the .exe, just double-click on the file in the file manager.
<br>
Else, if you have the executable file you compiled or downloaded run on cmd:
<br>
``.\yocto``



# Usage

`` yocto --help ``

### Legacy version (pre 0.7)
* Press 1 to read a document.
* Press 2 to overwrite a document (replace its content).
* Press 3 to write to the end of the last line of a document.
* Press 4 to quit the app (exit). 

### v0.7
The first argument (option) should be the mode <br>
The second argument is the file example `yocto -w hello-world`
> Warning:
> You can only insert up to 500 characters anything more will be cut.

**modes**<br>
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
                                                                 


## Related images (of older versions)
![text-editor](https://user-images.githubusercontent.com/80053394/156897931-324834d1-7024-44aa-a855-96b9855807cd.png)
![image](https://user-images.githubusercontent.com/80053394/166255958-02525f2b-4f55-4d49-b0e3-ab306c2f94c8.png) 

### License
    Copyright (C) 2022  ikozyris
    Copyright (C) 2022  gkozyris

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

