# Homework 01 - Toolchain

## Toolchain
Compiler: aarch64-linux-gnu-gcc
Version: Ubuntu 15.2.0
Target: AArch64 Linux

## Build
Run:
make clean
make

## Position Independent Code
The -fPIC option generates position-independent code.
It allows the shared library to be loaded at different
memory addresses at runtime.

## Architecture
The executable and shared library are compiled for ARM64.
They cannot normally run directly on an x86_64 host
because the processor architectures are different.

## Dynamic Linkage
The hello executable contains a NEEDED entry for
libmessage.so.

The print_message symbol is undefined in hello and
defined in libmessage.so.

The puts function is supplied by libc.so.6.

## Runtime Library Search
The executable uses $ORIGIN as its RUNPATH.
This allows the dynamic loader to find libmessage.so
in the same directory as the executable.

## Problems Solved
An old incompatible shared library caused a linker error.
Running make clean and rebuilding with the ARM64
cross-compiler resolved the issue.

## Hardware Testing
Skipped because hardware testing is optional.

