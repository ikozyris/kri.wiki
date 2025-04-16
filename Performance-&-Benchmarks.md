The benchmarks below test kri, nano, vim and emacs on some common use-cases on a new mobile x86 processor.

# Reading
### Time
Time to read file and exit in seconds.

<br><img src="https://github.com/user-attachments/assets/6658aa0a-8db1-4555-b1b3-3193f087021a" width="50%" align="right"></img>
| Files	     | kri  | emacs | vim  | nano |
|------------|------|-------|------|------|
| 1GB 1L     | 0.56 | 5.01  | 397  | 23.1 |
| 2GB 2L     | 0.76 | 6.42  | 672  | 42.2 |
| 3GB 1L     | 1.85 | 14.25 |      | 15.1 |
| 3GB 3KL    | 1.06 | 4.45  | 4.45 | 7.42 |
| 400MB 200ML | 15.1 | 0.96  | 4.83 | 14.7 |
| 4GB 1ML     | 1.83 | 5.83  | 5.89 | 11.5 | 
| 13kB 366L   | 0.01 | 0.19  | 0.15 | 0.015 |



Kri is the fastest at reading all files by a large margin except from the file with 200 million lines. Interestingly, when lines are very large, vim has trouble rebalancing its tree (memory peaks much higher and then very slowly decreases), while other buffer-based editors are OK. The only other editor with reasonable performance is emacs.<br>
Emacs and vim are expected to have higher startup time as they have to read their configuration file.

> Side note for anyone thinking ropes e.g. in Vim are better: <br>
> Ropes are much more complex, only to fix the latency spikes in some edge cases, which in Yocto are negligible.<br>
> https://coredumped.dev/2023/08/09/text-showdown-gap-buffers-vs-ropes/

### Memory
Memory usage (in SI units) after completed reading the file

<br><img src="https://github.com/user-attachments/assets/a8ba2076-4a82-4060-86bd-bc9e52cacc96" width="50%" align="right"></img>
| Files	      | kri   | emacs | vim   | nano |
|-------------|-------|-------|-------|------|
| 1GB 1L      | 1.07G | 1.05G | 1.01G | 1.0G |
| 2GB 2L      | 2.10G | 2.05G | 2.01G | 2.0G |
| 3GB 1L      | 4.29G | 3.05G |       | 3.0G  |
| 3GB 3KL     | 3.01G | 3.05G | 3.4G  | 3.01G |
| 400MB 200ML | 21.4G | 452M  | 1.3G  | 19.2G |
| 4GB 1ML     | 4.18G | 4.05G | 4.2G  | 4.08G | 
| main.cpp    | 655k  | 23.1M | 5.6M  | 1.6M  |

In this benchmark, we can see the architecture of each editor. Kri and nano use a different structure for each line, which is shown by the extra memory used for each line in the 200 million line benchmark. Kri has the lowest idle memory usage, just 600kB. While here we only see the final memory usage, vim peaks much higher (4GB in the 1st test), other editors don't resize after reading.


***
For detailed search benchmarks [see this](https://github.com/ikozyris/kri/wiki/Comments-on-optimizations#search-benchmarks)
***
<br><br>
|       | Versions  | Ubuntu 24.04 package         |
|-------|-----------|------------------------------|
| kri   | 0.8.2     |                              |
| emacs | 29.3      | emacs 1:29.3+1-1ubuntu2+esm1 |
| nano  | 7.2       | nano 7.2-2ubuntu0.1          |
| vim   | 9.1       | vim 2:9.1.0016-1ubuntu7.8    |


<br><br>
***
> Some other editors claim to be "high-performance", or "blazingly-fast".
> A popular one is "Zed", a quick test revealed the false advertisment.
> Zed used >30GB and then crashed in an attempt to read the 2GB file, on the 3GB it took 47s and 5.9GB RAM usage with 10GB peak. 
> On a more realistic use case, a 115MB log, it needed 367MB of RAM and over 3s just to read it. Seems quite slow to me.
> Nothing is fast unless proven by benchmarks.
