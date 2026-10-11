Windshield commentaries should starts with '#ws' prefix and space before it.

## Types of commentaries

Windshield has 2 types of commentaries:

- First type uses only in C or C++ files and looks like "// #ws [destination]". Write a path to the header file instead "[destination]". Windshield automatically adds an include folder path, which specified in config. For example, we have "// #ws myheader.h" in our file and "include/" in config. So, in that case, windshield will put our function declaration into header, which locates in "include/" folder and called "myheader.h"(Full path will looks like: "include/myheader.h").

- Second type uses only in headers and looks like "// #ws declarations start" or "// #ws declarations end". It uses to indicate windshield where our function needed to be. For example, we have function declaration and "// #ws myheader.h" above it. So, if we have those commentaries in our header, function declaration will be put between them.