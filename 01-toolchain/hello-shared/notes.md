# Notes

## Build 
- make (for gcc)
- make CROSS_COMPILE=aarch64-linux- (for ARM64/Pi)
- make clean (Clean all)

## Makefile

-The option -fPIC produces position-independent code. A shared library can be loaded at a random memory address in each program, so its code must not depend on fixed addresses. Because the code does not need to be modified, one copy can be shared between many programs in memory.

## Cross-compile and verify the architecture
- Reference: `file-output.txt`. 
- `file` reports `hello` as an ARM aarch64 executable and `libmessage.so` as an ARM aarch64 shared object.
- The cross-compiler runs on my x86-64  PC, but it produces instructions for an ARM64 CPU. My PC's CPU cannot execute those instructions, so running ./hello fails with "bash: ./hello: cannot execute binary file: Exec format error". The program also expects the ARM64 dynamic loader /lib/ld-linux-aarch64.so.1, which does not exist on my PC.

## Dynamic linkage
Reference: `linkage-output.txt`.

- 1 `hello` has the entry `NEEDED [libmessage.so]`, which records the dependency on my library.
- 2 `print_message` is `U` (undefined) in `hello` and `T` (defined) in`libmessage.so`. 
    The dynamic loader connects them when the program starts.
- 3 `libmessage.so` needs puts from glibc. I wrote `printf`, but GCC replaced it with puts because printf string had no % formatting 
    and ended with \n, which is exactly what puts does.

  ### Finding the library at runtime
- `-L. -lmessage` only helps the linker at build time. It is not stored in `hello`;
  only the library's name is stored.
- **My choice: `$ORIGIN` rpath.** `$ORIGIN` tells the loader to look in program folder.
  I add it with `$(CC) -o hello main.o -L. -lmessage -Wl,-rpath,'$$ORIGIN'` in the rule that builds `hello`.
- It is better than an absolute path because `/home/aziz/...` does not exist on the Pi.
- I did not use `LD_LIBRARY_PATH=.` because `.` means the current folder (in my test, the home folder), not the program's folder.
  In my test, I ran `/tmp/demo/hello` from my home folder and it still worked with `$ORIGIN`.
- The native build stores this as `RUNPATH` and the Bootlin build stores it as `RPATH`. Both work here.