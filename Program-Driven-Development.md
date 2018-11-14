# Program-Driven Development

**Methodology**: develop the libos and complete its support for libc in iterations, each of which enables an increasingly-complex C program.

## Syscalls

Currently-implemented syscalls: `spawn`, `wait4`, `open`, `read`, `write`, `close`

Other syscalls will be implemented with its libc support together in the iterations below.

## Iterations

 * **An empty program (this weak's target)**
   * Libc: `main` with `argv` and `envp`
   * Syscall: `exit_group`
 * A program using heap
   * Libc: `malloc`, `free`
   * Syscall: `brk`
 * A hello world
   * Libc: `printf`
   * Syscall: `write`
 * A tiny shell (https://github.com/brenns10/lsh)
   * Libc: `getchar`, `spawn`
   * Syscall: `chrdir`, `spawn`, `waitpid`
 * A Pthread hello world
   * Libc: `pthread_xxx`
   * Syscall: `clone`, `exit`, `futex`, `sched_xxx`, `set_tid_address`, `set_robust_list`
 * Anakin
   * Libc: ...
   * Syscall: ...


