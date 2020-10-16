# Parser security testing

These tests were performed at midway, when our native component is capable of parsing the CAFF file format, but not yet capable to generate previews and metadata about the input files. The the code is f98055a.

## Visual Studio

`all.ruleset` contains all the rules enforced by Visual Studio. Most of the warnings were fixed during development, where the tool was wrong, the warning became suppressed.
Every such place is commented in the following manner: 

```
// warning message
//  comment explaining why it's not applicable
#prage warning(suppress: ...)
```

## Unit tests

So far, we only have 3 unit test; they check if our parser is capable of parsing the three input files without throwing any exceptions.
We achieved this, but in the near future, we plan to expand our functional tests into a bigger and more useful test suit.

## Flawfinder

```
$ ~/.local/bin/flawfinder --savehitlist=ff-hits.list -S .
Flawfinder version 2.0.11, (C) 2001-2019 David A. Wheeler.
Saving hitlist to ff-hits.list
Number of rules (primarily dangerous function names) in C/C++ ruleset: 223
Examining ./ciff.h
Examining ./Parser.cpp
Examining ./caff.h
Examining ./ciff.cpp
Examining ./caff.cpp

FINAL RESULTS:

./Parser.cpp:36:  [2] (misc) open:Check when opening files - can an attacker redirect it (via symlinks), force the opening of special file type (e.g., device files), move things around to create a race condition, control its ancestors, or change its contents? (CWE-362).
// I wasn't able to find a more atomic way to open files in modern C++
./caff.h:46:  [2] (buffer) char:Statically-sized arrays can be improperly restricted, leading to potential overflows or other issues (CWE-119!/CWE-120).  Perform bounds checking, use functions that limit length, or ensure that the size is larger than the maximum possible length.
// The statically sized char array is written by read(1) calls, not in a loop
./ciff.h:45:  [2] (buffer) char:Statically-sized arrays can be improperly restricted, leading to potential overflows or other issues (CWE-119!/CWE-120).  Perform bounds checking, use functions that limit length, or ensure that the size is larger than the maximum possible length.
// The statically sized char array is written by read(1) calls, not in a loop
./caff.cpp:15:  [1] (buffer) read:Check buffer boundaries if used in a loop including recursive loops (CWE-120, CWE-20).    // read not called in loop
./caff.cpp:16:  [1] (buffer) read:Check buffer boundaries if used in a loop including recursive loops (CWE-120, CWE-20).    // read not called in loop
./caff.cpp:17:  [1] (buffer) read:Check buffer boundaries if used in a loop including recursive loops (CWE-120, CWE-20).    // read not called in loop
./caff.cpp:18:  [1] (buffer) read:Check buffer boundaries if used in a loop including recursive loops (CWE-120, CWE-20).    // read not called in loop
./caff.cpp:23:  [1] (buffer) read:Check buffer boundaries if used in a loop including recursive loops (CWE-120, CWE-20).    // read not called in loop
./caff.cpp:28:  [1] (buffer) read:Check buffer boundaries if used in a loop including recursive loops (CWE-120, CWE-20).    // read not called in loop
./caff.cpp:46:  [1] (buffer) read:Check buffer boundaries if used in a loop including recursive loops (CWE-120, CWE-20).    // read not called in loop
./caff.cpp:51:  [1] (buffer) read:Check buffer boundaries if used in a loop including recursive loops (CWE-120, CWE-20).    // read not called in loop
./caff.cpp:56:  [1] (buffer) read:Check buffer boundaries if used in a loop including recursive loops (CWE-120, CWE-20).    // read not called in loop
./caff.cpp:61:  [1] (buffer) read:Check buffer boundaries if used in a loop including recursive loops (CWE-120, CWE-20).    // read not called in loop
./caff.cpp:66:  [1] (buffer) read:Check buffer boundaries if used in a loop including recursive loops (CWE-120, CWE-20).    // read not called in loop
./caff.cpp:71:  [1] (buffer) read:Check buffer boundaries if used in a loop including recursive loops (CWE-120, CWE-20).    // read not called in loop
./caff.cpp:82:  [1] (buffer) read:Check buffer boundaries if used in a loop including recursive loops (CWE-120, CWE-20).    // read not called in loop
./caff.cpp:95:  [1] (buffer) read:Check buffer boundaries if used in a loop including recursive loops (CWE-120, CWE-20).    // read not called in loop
./caff.cpp:125:  [1] (buffer) read:Check buffer boundaries if used in a loop including recursive loops (CWE-120, CWE-20).   // read not called in loop
./caff.cpp:133:  [1] (buffer) read:Check buffer boundaries if used in a loop including recursive loops (CWE-120, CWE-20).   // read not called in loop
./ciff.cpp:23:  [1] (buffer) read:Check buffer boundaries if used in a loop including recursive loops (CWE-120, CWE-20).    // read not called in loop
./ciff.cpp:24:  [1] (buffer) read:Check buffer boundaries if used in a loop including recursive loops (CWE-120, CWE-20).    // read not called in loop
./ciff.cpp:25:  [1] (buffer) read:Check buffer boundaries if used in a loop including recursive loops (CWE-120, CWE-20).    // read not called in loop
./ciff.cpp:26:  [1] (buffer) read:Check buffer boundaries if used in a loop including recursive loops (CWE-120, CWE-20).    // read not called in loop
./ciff.cpp:31:  [1] (buffer) read:Check buffer boundaries if used in a loop including recursive loops (CWE-120, CWE-20).    // read not called in loop
./ciff.cpp:36:  [1] (buffer) read:Check buffer boundaries if used in a loop including recursive loops (CWE-120, CWE-20).    // read not called in loop
./ciff.cpp:41:  [1] (buffer) read:Check buffer boundaries if used in a loop including recursive loops (CWE-120, CWE-20).    // read not called in loop
./ciff.cpp:46:  [1] (buffer) read:Check buffer boundaries if used in a loop including recursive loops (CWE-120, CWE-20).    // read not called in loop
./ciff.cpp:102:  [1] (buffer) read:Check buffer boundaries if used in a loop including recursive loops (CWE-120, CWE-20).   // reading 1 byte into a struct, stored in vectors
./ciff.cpp:103:  [1] (buffer) read:Check buffer boundaries if used in a loop including recursive loops (CWE-120, CWE-20).   // reading 1 byte into a struct, stored in vectors
./ciff.cpp:104:  [1] (buffer) read:Check buffer boundaries if used in a loop including recursive loops (CWE-120, CWE-20).   // reading 1 byte into a struct, stored in vectors

ANALYSIS SUMMARY:

Hits = 30
Lines analyzed = 724 in approximately 0.01 seconds (59704 lines/second)
Physical Source Lines of Code (SLOC) = 406
Hits@level = [0]   0 [1]  27 [2]   3 [3]   0 [4]   0 [5]   0
Hits@level+ = [0+]  30 [1+]  30 [2+]   3 [3+]   0 [4+]   0 [5+]   0 
Hits/KSLOC@level+ = [0+] 73.8916 [1+] 73.8916 [2+] 7.38916 [3+]   0 [4+]   0 [5+]   0
Minimum risk level = 1
Not every hit is necessarily a security vulnerability.
There may be other security vulnerabilities; review your code!
See 'Secure Programming HOWTO'
(https://dwheeler.com/secure-programs) for more information.
Saving hitlist to ff-hits.list
```

