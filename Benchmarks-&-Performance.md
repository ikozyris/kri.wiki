The benchmarks below test various text editors as a reference to showcase kri's performance on some demanding workloads.
All tests where ran 5 times on foot terminal.

|       | Versions  | Ubuntu 24.04 package         |
|-------|-----------|------------------------------|
| kri 8 | 0.8.3     |                              |
| kri 9 | 0.9-beta1 |                              |
| emacs | 29.3      | emacs 1:29.3+1-1ubuntu2+esm3 |
| nano  | 7.2       | nano 7.2-2ubuntu0.1          |
| vim   | 9.1       | vim 2:9.1.0016-1ubuntu7.10   |
| nvim  | 0.9.5     | neovim 0.9.5-6ubuntu2        |
| mcedit | 4.8.30   | mc 3:4.8.30-1ubuntu0.1       |
| joe    | 4.6      | joe 4.6-1.2                  |


> [!NOTE]
> I cannot include every terminal text editor, so I only benchmarked the popular ones.
> Note that there is not point in benchmarking GUI editors or IDEs as they have a lot of latency and overhead.
> There are many editors claiming to be "high-performance", or "blazingly-fast" but don't have any benchmarks. Scroll to the end for a some limited benchmarks I did to verify their inefficiencies and false promises.

# Reading
### Time
Time to read file and exit in seconds.

The 2 versions of kri were within run-to-run variation in startup latency and long lines so they are listed as one entry.

**Startup latency:**
| File     | kri     | emacs | nano  | vim  | nvim | mcedit | joe  |
|----------|---------|-------|-------|------|------|--------|------|
| new file |**0.007**| 0.14  | 0.015 | 0.15 | 0.05 | 0.017  | 0.01 |
| main.cpp |**0.008**| 0.19  | 0.018 | 0.15 | 0.05 | 0.065  | 0.01 |

I splitted the tables in long lines and many lines since this reveals details about the data stuctures and algorithms used.

**Long lines:**

| Files	  | kri    | emacs | nano | vim | nvim | mcedit | joe  |
|---------|--------|-------|------|-----|------|--------|------|
| 1 GB 1L |**0.51**| 4.28  | 23   | 434 | 305  | 6.24   | 4.31 |
| 2 GB 2L |**0.95**| 5.63  | 42.8 | 672 | 521  | 13.4   | 8.82 |
| 3 GB 1L |**1.52**| 12.0  | 14.7 |     |      | 13.6   | 13.3 |

In this benchmark kri was the clear winner, being ~7x faster than emacs.

Nano reads the 3GB file faster than the 1GB because it decides not to use its swap file. I thought running it with --view (read-only mode) would also trigger that, but it made no difference.

It's interesting how slow vim/neovim is. In the first half of the run, all of vim's CPU time is spent in kernel space, and it memory usage is slowly increasing up to the file size, with occasional drops as it rebalances its rope tree. Then, most CPU time is spent in user space and its memory usage shoots higher (~9GB for the 2GB file). Neovim is faster but still painfully slow.
> [!NOTE]
> For anyone thinking ropes e.g. in vim are better than gapped buffer:
> Ropes are much more complex, only to fix the latency spikes in some edge cases, which in kri are negligible.
> https://coredumped.dev/2023/08/09/text-showdown-gap-buffers-vs-ropes/


**Many lines:**

| Files	      | kri .8| kri .9 | emacs | nano | vim  | nvim | mcedit | joe  |
|-------------|-------|--------|-------|------|------|------|--------|------|
| 400MB 200ML | 15.2  | 1.38   | 2.18  | 14.6 | 4.82 | 3.97 |**0.86**| 1.64 |
| 3 GB 3KL    | 1.08  |**1.04**| 4.46  | 7.54 | 4.44 | 4.53 | 4.23   | 11   | 
| 4GB 1ML     | 1.46  |**1.32**| 5.96  | 10.8 | 5.97 | 5.31 | 3.37   | 15.3 |


In the 0.9 version of kri, I rewrote the data structure from a plain linked list of gap buffers, to what I call unrolled merged list. It unrolls many buffers in one node, and merges their lines into a single gap buffer if they sum <256 bytes. This reduces the memory overhead and is 11x faster in the first test.

In this category, other editors were much more competitive but kri is still ~2x faster than mcedit, the second fastest.

The only time kri wasn't the fastest was in the 200 million lines benchmark, where mcedit finished 0.5s sooner. Midnight Commander editor presumably uses a single buffer for the whole file, but that can be costly as we will see later.

