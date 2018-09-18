Welcome to the Unix-and-Shell-Programming-16CS33 wiki!

bzcat command options:

-q:--quiet
    suppress non-essential warning messages.
    Messages pertaining to I/O errors and
    other critical events will not be 
    suppressed.
![](https://github.com/Aishwaryachikorde1/Unix-and-Shell-Programming-16CS33/blob/master/bzcat%20q.PNG)

-v:--verbose
    verbose mode--show the compression ratio for
    each file processed.Further -v's increase the
    verbosity level,spewing out lots of information
    which is primarily of interest for diagnostic
    purpose.
![](https://github.com/Aishwaryachikorde1/Unix-and-Shell-Programming-16CS33/blob/master/bzcat%20v.PNG)
-h:--help
    print a help message and exit.
![](https://github.com/Aishwaryachikorde1/Unix-and-Shell-Programming-16CS33/blob/master/bzcat%20h.PNG)

-L:--license -V--version
    Display the software version,license
    terms and conditions.
    To show the license information of bzcat,the "-L"
    option will show version and license information about the "bzcat"
    application.
![](https://github.com/Aishwaryachikorde1/Unix-and-Shell-Programming-16CS33/blob/master/bzcat%20L.PNG)

-1:(or--fast)to-9(or--best)
   set the block size to 100 k,200 k..900 k when
   compressing.Has no effect when
   decompressing.see MEMORY MANAGEMENT
   below.The --fast and--best aliases are primarily
   for GNU gzip compatibility.In particular,--fast
   doesn't make things significantly faster.And--
   best merely selects the default behaviour.
![](https://github.com/Aishwaryachikorde1/Unix-and-Shell-Programming-16CS33/blob/master/bzcat%201.PNG)
