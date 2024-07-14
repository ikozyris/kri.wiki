The benchmarks below test Yocto, Nano, Vim and Emacs on some common use-cases on a new mobile x86 processor.

### CPU

The files are:
- 2 lines 1GB each = 2GB
- 3000 lines, 1MB each = 3GB

|      | Yocto  | Yocto read-only | Emacs | Nano  | Vim   |
|------|--------|-----------------|-------|-------|-------|
| 2G   | 0.7s   | 0.6s            | 4.9s  | 42s   | 5m    |
| 3G   | 1.1s   | 1s              | 3.6s  | 6.5s  | 4.3s  |

Yocto is the fastest at reading both files. The only other editor with reasonable performance is Emacs.<br>
Since the files are quite large, they are rarely edited. So using yocto with `-ro` skips the unneeded processing of the text, and saves time.

> Notes on benchmark:
> The read-only mode in the other 3 text editors is not faster than normal, in yocto it was substancially faster until [3edb996](https://github.com/ikozyris/yocto/commit/3edb996e51ca797a945e54432c5b724d84ed6c91) <br>
> In case anybody thinks that the read-only mode might be slower than less or more, these do not even read the whole file at once, and are still slower with >10s delay when trying to scroll, while all operations in yocto are instant.
***
How fast can yocto move the cursor from start to end (Essentially Ctrl-A + Ctrl-E + Ctrl-A)? (only for text editors using a gap buffer) <br>

For 1GB: <br>
149 ms (yocto) <br>
4.3s (Emacs) <br>

> Side note for anyone thinking ropes e.g. in Vim are better: <br>
> Ropes are much more complex, only to fix the latency spikes in some edge cases, which in Yocto are negligible.<br>
> https://coredumped.dev/2023/08/09/text-showdown-gap-buffers-vs-ropes/

***

### RAM
yocto uses a doubly linked list and gap buffer (dynamic array with a gap after the cursor for O(1) amortized insertion) so RAM overhead is minimal when lines are not too many <br>
for example, yocto used 954 MiB (~ 1 GB + 345 KB) so 345 KB overhead as the test file is exactly 1 GB <br>

|        | Yocto | Emacs |Nano   | Vim   | 
|--------|-------|-------|-------|-------|
| in KiB | 345   | 14052 | 640.7 | 333.5 | 
| in %   | .04   | 1.42  | .07   | .03   |

all text editors have minimal memory overhead


***

Memory usage when creating new empty file (e.g. yocto blabla.txt)
|        | Yocto | Emacs | Nano | Vim  |
|--------|-------|-------|------|------|
| in MiB | 0.75  | 12.9  | 1.2  | 0.5  |

All except Emacs have little memory usage, with vim using the least memory.