**Geometric mean**
| kri 8 | kri .9  | emacs | nano | vim  | nvim | mcedit | joe  |
|-------|---------|-------|------|------|------|--------|------|
| 2.6   | **1.4** | 25.4  | 11.0 | 33.6 | 26.4 | 4.9    | 7.2  |


### Memory
Memory usage (in SI units) after completed reading the file

Notes: Neovim uses 2 processes (the first is always using 1.4 MB) so its memory usage is their sum. In the second set, since almost all files are in GB, the G is ommited.

small file (8 kilobytes) / new:
| file     | kri .8 | kri .9 | emacs | nano  | vim  | nvim     | mcedit | joe  |
|----------|--------|--------|-------|-------|------|----------|--------|------|
| main.cpp | 764k   |**728k**| 23.1M | 1.6M  | 5.6M | 1.4+4.4 M| 2.1M   | 4M   |
| new file |**712k**|**712k**| 20.8M | 933k  | 5.4M | 1.4+4.2 M| 2.2M   | 4.2M |

Kri has the lowest idle memory usage, just 712k, but nano is close at 933k. This has a lot to do with the size and features of each editor, if for example supports a lot of languages for syntax highlighting, it will have store more rules, and thus use more memory.

| Files	      | kri .8| kri .9| emacs | nano | vim  | nvim | mcedit | joe  |
|-------------|-------|-------|-------|------|------|------|--------|------|
| 1GB 1L      | 1.07  | 1.01  | 1.05  | 1    | 1.01 | 1.55 | 1.01   | 0.05 |
| 2GB 2L      | 2.15  | 2.01  | 2.05  | 2    | 2.01 | 3.08 | 2.16   | 0.06 |
| 3GB 1L      | 4.29  | 3.01  | 3.05  | 3    |      |      | 3.01   | 0.07 |      
| 3GB 3KL     | 3.01  | 3.01  | 3.05  | 3.01 | 3.4  | 3.52 | 3.01   | 0.07 |
| 400MB 200ML | 15.8  | 0.77  | 0.45  | 19.2 | 1.26 | 1.26 | 0.41   | 0.05 |
| 4GB 1ML     | 4.18  | 4.2   | 4.05  | 4.08 | 4.22 | 4.21 | 4.01   | 0.06 |

From these tests we can see the architecture of each editor.
Kri 0.8 and nano use a different structure for each line, as evident from the significant memory overhead in the 400MB 200 million line file.

Emacs is using a single buffer for the whole text and seems to use only 50 MB overhead for normal to large lines, and only 200MB overhead (same as mcedit) in the 400MB-200ML, which could mean that it does not store data (like lenghts) for each line.

While here we only see the final memory usage, **vim's usage peaks much higher** (4GB in the 1st test, 7GB in the 2nd), other editors don't resize after reading. Neovim seems to be less aggressive in resizing and balancing its tree which could explain why it's faster at reading but peaks at 6GB.

Interestingly joe uses only ~60 MB which is significantly less the actual file size. To achieve this, joe writes and reads heavily from its swap file which is slow and consumes write cycles.



# Editing

Time to finish the following editing tasks.

- Task 1: go to EOL, left arrow, write the character 'a', go to start of line (in the 1GB 1L file)
- Task 2: append 11 times the full GNU GPL v3 license plain text in empty file (390kB)
- Task 2.5: type once the the above license text via external device (see methodology)
- Task 3: go to the line 100 million and insert 'a' (in 400MB-200ML)
- Task 4: merge the 2 lines in 2GB-2L


| Tasks	| kri .8| kri .9 | emacs | nano | vim  | nvim | mcedit | joe  |
|-------|-------|--------|-------|------|------|------|--------|------|
| 1     | 2.98  |**2.91**| 11.0  | 64.7 | >300 | >300 |  90    | 42.4 |
| 2	| 1.73  |**1.57**| 7.75  | -    | -    | -    | 8.53   | -    |
| 2.5   | 0.45  |**0.45**| 5.42	 | 0.71 | 2.53 | 2.77 | 2.93   | 1    |
| 3	| 12.4  |  0.03  | 12.6  | 0.56 |**0.01**|**0.01**|   -    |  -   |
| 4	| 2.84  |**2.81**| 6.58  | 73.5 | 369  | 165  |  46.3  | 21.1 |

Note: I don't use a geometric mean here since the results are all over

