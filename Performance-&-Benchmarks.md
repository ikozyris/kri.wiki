The benchmarks below test Yocto, Nano, Vim and Emacs on some common use-cases on a new mobile x86 processor.

### CPU
How much time does it take to read 2GB?
|      | Yocto | Yocto read-only | Nano  | Vim | Emacs |
|------|-------|-----------------|-------|-----|-------|
| time | 1.5s  | 0.6s            | 42s   | 5m  | 4.9s  |

Yocto is much faster than Emacs, while nano is much slower, and vim is embarrassingly slow. <br>
Since the file is quite large, it is rarely edited. So using yocto with `-ro` skips the unneeded processing of the text, and saves time.

> Emacs asks for how to open the file if it is large enough, I select 'yes' which opens it as normal. 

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
for example in the above benchmarks yocto used 954 MiB (~ 1 GB + 345 KB) so 345 KB overhead as the test file is exactly 1 GB <br>

|        | Yocto | Nano  | Vim   | Emacs |
|--------|-------|-------|-------|-------|
| in KiB | 345   | 640.7 | 333.5 | 14052 |
| in %   | .04   | .07   | .03   | 1.42  |

all text editors have minimal memory overhead


***

Memory usage when creating new empty file (e.g. yocto blabla.txt)
|        | Yocto | Nano  | Vim | Emacs |
|--------|-------|-------|-----|-------|
| in MiB | 0.75  | 1.2   | 0.5 | 12.9  |

All except Emacs have little memory usage, with vim has the least memory usage.

