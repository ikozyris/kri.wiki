## Offsets
A key concept in this text editor is the offset between the **bytes** in the buffer and the position of the **displayed characters** in the screen.
This is caused by 3 things:
 - Multi-byte unicode points (UTF-8)
 - Tabs
 - Line cuts (or wraps)

In an ideal text with only ASCII characters (except tabs), the text editor would be much simpler, an offset would exist only when a line is cut. The character 'π' is 2 bytes in UTF-8 but just 1 displayed character in the terminal, causing an offset of `1`. The tab has an offset of `-7`.

**dchars + offset = bytes**

### Line Cuts
To get the byte of the current byte where the cursor's x is at, the offset must be increased by `maxx - 1` at every cut.

#### Edge Cases
A tab gets cut, so the line doesn't have `maxx - 1` displayed characters, then the offset of cutting is different.
Multibyte characters can't be cut in half as cutting occurs only on displayed characters, which is one.

> Note: currently only 2-byte multibyte characters are supported (although trivial to extend)

## Gap buffer
Text is typically represented as a string (an array of characters). However, in text editors the text is not constant, but there are insertions and deletions at any position in the array. In a normal dynamic array (e.g. vector) this operation too slow (O(n^2)).
A Gap buffer is a dynamic array with a gap. This allows fast (O(1)) insertions and deletions while the cursor is before the gap, moving the gap to the cursor is O(n). Other approaches are tree-based structures, which lack cache locality.

In this implementation, each line is a gap buffer, and each line is a node in a linked list. To reduce memory usage the struct is packed in 16 bytes using various optimizations as described in the [respective commit](https://github.com/ikozyris/kri/commit/4b2e6d546dde467ac3add2a78d51a69cfe3f4f11).