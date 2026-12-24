# Mu-Law Audio Compression

A C program that reads a 16-bit PCM WAV file, compresses each sample to an 8-bit mu-law codeword, expands it again and writes the result back out as a WAV file. I wrote it in 2022 for SENG 440 at the University of Victoria. The repo keeps an unoptimized baseline, an optimized version and the timings for both.

## Layout

There are three copies of the program, one per stage of the exercise.

- `unoptimized/` is the baseline.
- `optimized/` is the hand-optimized C version. The changes are marked with `OPTIMIZATION` comments in the source.
- `hardware/` replaces the codeword logic with a custom `mulaw` instruction issued through inline assembly. No stock ARM core has that instruction, so the Makefile only generates assembly for this version.

Each directory contains:

- `main.c` - main flow of the program
- `mulaw.c` - mu-law codeword conversion
- `io.c` - WAV file input and output
- `main.s`, `io.s`, `mulaw.s` - the generated ARM assembly

The `gprof.log`, `cachegrind.out` and `massif.out` files are profiler output that I kept alongside the source. `timings.txt` holds the timing runs.

## Results

From `timings.txt`, for the 375421 samples in `test.wav`:

| Version | Compress | Decompress |
| ------- | -------- | ---------- |
| Unoptimized | 33.6 ms | 20.9 ms |
| Optimized | 7.9 ms | 5.0 ms |

That is a speed-up of 4.3x for compression and 4.1x for decompression.

## Target Machine

- Raspberry Pi 4 Model B
- Raspberry Pi OS (32-bit)

## Requirements

- gcc
- Arm Compiler Toolchain (arm-linux-gnueabihf)

The C itself is portable. `make unopt` and `make opt` also build and run with Apple clang on an arm64 Mac. The `.s` files are ARM only.

## Usage

- Compile and run the program: `make <opt | unopt>`
- Compile to ASM: `make <opt | unopt>-gen-asm`
- Compile ASM: `make <opt | unopt>-asm`
- Profile with gprof: `make <opt | unopt>-prof`

`make opt` builds `optimized/main.exe`, runs it on `optimized/test.wav`, prints the compress and decompress times and writes `optimized/decompressed.wav`.
