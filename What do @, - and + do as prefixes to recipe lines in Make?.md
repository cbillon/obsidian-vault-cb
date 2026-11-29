---
tags:
  - makefile
---
They control the behaviour of make for the tagged command lines:

- `@` suppresses the normal 'echo' of the command that is executed.
    
- `-` means ignore the exit status of the command that is executed (normally, a non-zero exit status would stop that part of the build).
    
- `+` means 'execute this command under `make -n`' (or 'make -t' or 'make -q') when commands are not normally executed. See also the POSIX specification for [`make`](http://pubs.opengroup.org/onlinepubs/9699919799/utilities/make.html) and also [§9.3](https://www.gnu.org/software/make/manual/html_node/Instead-of-Execution.html#Instead-of-Execution) of the GNU Make manual.
    

The `+` notation is a (POSIX-standardized) generalization of the _de facto_ (non-standardized) mechanism whereby a command line containing `${MAKE}` or `$(MAKE)` is executed under `make -n`.