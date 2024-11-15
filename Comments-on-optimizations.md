# Buffer size for reading
> This is not the algorithm used by yocto

time in seconds for reading 2GB with various buffer sizes.<br>
Essentially, this temporary buffer is used to avoid huge latency in disk.
In yocto the default temp buffer size is 512 KiB as speed stays stable after that.
<br><img src="https://github.com/ikozyris/yocto/assets/80053394/86e2d5be-2885-4d54-82ef-87f32b74c9b0" width="50%" align="right"></img>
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

GCC 13.2.0:
|   settings           | size |
|----------------------|------|
| optim + synt + sdbg  | 47k  |
| optim + synt         | 43k  |
| optim + ddbg         | 57k  |
| size                 | 35k  |
| size + synt          | 35k  |
| fdbg                 | 191k |

LLVM: 18.1.3
|   settings           | size |
|----------------------|------|
| optim + synt + sdbg  | 44k  |
| optim + synt         | 40k  |
| optim + ddbg         | 48k  |
| size                 | 35k  |
| size + synt          | 40k  |
| fdbg                 | 275k |