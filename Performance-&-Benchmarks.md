The benchmarks below test Yocto, Nano, Vim and Emacs on some common use-cases

### CPU
How much time does it take to read 2GB?
|      | Yocto | Yocto read-only | Nano  | Vim | Emacs |
|------|-------|-----------------|-------|-----|-------|
| time | 1.5s  | 0.6s            | 42s   | 5m  | 1.8s  |

Yocto is faster than Emacs, while nano is much slower, and vim is embarrassingly slow. <br>
Since the file is quite large, it is rarely edited. So using yocto with `-ro` skips the unneeded processing of the text, and saves time.

***
How fast can yocto move the cursor from start to end? (only for text editors using a gap buffer) <br>
for 0.5 GB: <br>

11 ms for left to right <br>
182 ms for right to left (run command `fixgap` in built-in terminal) <br>

What about Emacs? <br>
2m 4s for left to right
1.8s for right to left

For the same buffer, yocto was able to move the buffer in fractions of a second, >600x faster!

HOW?
Essentially, the only thing the function which moves the gap (`mv_curs`) is a `memmove()` call, which is hand-optimized assembly,
accelerated with SIMD extensions

Side note for anyone thinking ropes e.g. in Vim are better: <br>
Gap buffers are superior to ropes. _Ropes are like ducks_, they fly, walk and swim, but stably slow on everything.
Ropes are much more complex, only to fix the latency spikes in some edge cases, which in Yocto are negligible.<br>
https://coredumped.dev/2023/08/09/text-showdown-gap-buffers-vs-ropes/

***

### RAM
yocto uses a doubly linked list and gap buffer (dynamic array with a gap after the cursor for O(1) amortized insertion) so RAM overhead is minimal <br>
for example in the above benchmark yocto used 954 MiB (~ 1 GB + 345 KB) so 345 KB overhead as the test file is exactly 1 GB <br>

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

All except Emacs have little memory usage.

