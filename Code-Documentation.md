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
TODO