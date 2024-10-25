The benchmarks below test Yocto, Nano, Vim and Emacs on some common use-cases on a new mobile x86 processor.

### CPU

The files are:
- 2 lines 1GB each = 2GB
- 3000 lines, 1MB each = 3GB
- 568078 lines, system log = 170MB
- 332 lines, main.cpp = 8kB

|      | Yocto  | Emacs | Nano   | Vim   |
|------|--------|-------|--------|-------|
| 2G   | 0.7s   | 4.9s  | 42s    | 5m    |
| 3G   | 1.1s   | 3.6s  | 6.5s   | 4.3s  |
| 170M | 0.25s  | 0.67s | 0.5s   | 0.78s |
| 8kB  | 10ms   | 0.18s | 15ms   | 0.15s |

Yocto is the fastest at reading all files by a large margin. Interestingly, when lines are very large, vim has trouble rebalancing its tree, while other buffer-based editors are OK. The only other editor with reasonable performance is emacs.<br>
Emacs and vim are expected to have higher startup time as they have to read their configuration file.

Since some files are quite large, they are rarely edited. So using yocto with `-ro` skips the unneeded processing of the text, and saves time.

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

---------------------
<br><br>
|       | Versions  |Ubuntu 24.04 package          |
|-------|-----------|------------------------------|
| Yocto | 0.8-beta4 |                              |
| Emacs | 29.3      | emacs 1:29.3+1-1ubuntu2+esm1 |
| Nano  | 7.2       | nano 7.2-2ubuntu0.1          |
| Vim   | 9.1       | vim 2:9.1.0016-1ubuntu7.3    |


<br><br>
***
> Some other editors claim to be "high-performance", or "blazingly-fast".
> A popular one is "Zed", a quick test revealed the lie, a fake advert.
> Zed used >30GB and then crashed in an attempt to read the 2GB file, on the 3GB it took 47s and 5.9GB RAM usage with 10GB peak. 
> On a more realistic use case, a 115MB log, it needed 367MB of RAM and over 3s just to read it. Seems quite slow to me.
> Nothing is fast unless proven by benchmarks.
