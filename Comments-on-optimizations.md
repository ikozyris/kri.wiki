# Buffer size for reading
> This is not the algorithm currently used by kri, it has been replaced

time in seconds for reading 2GB with various buffer sizes.<br>
Essentially, this temporary buffer is used to avoid huge latency in disk.
In yocto the default temp buffer size is 512 KiB as speed stays stable after that.
<br><img src="https://github.com/ikozyris/kri/assets/80053394/86e2d5be-2885-4d54-82ef-87f32b74c9b0" width="50%" align="right"></img>
|       |  min  |  max  |
|------ |-------|-------|
| 1B    | 3.372 | 3.564 |
| 512B  | 1.830 | 1.858 |
| 1KiB  | 1.776 | 1.812 |
| 2KiB  | 1.751 | 1.845 |
| 4KiB  | 1.741 | 1.844 |
| 8KiB  | 1.714 | 1.753 |
| 16KiB | 1.698 | 1.793 |
| 32KiB | 1.631 | 1.754 |
| 64KiB | 1.639 | 1.681 |
| 128KiB| 1.594 | 1.744 |
| 256KiB| 1.580 | 1.692 |
| 512KiB| 1.564 | 1.710 |
| 1MiB  | 1.576 | 1.693 |
| 2MiB  | 1.568 | 1.690 |
| 4MiB  | 1.574 | 1.663 |

# Why are gap buffers so fast?
Cache locality matters. L2 cache has ~20x less latency and ~10x more bandwidth than RAM [[1]](https://www.intel.com/content/www/us/en/developer/articles/technical/memory-performance-in-a-nutshell.html). <br>
Ropes are trees, and use pointers. Cache misses increase as it is hard to predict which area of memory is the pointer going to jump to. <br>
Gapped buffers are just an array with a movable gap. There isn't anything easier to predict than a simple loop through an array. <br>
Also, due to the fact that arrays are contiguous in memory, vector extensions can be used to copy and process data (e.g. in memcpy) which can boost performance >3x. <br>

# Bottlenecks
Gprof shows most cpu time is spent on STL list functions such as iterator -> operator. I have tried using PLF linked list, but it couldn't move the iterator with `std::advance(it, number)`

# Binary size

Syntax highlighting enabled: synt<br>
Optimized (-Ofast,-march=native,-flto, -s): optim<br>
Default-normal debug (no stripping, no adding -> default): ddbg<br>
Full debug (-g): fdbg<br>
No debug (-s): sdbg<br>
Size (-Os, -s, -flto, ...): size<br>

GCC 13.2.0, LLVM: 18.1.3
|   settings           | GCC  | LLVM |
|----------------------|------|------|
| optim + synt + sdbg  | 43k  | 40k  |
| optim + synt         | 47k  | 44k  |
| optim + ddbg         | 57k  | 48k  |
| size                 | 35k  | 35k  |
| size + synt          | 35k  | 40k  |
| fdbg                 | 191k | 275k |

# Static array to store line length vs dynamic
|struct size | memory usage |
|-----|------|
| 40  | 2.2  |
| 48  | 1.5  |
| 56  | 1.25 |
| 64  | 1.03 |
| 72  | 1.15 |
| 80  | 1.02 |
| 88  | 0.87 |
| 96  | 0.81 |
| 104 | 1.08 |
| 112 | 1.01 |
| 120 | 0.92 |
| 128 | 0.88 |

(see: https://github.com/users/ikozyris/projects/6/views/9?pane=issue&itemId=164144032)

# Multithreaded scaling
(old implementation)
Search on single line.
<br>
![image](https://github.com/user-attachments/assets/24c45d82-f0ee-478b-857b-0064629fd132)
<br>


# Search benchmarks

average out of 5 runs

## overlapping

| width | matches   | KMP   | boyer-moore |
|-------|-----------|-------|-------------|
| 1     | 100000000 | 1.900 | 4.705 |
| 2     | 100000000 | 1.821 | 2.472 |
| 7     | 100000000 | 1.921 | 1.283 |
| 10    | 100000000 | 1.962 | 1.168 |
| 10    | 0         | 1.418 | 0.853 |
| 20    | 999999999 | 1.951 | 1.969 |
| 20    | 0         | 1.416 | 0.849 |

## non-overlapping
1 GB line of 0123456789 + \n
0, a, 01, 0123456, 0123456789, 9876543210, 01234567890123456789, 98765432109876543210

| width | matches   | linear  | KMP     | boy-moo | grep  | awk   |
|-------|-----------|---------|---------|---------|-------|-------|
| 1     | 1e8	    | 1.995   | *1.501* | 4.490   | 9.955 | 7.463 |
| 1	| 0	    | *1.019* | 1.102   | 4.323   | 1.766 | 1.335 |
|       |           |         |         |         |       |       |
| 2     | 1e8	    | 1.933   | *1.505* | 2.396   | 10.06 | 7.856 |
| 7     | 1e8	    | 1.399   | 1.610   | *1.151* | 10.63 | 8.274 |
| 10    | 1e8	    | 1.123   | 1.642   | *1.101* | 11.01 | 8.213 |
| 10    | 0         | 1.405   | 1.633   | *0.924* | 1.821 | 2.515 |
| 20    | 5e7       | 0.939   | 1.895   | *0.936* | 9.810 | 7.584 |
| 20    | 0         | 1.405   | 1.226   | *0.983* | 1.826 | 2.537 |
| 40	| 25e6      | *0.855* | 1.599   | 0.937   | 7.330 | 5.907 |
| 60	| 16666666  | *0.781* | 1.521   | 0.819   | 6.589 | 5.240 |
|       |           |         |         |         |       |       |
| sum   |           | 9.84    | 12.631  | 9.247   |

851 MB line of random words
' ', yellow, hello, world

| width | matches   | linear | KMP     | boy-moo | grep  | awk   |
|-------|-----------|--------|---------|---------|-------|-------|
| 1	| 129345192 | 3.311  | *3.112* | 6.470   | 13.74 | 10.70 |
|       |           |        |         |         |       |       |
| 6	| 13222	    | 1.250  | 1.299   | *0.908* | 2.614 | 2.111 |
| 5	| 6416      | 1.382  | 1.397   | *1.207* | 2.836 | 2.321 |
| 5	| 66378     | 1.159  | 1.238   | *1.119* | 2.518 | 2.046 |
|       |           |        |         |         |       |       |
| sum   |           | 3.792  | 3.934   | 3.234   |

### 1 char specialized

**2G of 01**
| matches | linear ch | MT ch |
|---------|-----------|-------|
| 1e9     | 4.043     | 4.667 |
| 0 	  | 1.313     | 0.179 |

**1 GB of 0123456789(0,a)**
| matches | linear ch | MT ch |
|---------|-----------|-------|
| 0	  | 0.657     | 0.096 |
| 1e8     | 0.992     | 0.712 |

**851 MB random (' ',h)**
| matches   | linear ch | MT ch |
|-----------|-----------|-------|
| 129345192 | 2.336   | 0.916 |
| 19434803  | 0.996   | 0.216 |
|           |---------|-------|
| sum	    | 10.37   | 6.786 |

| bm-bc | bm-gs |
|-------|-------|
| 4.270 | 1.999 |
| 2.955 | 1.669 |
| 1.794 | 2.013 |
| 2.219 | 1.656 |
| 1.187 | 1.220 |
| 3.203 | 1.308 |
| 1.000 | 0.925 |
| 3.201 | 1.314 |