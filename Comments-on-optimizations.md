# Buffer size for reading
time in seconds for reading 2GB with fread<br>
Essentially, this temporary buffer is used to avoid huge latency in disk.
In yocto the default temp buffer size is 512 KB as speed stays stable after that.
<br><img src="https://github.com/ikozyris/yocto/assets/80053394/86e2d5be-2885-4d54-82ef-87f32b74c9b0" width="50%" align="right"></img>
|      |  min  |  max  |
|------|-------|-------|
| 1B   | 3.372 | 3.564 |
| 512B | 1.830 | 1.858 |
| 1KB  | 1.776 | 1.812 |
| 2KB  | 1.751 | 1.845 |
| 4KB  | 1.741 | 1.844 |
| 8KB  | 1.714 | 1.753 |
| 16KB | 1.698 | 1.793 |
| 32KB | 1.631 | 1.754 |
| 64KB | 1.639 | 1.681 |
| 128KB| 1.594 | 1.744 |
| 256KB| 1.580 | 1.692 |
| 512KB| 1.564 | 1.710 |
| 1MB  | 1.576 | 1.693 |
| 2MB  | 1.568 | 1.690 |
| 4MB  | 1.574 | 1.663 |

# Why are gap buffers so fast?
Cache locality matters. L2 cache has 20x less latency and 10x more bandwidth [[1]](https://www.intel.com/content/www/us/en/developer/articles/technical/memory-performance-in-a-nutshell.html). <br>
Ropes are trees, and use pointers. Cache misses increase as it is hard to predict which area of memory is the pointer going to hop to. <br>
Gapped buffers are just an array with a movable gap. There isn't anything easier to predict than a simple loop through an array. <br>
Also, due to the fact that arrays are contiguous in memory, vector extensions can be used to copy data (e.g. in memcpy). <br>
