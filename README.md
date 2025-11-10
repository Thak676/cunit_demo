The cunit library is for unit testing C.
https://cunit.sourceforge.net/

I am not too fond of using cunit personally. I don't remember exactly, but I believe there are cases where your unit testing will hang on one test (maybe it's an infinite loop, or maybe it's that your unit testing will crash if there's a segfault, I don't remember exactly).

I want unit tests where if a single unit test fails due to crash or infinite loop, it will continue on to the next unit test. I have switched to using Catch2. Though it is in cpp, I would think it's probably fine for testing C also.

On Ubuntu:
$ sudo apt install libcunit1-dev

Example of compilation:
$ gcc demo01.c -lcunit

