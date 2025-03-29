The benchmarks below test kri, nano, vim and emacs on some common use-cases on a new mobile x86 processor.

### Reading

The files are:
- 2 lines 1GB each = 2GB
- 3000 lines, 1MB each = 3GB
- 568078 lines, system log = 170MB
- 332 lines, main.cpp = 8kB

|      |   kri  | emacs | nano   | vim   |
|------|--------|-------|--------|-------|
| 2G   | 0.7s   | 4.9s  | 42s    | ~300s |
| 3G   | 1.1s   | 3.6s  | 6.5s   | 4.3s  |
| 170M | 0.25s  | 0.67s | 0.5s   | 0.78s |
| 8kB  | 0.01s  | 0.18s | 0.015s | 0.15s |

Kri is the fastest at reading all files by a large margin. Interestingly, when lines are very large, vim has trouble rebalancing its tree, while other buffer-based editors are OK. The only other editor with reasonable performance is emacs.<br>
Emacs and vim are expected to have higher startup time as they have to read their configuration file.

> Side note for anyone thinking ropes e.g. in Vim are better: <br>
> Ropes are much more complex, only to fix the latency spikes in some edge cases, which in Yocto are negligible.<br>
> https://coredumped.dev/2023/08/09/text-showdown-gap-buffers-vs-ropes/

***
RAM usage and searching performance is WIP, for detailed search benchmarks [see this](https://github.com/ikozyris/kri/wiki/Comments-on-optimizations#search-benchmarks)
***
<br><br>
|       | Versions  | Ubuntu 24.04 package         |
|-------|-----------|------------------------------|
| kri   | 0.8-beta4 |                              |
| emacs | 29.3      | emacs 1:29.3+1-1ubuntu2+esm1 |
| nano  | 7.2       | nano 7.2-2ubuntu0.1          |
| vim   | 9.1       | vim 2:9.1.0016-1ubuntu7.3    |


<br><br>
***
> Some other editors claim to be "high-performance", or "blazingly-fast".
> A popular one is "Zed", a quick test revealed the false advertisment.
> Zed used >30GB and then crashed in an attempt to read the 2GB file, on the 3GB it took 47s and 5.9GB RAM usage with 10GB peak. 
> On a more realistic use case, a 115MB log, it needed 367MB of RAM and over 3s just to read it. Seems quite slow to me.
> Nothing is fast unless proven by benchmarks.
