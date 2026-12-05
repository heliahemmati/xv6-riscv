# Workshop 4 · getppid on xv6-riscv

H4X source was unavailable. This submission implements and runs the exercise on MIT xv6-riscv at commit `fa2ddcb7ca87a77af579380a6eafd5aff163b44f`.

`getppid` is a shell builtin because the syscall must report the parent of the shell process itself. The kernel reads the parent under `wait_lock` and returns zero for a process with no parent.

## Reproduce

With a RISC-V GCC/binutils toolchain and QEMU installed:

```sh
git clone https://github.com/mit-pdos/xv6-riscv.git
cd xv6-riscv
git checkout fa2ddcb7ca87a77af579380a6eafd5aff163b44f
git apply ../getppid.patch
make qemu
```

On the tested macOS setup, `make TOOLPREFIX=riscv64-elf- qemu` selects Homebrew's toolchain. The recorded run used QEMU 11.1.4 and GCC 16.2.0.

1. In the first shell, press Ctrl-P for the process list and run `getppid`. Its result should equal the PID of `init`.
2. Run `sh` to open a nested shell. Press Ctrl-P again and run `getppid`. Its result should equal the PID of the first shell.
3. Press Ctrl-D to return to the first shell. Repeat `getppid` to confirm that its result is unchanged.

## Recorded result

| Shell | PID from process list | Expected parent | Actual output |
| --- | ---: | --- | ---: |
| Initial shell | 2 | init (PID 1) | 1 |
| Nested shell | 3 | Initial shell (PID 2) | 2 |
| Initial shell after Ctrl-D | 2 | init (PID 1) | 1 |

The nested shell also returned 2 with surrounding whitespace. After returning to the first shell, `echo shell-ok` confirmed normal command execution. The console transcript uses `^D` to display the Ctrl-D control character.

The patch, console transcript, call-path diagram, and written answers are included.
