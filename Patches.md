# Patches
This page includes patches that some might find useful for customizing yocto.

## Disable unicode
For simplicity and performance, tested on commit [`7617f6a`](https://github.com/ikozyris/yocto/commit/7617f6a071600a88273afc838db8d356b3cdea1f)
```diff
diff --git a/main.cpp b/main.cpp
index b205545..9ad818e 100755
--- a/main.cpp
+++ b/main.cpp
@@ -93,8 +93,8 @@ loop:
                print2header(tmp, 1);
                wmove(text_win, y, x);
 #endif
-               wget_wch(text_win, (wint_t*)s);
-               switch (s[0]) {
+               ch = wgetch(text_win);
+               switch (ch) {
                case DOWN:
                        if (ry >= curnum) // do not scroll indefinetly
                                break;
@@ -284,12 +284,9 @@ loop:
                default:
                        if (s[0] > 0 && s[0] < 32) // not a character
                                break;
-                       wins_nwstr(text_win, s, 1);
-                       wmove(text_win, y, x + 1);
-                       len = wcstombs(s2, s, 4);
-                       insert_s(*it, rx, s2, len);
-                       if (len > 1)
-                               ofx += len - 1; // Unicode character
+                       winsch(text_win, ch);
+                       insert_c(*it, x, ch);
+                       wmove(text_win, y, x+1);
                        break;
diff --git a/headers/gapbuffer.hpp b/headers/gapbuffer.hpp
index 8f796e2..6938556 100644
--- a/headers/gapbuffer.hpp
+++ b/headers/gapbuffer.hpp
@@ -1,7 +1,5 @@
 #include "headers.h"
 
-long signed ofx;
-
 #if defined(DEBUG)
 #define gap 2
 #define array_size 8
@@ -143,25 +140,17 @@ void apnd_s(gap_buf &a, const char *str)
 
 inline void eras(gap_buf &a)
 {
-       if (a[a.gps - 1] < 0) { // unicode
-               --a.gps;
-               --a.len;
-               --ofx;
-       }
        --a.gps;
        --a.len;
-       
 }
```

# Logging function
useful for debbuging
```cpp
void log(const char *str)
{
	FILE *logfile = fopen("/tmp/yocto-log.log", "a");
	fputs(str, logfile);
	fclose(logfile);
}
```