**Task 1** (Edit in 1GB line): <br>
Vim/neovim take >300s here because editing inside this large line triggers heavy re-indexing and balancing of their internal rope trees. Nano (64.7s) and mcedit (90s) also struggle. kri (2.91s) uses a gap buffer, making character insertions at the cursor extremely cheap even inside a 1GB line.

**Task 2** (Append license 11 times): <br>
The editors marked with `-` interface directly with the system clipboard, making their time instant but invalid for this test. For the editors that read the input stream character-by-character, kri 9 is the fastest (1.57s) due to efficient bulk writes, while emacs (7.75s) and mcedit (8.53s) have higher overhead.

**Task 2.5** (External device typing): <br>
This simulates real-time character-by-character hardware typing. kri's low-overhead input handling and display updates keep it at 0.45s. Emacs takes 5.42s due to redrawing the screen and re-evaluating layout on every single keystroke.

**Task 3** (Edit at line 100M): <br>
Vim and neovim are instant (0.01s) here because they use ropes, allowing fast pointer-based jumps to arbitrary lines in memory. kri 8 (12.4s) and emacs (12.6s) both have to traverse their linked structures to find line 100M. However, kri 9's new unrolled merged list makes traversing lines extremely fast, dropping the time to 0.03s, which is practically instant.

**Task 4** (Merge two 1GB lines): <br>
Vim and neovim are extremely slow (369s and 165s) because they reallocate and copy the massive line structure. kri 8 and 9 handle this in ~2.8s by simply updating the unrolled list node pointers and avoiding huge buffer reallocations and copies.


# Searching

Kri 0.9 uses a multi-threaded bitap search for guaranteed O(n) performance and is faster even than specialized tools such as ripgrep. It supports only string inputs for now, but regular expressions are planned for the 1.0 release.

### Search for non-existing string

Since most editors support just incremental search, the only way to benchmark all of them is forcing them to read the full file, by searching for a string that does not exist.

Tasks in 3GB-3KL (0123456789 repeated 3 millions times):
 1. find a (0)
 2. find 98765 (0)
 3. find 012345a (0)

| task | kri .8| kri .9 | emacs | vim  | nvim | nano | mcedit | joe  |
|------|-------|--------|-------|------|------|------|--------|------|
| 1    | 1.1   |**0.23**| 11.7  | 5.56 | 0.42 | 10.2 | 9.39   | 14.6 |
| 2    | 0.25  |**0.14**| 8.89  | 8.49 | 3.21 | 12.4 | 9.14   | 6.38 |
| 3    | 0.37  |**0.12**| 2.38  | 17.8 | 12.3 | 15.9 | 9.73   | 5.93 |
|geomean| 0.47  |**0.16**| 6.28 | 9.44 | 2.55 | 12.6 |  9.42  | 8.21 |

kri 0.9 is the fastest editor at search and by a wide margin, averaging only 0.16s (geometric mean). Neovim is fast on single-character searches (0.42s) but gets progressively slower on longer search keys (up to 12.3s), likely due to rope traversal overhead when checking pattern offsets. Other editors are much slower since they perform simple, single-threaded scans line-by-line. kri 0.9 benefits from its multi-threaded bitap search and optimized unrolled data layout which scans the raw buffers with minimal cache misses.


### Highlight all occurrences

Note that only kri, emacs, vim/nvim and mcedit support highlighting all occurrences which is very useful but usually implemented only in slow IDEs. The other editors support only incremental search as stated above.

Find 0 in 3GB-3KL, 3 million matches.
| kri 8 | kri 9 | emacs | vim  | nvim | mcedit |
|-------|-------|-------|------|------|--------|
| >300  | 4.27  | >300  | 0    |  0   | >300   |

Note that in the vim/nvim seem to search only within the visible text and are thus instant, but it's essentially cheating. Otherwise, kri 0.9 is the fastest and kri 0.8 suffers from the same problem as emacs and mcedit: they have finished search but are converting the byte indexes to x,y positions in the view (needed in case of UTF-8 characters or tabs).

### Count all matches in range
As far as I know, kri is the only editor supporting this functionality, so it is compared to other, more sophisticated programs: ripgrep, awk. Grep is not included since it does not support counting matches on its own (only when combined with wc -l), and awk requires extra parameters (script) that make it very slow.

task: find zeroes in 3GB-3KL (3 million matches).



| kri 8 | kri 9 | ripgrep |
|-------|-------|---------|
| 2.72  | 0.31  |  3.95   |