The findings are saved to a hitlist called `ff-hits.list`, so in the next iteration, they don't need to be reviewed again.



## Valgrind

```
$ valgrind --tool=memcheck --leak-check=yes --show-reachable=yes --num-callers=20 --track-fds=yes ./caff_parser ../ParserTestFiles/1.caff .      
==259170== Memcheck, a memory error detector
==259170== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al.
==259170== Using Valgrind-3.15.0 and LibVEX; rerun with -h for copyright info
==259170== Command: ./caff_parser ../ParserTestFiles/1.caff .
==259170== 
==259170== 
==259170== FILE DESCRIPTORS: 3 open at exit.
==259170== Open file descriptor 2: /dev/pts/2
==259170==    <inherited from parent>
==259170== 
==259170== Open file descriptor 1: /dev/pts/2
==259170==    <inherited from parent>
==259170== 
==259170== Open file descriptor 0: /dev/pts/2
==259170==    <inherited from parent>
==259170== 
==259170== 
==259170== HEAP SUMMARY:
==259170==     in use at exit: 0 bytes in 0 blocks
==259170==   total heap usage: 4 allocs, 4 frees, 81,440 bytes allocated
==259170== 
==259170== All heap blocks were freed -- no leaks are possible
==259170== 
==259170== For lists of detected and suppressed errors, rerun with: -s
==259170== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```

These 3 fds are stdin, stdout & stderr, not closing them is normal 


