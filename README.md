# CoreMark on Raspberry Pi Pico and Pico 2

CoreMark implementation single-core and dual-core variants
for Raspberry Pi Pico (RP2040), and Raspberry Pi Pico 2 (RP2550).
For Pico 2, Cortex-M33 and RISC-V Hazard3 cores can be set for
single and dual-core runs (though, no mixed combinations).

Baremetal sources are from CoreMark [github.com/eembc/coremark)](https://github.com/eembc/coremark).
Implementation using the Raspberry Pi Pico C/C++ SDK 2.2.0
and the Pico tools 2.2.0-a4.

## Single core

Set `#define MULTITHREAD 1` in `core_portme.h`.

### Cortex-M0+ 125 MHz

`CMakeLists.txt` configuration:

```text
set(toolchainVersion 14_2_Rel1)
set(PICO_BOARD pico CACHE STRING "Board type")
```

```text
2K performance run parameters for coremark.
CoreMark Size    : 666
Total ticks      : 20246822
Total time (secs): 20.246822
Iterations/Sec   : 246.952337
Iterations       : 5000
Compiler version : GCC14.2.1 20241119
Compiler flags   : -O3
Memory location  : STACK
seedcrc          : 0xe9f5
[0]crclist       : 0xe714
[0]crcmatrix     : 0x1fd7
[0]crcstate      : 0x8e3a
[0]crcfinal      : 0xbd59
Correct operation validated. See README.md for run and reporting rules.
CoreMark 1.0 : 246.952337 / GCC14.2.1 20241119 -O3 / STACK
```

### Cortex-M33 150 MHz

`CMakeLists.txt` configuration:

```text
set(toolchainVersion 14_2_Rel1)
set(PICO_BOARD pico2 CACHE STRING "Board type")
```

```text
2K performance run parameters for coremark.
CoreMark Size    : 666
Total ticks      : 11518465
Total time (secs): 11.518465
Iterations/Sec   : 434.085618
Iterations       : 5000
Compiler version : GCC14.2.1 20241119
Compiler flags   : -O3
Memory location  : STACK
seedcrc          : 0xe9f5
[0]crclist       : 0xe714
[0]crcmatrix     : 0x1fd7
[0]crcstate      : 0x8e3a
[0]crcfinal      : 0xbd59
Correct operation validated. See README.md for run and reporting rules.
CoreMark 1.0 : 434.085618 / GCC14.2.1 20241119 -O3
```

### RISC-V Hazard3 150 MHz

`CMakeLists.txt` configuration:

```text
set(PICO_BOARD pico2 CACHE STRING "Board type")
set(toolchainVersion RISCV_ZCB_RPI_2_2_0_3)
```

```text
2K performance run parameters for coremark.
CoreMark Size    : 666
Total ticks      : 10059738
Total time (secs): 10.059738
Iterations/Sec   : 497.030837
Iterations       : 5000
Compiler version : GCC15.1.0
Compiler flags   : -O3
Memory location  : STACK
seedcrc          : 0xe9f5
[0]crclist       : 0xe714
[0]crcmatrix     : 0x1fd7
[0]crcstate      : 0x8e3a
[0]crcfinal      : 0xbd59
Correct operation validated. See README.md for run and reporting rules.
CoreMark 1.0 : 497.030837 / GCC15.1.0 -O3 / STACK
```

## Dual core

Set `#define MULTITHREAD 2` in `core_portme.h`.

### 2x Cortex-M0+ 125 MHz

`CMakeLists.txt` configuration:

```text
set(toolchainVersion 14_2_Rel1)
set(PICO_BOARD pico CACHE STRING "Board type")
```

```text
2K performance run parameters for coremark.
CoreMark Size    : 666
Total ticks      : 21750137
Total time (secs): 21.750137
Iterations/Sec   : 459.767219
Iterations       : 10000
Compiler version : GCC14.2.1 20241119
Compiler flags   : -O3
Parallel  Multicore : 2
Memory location  : STACK
seedcrc          : 0xe9f5
[0]crclist       : 0xe714
[1]crclist       : 0xe714
[0]crcmatrix     : 0x1fd7
[1]crcmatrix     : 0x1fd7
[0]crcstate      : 0x8e3a
[1]crcstate      : 0x8e3a
[0]crcfinal      : 0xbd59
[1]crcfinal      : 0xbd59
Correct operation validated. See README.md for run and reporting rules.
CoreMark 1.0 : 459.767219 / GCC14.2.1 20241119 -O3 / STACK / 2: Multicore
```

### 2x Cortex-M33 150 MHz

`CMakeLists.txt` configuration:

```text
set(toolchainVersion 14_2_Rel1)
set(PICO_BOARD pico2 CACHE STRING "Board type")
```

```text
2K performance run parameters for coremark.
CoreMark Size    : 666
Total ticks      : 13005093
Total time (secs): 13.005093
Iterations/Sec   : 768.929526
Iterations       : 10000
Compiler version : GCC14.2.1 20241119
Compiler flags   : -O3
Parallel  Multicore : 2
Memory location  : STACK
seedcrc          : 0xe9f5
[0]crclist       : 0xe714
[1]crclist       : 0xe714
[0]crcmatrix     : 0x1fd7
[1]crcmatrix     : 0x1fd7
[0]crcstate      : 0x8e3a
[1]crcstate      : 0x8e3a
[0]crcfinal      : 0xbd59
[1]crcfinal      : 0xbd59
Correct operation validated. See README.md for run and reporting rules.
CoreMark 1.0 : 768.929526 / GCC14.2.1 20241119 -O3 / STACK
```

### 2x RISC-V Hazard3 150 MHz

`CMakeLists.txt` configuration:

```text
set(PICO_BOARD pico2 CACHE STRING "Board type")
set(toolchainVersion RISCV_ZCB_RPI_2_2_0_3)
```

```text
2K performance run parameters for coremark.
CoreMark Size    : 666
Total ticks      : 11610874
Total time (secs): 11.610874
Iterations/Sec   : 861.261607
Iterations       : 10000
Compiler version : GCC15.1.0
Compiler flags   : -O3
Parallel  Multicore : 2
Memory location  : STACK
seedcrc          : 0xe9f5
[0]crclist       : 0xe714
[1]crclist       : 0xe714
[0]crcmatrix     : 0x1fd7
[1]crcmatrix     : 0x1fd7
[0]crcstate      : 0x8e3a
[1]crcstate      : 0x8e3a
[0]crcfinal      : 0xbd59
[1]crcfinal      : 0xbd59
Correct operation validated. See README.md for run and reporting rules.
CoreMark 1.0 : 861.261607 / GCC15.1.0 -O3 / STACK / 2: Multicore
```
