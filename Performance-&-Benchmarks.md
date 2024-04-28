### CPU
How much time does it take to read 1GB?
on a 1.3GB/s read speed disk (pcie 3):
|      | Yocto | Nano  | Vim    | Emacs |
|------|-------|-------|--------|-------|
| time | 2.1s  | 1m 2s | 2m 19s | 2s    |

Yocto is fast and on par with Emacs while vim and nano are much slower

***
How fast can yocto move the cursor from start to end? <br>
for 0.5 GiB: <br>
11 ms for left to right <br>
350 ms for right to left (see micro benchmark file) <br>

What about Emacs? <br>
more than 2m 4s for single left to right

For the same buffer, yocto was able to move the buffer >400x faster!
Gap buffers are far superior to ropes. Ropes are like ducks, they fly, walk and swim, but slow on everything.


***

### RAM
yocto uses a doubly linked list and gap buffer (dynamic array with a gap after the cursor for O(1) amortized insertion) so RAM overhead is minimal <br>
for example in the above benchmark yocto used 954 MiB (~ 1GB + 345 KB) so 345 KB overhead <br>

|        | Yocto | Nano  | Vim   | Emacs  |
|--------|-------|-------|-------|--------|
| in KiB | 345   | 640.7 | 333.5 | 14,052 |
| in %   | .04   | .07   | .03   | 1.42   |

all text editors have minimal memory overhead


***


Memory usage when creating new empty file (e.g. yocto blabla.txt)
|        | Yocto | Nano  | Vim | Emacs |
|--------|-------|-------|-----|-------|
| in MiB | 0.75  | 1.2   | 0.5 | 12.9  |

All except Emacs have little memory usage.