```
$ valgrind --tool=memcheck --leak-check=yes --show-reachable=yes --num-callers=20 --track-fds=yes ./caff_parser ../ParserTestFiles/2.caff .
==259391== Memcheck, a memory error detector
==259391== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al.
==259391== Using Valgrind-3.15.0 and LibVEX; rerun with -h for copyright info
==259391== Command: ./caff_parser ../ParserTestFiles/2.caff .
==259391== 
==259391== 
==259391== FILE DESCRIPTORS: 3 open at exit.
==259391== Open file descriptor 2: /dev/pts/2
==259391==    <inherited from parent>
==259391== 
==259391== Open file descriptor 1: /dev/pts/2
==259391==    <inherited from parent>
==259391== 
==259391== Open file descriptor 0: /dev/pts/2
==259391==    <inherited from parent>
==259391== 
==259391== 
==259391== HEAP SUMMARY:
==259391==     in use at exit: 0 bytes in 0 blocks
==259391==   total heap usage: 4 allocs, 4 frees, 81,440 bytes allocated
==259391== 
==259391== All heap blocks were freed -- no leaks are possible
==259391== 
==259391== For lists of detected and suppressed errors, rerun with: -s
==259391== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```

These 3 fds are stdin, stdout & stderr, not closing them is normal 


```
$ valgrind --tool=memcheck --leak-check=yes --show-reachable=yes --num-callers=20 --track-fds=yes ./caff_parser ../ParserTestFiles/3.caff .
==259504== Memcheck, a memory error detector
==259504== Copyright (C) 2002-2017, and GNU GPL'd, by Julian Seward et al.
==259504== Using Valgrind-3.15.0 and LibVEX; rerun with -h for copyright info
==259504== Command: ./caff_parser ../ParserTestFiles/3.caff .
==259504== 
==259504== 
==259504== FILE DESCRIPTORS: 3 open at exit.
==259504== Open file descriptor 2: /dev/pts/2
==259504==    <inherited from parent>
==259504== 
==259504== Open file descriptor 1: /dev/pts/2
==259504==    <inherited from parent>
==259504== 
==259504== Open file descriptor 0: /dev/pts/2
==259504==    <inherited from parent>
==259504== 
==259504== 
==259504== HEAP SUMMARY:
==259504==     in use at exit: 0 bytes in 0 blocks
==259504==   total heap usage: 4 allocs, 4 frees, 81,440 bytes allocated
==259504== 
==259504== All heap blocks were freed -- no leaks are possible
==259504== 
==259504== For lists of detected and suppressed errors, rerun with: -s
==259504== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```

These 3 fds are stdin, stdout & stderr, not closing them is normal 


## AFL

We compiled the binary with the C++ compiler of AFL and also instructed it to use Address Sanitizer (ASAN).
We used the supplied input caff files to fuzz our parser, although we had to patch AFL to accept files bigger then 1M.

```
                     american fuzzy lop 2.57b (caff_parser)

┌─ process timing ─────────────────────────────────────┬─ overall results ─────┐
│        run time : 0 days, 0 hrs, 4 min, 27 sec       │  cycles done : 100    │
│   last new path : 0 days, 0 hrs, 4 min, 19 sec       │  total paths : 8      │
│ last uniq crash : none seen yet                      │ uniq crashes : 0      │
│  last uniq hang : none seen yet                      │   uniq hangs : 0      │
├─ cycle progress ────────────────────┬─ map coverage ─┴───────────────────────┤
│  now processing : 2* (25.00%)       │    map density : 0.10% / 0.14%         │
│ paths timed out : 0 (0.00%)         │ count coverage : 1.00 bits/tuple       │
├─ stage progress ────────────────────┼─ findings in depth ────────────────────┤
│  now trying : havoc                 │ favored paths : 6 (75.00%)             │
│ stage execs : 126/128 (98.44%)      │  new edges on : 6 (75.00%)             │
│ total execs : 317k                  │ total crashes : 0 (0 unique)           │
│  exec speed : 1085/sec              │  total tmouts : 0 (0 unique)           │
├─ fuzzing strategy yields ───────────┴───────────────┬─ path geometry ────────┤
│   bit flips : 5/1216, 0/1208, 0/1192                │    levels : 3          │
│  byte flips : 0/152, 0/144, 0/128                   │   pending : 0          │
│ arithmetics : 0/8512, 0/7324, 0/5522                │  pend fav : 0          │
│  known ints : 0/474, 0/1971, 0/3030                 │ own finds : 5          │
│  dictionary : 0/0, 0/0, 0/295                       │  imported : n/a        │
│       havoc : 0/237k, 0/48.6k                       │ stability : 100.00%    │
│        trim : 100.00%/150, 0.00%                    ├────────────────────────┘
^C────────────────────────────────────────────────────┘          [cpu000: 38%]

+++ Testing aborted by user +++
[+] We're done here. Have a nice day!

```

AFL was shut down only when it completed 100 cycles, and it wasn't able to crash our parser.
During execution, map density was marked as purple; probably because the libs linked against our parser were not instrumented by AFL and the parser itself is not too complicated.