Even if ripgrep uses more efficient search implementations including optimized SIMD assembly, it's slower for simple string matches. This remains true even if we add the read time of the 3GB-3KL file in kri 9 (1.04s + 0.31s = 1.35s < 3.95s).


### Replace all occurrences

All editors support this operation so this should give a clear view of the performance on huge files. Sed is included for reference

Tasks:
1. replace 0 with a 
2. replace 0 with aa
3. replace 01 with a

The last 2 also test insertion/deletion

| tasks | kri 8 | kri 9  | emacs | vim  | nvim | nano | mcedit | joe  | sed |
|-------|-------|--------|-------|------|------|------|--------|------|-----|
| 1     | 6.75	|**2.48**| >300  | >300 | >300 |crash | >300   |crash | 21.1|
| 2     | 7.29  |**3.65**| >300  |      |      |      |        |      | 21.6|
| 3     | >300  |**3.47**| >300  |      |      |      |        |      | 21  |

Kri is the only editor capable of performing such tasks, and it does it with unmatched speed. There is a single drawback when compared to sed (stream editor), that it has to load the whole file.

<br><br>


------------

As I said above, it's not possible to test every single editor, so I benchmarked the well-known "standard" editors. However, I also did some limited testing on 3 text editors with 20k+ stars on GitHub to see if they have anything different to offer.

Outside of those 3 is an IDE called "Zed" which promises to be "high-performance", "blazingly fast" etc. It took just a few benchmarks to verify the misleading advertisement.
In an attempt to read the 2GB-2L file, it used more than 32GB of RAM before getting killed. On the 3GB-3KL it needed 47s and its RAM usage peaked at 10GB just to read the file, and every cursor movement was very slow. It was slow even on a real-world 115MB log file, 3s to read and used 367MB after stabilizing from its peak.
These results prove that the "high-performance" tag is just a lie, which wasn't surprising since they didn't cite any benchmarks

The rest of the text editors I tested didn't have any performance claims, so we shouldn't be so harsh to them.

Tasks:
 1. read 3GB-3KL file
 2. replace 0 with a (on 3GB-3KL)
 3. read 2GB-2L file
 4. go to EOL, left arrow, write the character 'a', go to start of line (in the 1GB 1L file)
 5. type once the the GPL v3 license text via external device (see methodology)

| tasks | micro | helix | ms-edit | kri 9 |
|-------|-------|-------|---------|-------|
| 1     | 265*  | 6.75  | 1.42    |**1.04**|
| 2     | >300  | >300  | >300    |**2.48**|
| 3     | 46.1  | >300* | 1.26    |**0.95**|
| 4     | 278   | >300  | 16.4    |**3.03**|
| 5     | 19.66	| 11.75	| 1.74	  |**0.45**|

Micro: It reads asynchronously as after it shows the text and accepts keystrokes, it continues to fully use 1 thread , prints asynchronously and every operation is slow, but it can exit instantly.
*The time written is until it fully reads the file, as micro can print the text and do operations (on a second thread) after ~5s but has not completed reading as it continues to use 100% cpu (1 thread) without any input.


Helix: loads the 3GB-3KL file in ~4s and takes 1.8 seconds to exit as it is very slow at reading commands or doing any operation. It takes multiple second to even read the `:q\n`. 
*Like micro, it also reads asynchronously, but it only becomes apparent in the 2GB-2L benchmark, where it prints both lines after 60s, but continues to fully use a single thread. Unlike micro, it does not use a second thread for operations after it prints the lines, and thus cannot respond to inputs while reading.
 

Microsoft edit: It's fast (still slower than kri) at reading but not at anything else, it presumably uses very simple data structures, so it can copy data fast, but its algorithms are not fast, as it has high insertion latency.

Note: these tests were conducted on the latest versions as of April 15 2026.

# Methodology

Reading/startup latency: `time expect -c 'spawn -noecho vim; send "\:q!\r"; interact'`

For editing benchmarks the total CPU time is used except for asynchronous/multi-threaded operations where I measured the latency between frames.

To type the full GNU GPL v3 license 4 times, I use a second device to act as a keyboard to send keystrokes to the program. The terminal is foot since it is fast with a 80x24 size for all editors. The external device sent the whole text in 25s averaging ~1300 actual characters per seconds (not just keystrokes).

Ripgrep's time is verified from both time and its builting counter which does not impact its performance.  `time rg --stats -F "0" microbench/benchmarks/3G-3KL -q`.
