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


