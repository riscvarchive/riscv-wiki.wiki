# RISC-V Software Ecosystem Overview

This document captures the status of the RISC-V Software Ecosystem. Please add
to the list and fix inaccuracies.

* [Simulators](#simulators)
* [Object toolchain](#object-toolchain)
* [Debugging](#debugging)
* [C compilers and libraries](#c-compilers-and-libraries)
* [Boot loaders and monitors](#boot-loaders-and-monitors)
* [Kernels](#kernels)
* [Operating systems](#operating-systems)
* [Compilers and runtimes for other languages](#compilers-and-runtimes-for-other-languages)
* [Forth kernels](#forth-kernels)
* [IDEs](#ides)

**We would like to enlist community help for the software ports in the [Help Wanted](#help-wanted) section.**

# Simulators

## riscvOVPsim - A FREE, Complete, Fully Functional, Configurable RISC-V Simulator

* Maintainer(s): Imperas Software, Ltd., using OVP Open Standard APIs (www.imperas.com)
* Version: 01 Nov 2018 Version: 20181101.0
* Upstream repository: https://github.com/riscv/riscv-ovpsim
* Privileged Spec: Privilege 1.10, 1.11a (April 2018 draft)[not hypervisors as currently in flux]
* User Spec: RISCV.org User 2.2, 2.3a (April 2018 draft)
* Compliance status: passes all 12 RISC-V Foundation Compliance Test Suites (6-Dec-2018)
* Model license: Apache 2.0
* The riscvOVPsim simulator implements the full and complete functionality of the RISC-V Foundation's public User and Privilege specifications.
* Developed to assist RISC-V adopters to become compliant to the RISC-V specifications. The latest RISC-V compliance test suite and framework can be downloaded from https://www.github.com/riscv/riscv-compliance.
* riscvOVPsim includes an industrial quality model and simulator of RISC-V processors for use for compliance and test development. It has been developed for personal, academic, or commercial use, and the model is provided as open source under the Apache 2.0 license. The simulator is provided under the under Open Virtual Platforms (OVP) Fixed Platform Kits license that enables download and usage. riscvOVPsim and Imperas RISC-V support is actively maintained and enhanced.
* Runtime configurable settings for all RISC-V specification options makes it very easy to compare run time results with any RTL implementations.
* Full commercial features including variant selection, comprehensive trace, GDB/Eclipse graphical source code debug, semihosting, and RISC-V foundation signature dump facility for compliance testing.
* The simulator is command line configurable to enable/disable all current optional and processor specific options.
* The simulator is developed, licensed and maintained by Imperas Software and it is fully compliant to the OVP open standard APIs.
* User Guide available: https://github.com/riscv/riscv-ovpsim/blob/master/doc/riscvOVPsim_User_Guide.pdf
* Model source available: https://github.com/riscv/riscv-ovpsim/tree/master/source

## DBT-RISE-RISCV

* Maintainer(s): MINRES Technologies (www.minres.com)
* Version: HEAD
* Future work: cycle estimation, code coverage collection, full support of rv64 and base ISA extensions
* Upstream repository: https://github.com/Minres/DBT-RISE-RISCV
* Privileged Spec: 1.10
* User Spec: 2.2
* Licensing: BSD-3-Clause

## FireSim

* Maintainers: Sagar Karandikar, Howard Mao, Donggyu Kim, David Biancolin, Alon Amid, [Berkeley Architecture Research](https://bar.eecs.berkeley.edu)
* Status: Fully open source, actively maintained, support on [mailing list](https://groups.google.com/forum/#!forum/firesim)
* Website: https://fires.im
* Upstream repository: https://github.com/firesim/firesim
* Documentation: https://docs.fires.im
* Privileged Spec: 1.10
* User Spec: 2.2
* Automated Cycle-exact FPGA-Accelerated Full-System Simulation of Rocket Chip-based systems on EC2 F1, derived from Rocket Chip RTL
* Scalable, simulates one to thousands of nodes, with or without a cycle-accurate Ethernet network simulation
* Includes peripherals like UART (SiFive), Block Device (ucb-bar), Ethernet NIC (ucb-bar)
* Includes full target software stack, including RISC-V Linux version, buildroot, fedora images
* ISCA 2018 Paper: https://sagark.org/assets/pubs/firesim-isca2018.pdf
* Licensing: BSD

## gem5

* Maintainer(s): Alec Roelke (University of Virginia)
* Version: HEAD
* Upstreaming status: Upstream support for SE mode
* Future work: Linux toolchain, FS mode
* RISC-V repository:
* Upstream repository: https://gem5.googlesource.com/public/gem5/
  https://github.com/uart/gem5-mirror (Git mirror)
* Privileged Spec:
* User Spec: 2.0
* ABI:
* Links:
https://groups.google.com/a/groups.riscv.org/forum/#!topic/sw-dev/se0TVeaA_JI

## Imperas

 * Status: commercially supported solution
 * Website: http://www.imperas.com/riscv
 * Privileged Spec: Privilege 1.10, 1.11a (April 2018 draft)[not hypervisors as currently in flux]
 * User Spec: RISCV.org User 2.2, 2.3a (April 2018 draft)
 * Compliance status: passes all 12 RISC-V Foundation Compliance Test Suites (6-Dec-2018)
 * Processor ISA subsets available: RV32I, RV32IM, RV32IMC. RV32IMA, RV32IMAC, RV32IMAFD, RV32G, RV32GC, RV32GN, RV32E, RV32EC, RV64I, RV64IM, RV64IMC, RV64IMA, RV64IMAC, RV64G, RV64IMAFD, RV64GC, RV64GCN
 * Cores modeled: SiFive E31, E51, U54; Andes: N25, NX25, Microsemi MiV_RV32IMA
 * SoC, Modules, Platforms (under development): Microsemi: SmartFusion2, PolarFire, RTG4, IGLOO2, SiFive: U54-MC
 * Technology: JIT Code Morphing simulator running 1,000 MIPS speed with over 170 CPU models of all ISAs including 10+ RISC-V processor models
 * RISC-V ISS Product: very fast simulation of any RISC-V core with semihosting and GDB/Eclipse debug
 * RISC-V system emulator with library of over 200 components of Ethernet, USB, CAN, UARTs, and many other peripherals. Standard platforms available or develop your own virtual platforms
 * Multicore debugger available for SMP and AMP heterogeneous multi-core and many-core systems
 * Models boot standard OS such as FreeRTOS, Linux
 * High Speed: there a parallel simulation option called QuantumLeap to make use of the host PC parallelism to gain max simulation speed
 * Imperas also has over 100 models of all ARM (upto ARMv8): Cortex-A, Cortex-R and Cortex-M processors as well as many extendable platform kits of ARM reference designs that run many popular operating systems such as Linux, SMP Linaro Linux, FreeRTOS, ... http://www.ovpworld.org/variants
 * Imperas also has models of most other public ISAs and CPUs from various vendors including Andes, ARM, MIPS, Renesas, Power, Synopsys ARC, Xilinx MicroBlaze, Intel Altera Nios II, Microchip Microsemi, SiFive. http://www.ovpworld.org/groups
 * The Imperas simulators use the OVPworld models and there are over 200 behavioural models of peripheral components such as ethernet, usb, can, uart, dma, etc...  http://www.ovpworld.org/peripherals and many example reference platforms http://www.ovpworld.org/platforms
 * Licensing: models available under Apache 2.0  open source license

## jor1k

* Maintainer(s): Sebastian Macke
* Status:
* Website: http://s-macke.github.io/jor1k/demos/riscv.html
* Repository: https://github.com/s-macke/jor1k/
* Privileged Spec: 1.10.0
* User Spec: 2.0

## OVPsim

 * Status: freely available for non-commercial usage
 * Development: simulator, models and platforms actively being developed
 * Maintainer(s): Imperas Software (www.imperas.com)
 * Version: latest released listed on  https://en.wikipedia.org/wiki/OVPsim
 * Website: http://www.ovpworld.org/riscv
 * Privileged Spec: Privilege 1.10, 1.11a (April 2018 draft)[not hypervisors as currently in flux]
 * User Spec: RISCV.org User 2.2, 2.3a (April 2018 draft)
 * Compliance status: passes all 12 RISC-V Foundation Compliance Test Suites (6-Dec-2018)
 * Processor ISA subsets available: RV32I, RV32IM, RV32IMC. RV32IMA, RV32IMAC, RV32IMAFD, RV32G, RV32GC, RV32GN, RV32E, RV32EC, RV64I, RV64IM, RV64IMC, RV64IMA, RV64IMAC, RV64G, RV64IMAFD, RV64GC, RV64GCN
 * Cores modeled: SiFive E31, E51, U54; Andes: N25, NX25, A25, AX25, Microsemi MiV_RV32IMA
 * SoC, Modules, Platforms (under development): Microsemi: SmartFusion2, PolarFire, RTG4, IGLOO2, SiFive: U54-MC
 * Models boot standard OS such as FreeRTOS, Linux
 * OVP also has over 100 models of all ARM (upto ARMv8): Cortex-A, Cortex-R and Cortex-M processors as well as many extendable platform kits of ARM reference designs that run many popular operating systems such as Linux, SMP Linaro Linux, FreeRTOS, ... http://www.ovpworld.org/variants
 * OVP also has models of most other public ISAs and CPUs from various vendors including Andes, ARM, MIPS, Renesas, Power, Synopsys ARC, Xilinx MicroBlaze, Intel Altera Nios II, Microchip Microsemi, SiFive. http://www.ovpworld.org/groups
 * The OVP simulators use the OVPworld models and there are over 200 behavioural models of peripheral components such as ethernet, usb, can, uart, dma, etc...  http://www.ovpworld.org/peripherals and many example reference platforms http://www.ovpworld.org/platforms
 * Licensing: models available under Apache 2.0 open source license

## QEMU

* Maintainer(s): Sagar Karandikar (University of California, Berkeley), Bastian Koppelmann (University of Paderborn), Alex Suykov, Stefan O'Rear and Michael Clark (SiFive).
* Version: 2.12.0
* Upstreaming status: upstream
* Future work:
 * Runtime changes to `misa` to model instruction set subsets.
 * SPI, GPIO support for SiFive E series.
 * Cadence Ethernet for SiFive U series.
* RISC-V repository: https://github.com/riscv/riscv-qemu
* Upstream repository: http://git.qemu.org/qemu.git
* Privileged Spec: 1.9.1, 1.10
* User Spec: 2.2
* ABI:

## Renode

* Maintainer: Antmicro Ltd (http://antmicro.com)
* Status: fully open source, with commercial support
* Website: https://renode.io
* Upstream repository: https://github.com/renode/renode
* Privileged Spec: 1.10, 1.9.1
* User Spec: 2.2
* Support for full SoC emulation, runs unmodified software, fully deterministic execution
* Integration with popular tools like GDB, Eclipse, Robot Framework, Wireshark etc
* Support for multinode environments, with wired and wireless communication
* Also supports ARM Cortex-A, ARM Cortex-M, X86 and PowerPC
* Licensing: MIT

## RISCVEMU

* Maintainer(s): Fabrice Bellard
* Version:
* Website: http://bellard.org/riscvemu/
* Privileged Spec: 1.9.1
* User Spec: 2.1
* ABI:

## Spike

* Maintainer(s): Andrew Waterman (SiFive), Yunsup Lee (SiFive)
* Version: HEAD
* Future work:
* Upstream repository: https://github.com/riscv/riscv-isa-sim
* Privileged Spec: 1.9.1
* User Spec: 2.0
* ABI:

## Angel

* Maintainer(s): Sagar Karandikar (University of California, Berkeley)
* Status: No longer maintained.
* Version:
* Future work:
* RISC-V repository: https://github.com/riscv/riscv-angel
* Privileged Spec:
* User Spec: 2.0
* ABI:

# Object toolchain

## Binutils

* Maintainer(s): Andrew Waterman (SiFive), Palmer Dabbelt (SiFive), Jim Wilson (SiFive)
* Version: 2.28
* Upstreaming status: Upstream, RISC-V support available starting in 2.28
* Future work:
* RISC-V repository: https://github.com/riscv/riscv-binutils-gdb
* Upstream repository: https://sourceware.org/git/gitweb.cgi?p=binutils-gdb.git
* Privileged Spec: 1.9.1
* User Spec: 2.0
* ABI:
* Links:
https://groups.google.com/a/groups.riscv.org/forum/#!searchin/sw-dev/binutils/sw-dev/RS_wN0-wpCI/X923RdnDBQAJ

## LLVM

* Maintainer(s): Alex Bradbury (lowRISC)
* Version: HEAD
* Upstreaming status: MC changes are upstream, assembler and initial codegen patches submitted
* Future work:
  * Resolve remaining issues with GCC torture suite test cases (mostly calling convention related)
  * Expand support for different ISA variants, PIC/PIE code models etc
  * Scheduling model, peephole optimisations, and performance comparison vs GCC-generated code
* Upstream repository:
  * http://llvm.org/viewvc/llvm-project/llvm/trunk
  * https://github.com/llvm-mirror/llvm (Git mirror)
  * https://github.com/lowrisc/riscv-llvm (patch series)
* Privileged Spec:
* User Spec: 2.0
* ABI:
* Links: http://llvm.org/viewvc/llvm-project/llvm/trunk/lib/Target/RISCV/

## Cranelift

* Version: HEAD
* Repository: https://github.com/CraneStation/cranelift

# Debugging

## Gdb

* Maintainer(s): Andrew Burgess (Embecosm), Palmer Dabbelt (SiFive)
* Version: HEAD
* Upstreaming status: Bare metal support committed upstream 6 March 2018, will be in next (8.2) release.
* Future work: Add XML target description support, non-DWARF stack unwinding, Linux application debugging
* RISC-V repository: https://github.com/riscv/riscv-binutils-gdb
* Upstream repository: https://sourceware.org/git/gitweb.cgi?p=binutils-gdb.git
* Privileged Spec: 1.9.1
* User Spec: 2.0
* ABI:
* Links:
  * https://sourceware.org/ml/gdb-patches/2018-03/msg00070.html
  * https://sourceware.org/ml/gdb-patches/2018-03/msg00071.html
  * https://sourceware.org/ml/gdb-patches/2018-03/msg00072.html

## OpenOCD

* Maintainer(s): Tim Newsome, Megan Wachs, Palmer Dabbelt (SiFive)
* Version: 0.10.0-dev
* Upstreaming status: Not started
* Future work: 
  * Implementing System Bus Access
  * Implementing semihosting and/or proxied syscalls
* RISC-V repository: https://github.com/riscv/riscv-openocd
* Upstream repository: https://sourceforge.net/p/openocd/code/ci/master/tree/
* Debug Spec Working Directory: https://github.com/riscv/riscv-debug-spec
* Debug Spec: https://github.com/riscv/riscv-debug-spec/blob/0.13/riscv-debug-spec.pdf
* Supported Debug Spec version(s): 0.11, 0.13

## GNU MCU Eclipse OpenOCD

A binary distribution of OpenOCD with support for RISC-V.

* Maintainer(s): Liviu Ionescu
* Web: https://gnu-mcu-eclipse.github.io/openocd/
* Repository: https://github.com/gnu-mcu-eclipse/openocd
* Build: https://github.com/gnu-mcu-eclipse/openocd-build
* Binary package installer: https://www.npmjs.com/package/@gnu-mcu-eclipse/openocd 

## Imperas Multi Processor Debugger

 * Status: commercially supported solution
 * Website: http://www.imperas.com/riscv#debug
 * Single core: simulator provides gdbServer for single core debug with GDB/Eclipse
 * Multi-Core debug available in Eclipse to debug SMP and AMP heterogeneous multi-core systems including all processor instances and peripheral behavioral components
 * Links: http://www.imperas.com/msdk-advanced-multicore-software-development-kit#Debug

# C compilers and libraries

## GCC

* Maintainer(s): Andrew Waterman (SiFive), Palmer Dabbelt (SiFive), Jim Wilson (SiFive)
* Version: 7.1
* Upstreaming status: Upstream as of 7.1 release
* Future work:
* RISC-V repository: https://github.com/riscv/riscv-gcc
* Upstream repository:
  https://gcc.gnu.org/viewcvs/gcc/trunk/
  https://sourceware.org/git/gitweb.cgi?p=binutils-gdb.git (Git mirror)
* Privileged Spec: 1.9.1
* User Spec: 2.0
* ABI:

## GNU MCU Eclipse RISC-V Embedded GCC (riscv-none-embed-gcc)

A binary distribution of the RISC-V toolchain, intended for bare-metal embedded applications.

* Maintainer(s): Liviu Ionescu
* Web: https://gnu-mcu-eclipse.github.io/toolchain/riscv/
* Repository: https://github.com/gnu-mcu-eclipse/riscv-none-gcc
* Build: https://github.com/gnu-mcu-eclipse/riscv-none-gcc-build
* Binary package installer: https://www.npmjs.com/package/@gnu-mcu-eclipse/riscv-none-gcc 

## clang

## CompCert

* Maintainer(s): Prashanth Mundkur (SRI)
* Version: 3.1
* Upstreaming status: RISC-V support is upstream as of 3.1
* Future work:
* RISC-V repository: https://github.com/pmundkur/CompCert/blob/riscv-2.6-alpha/
* Upstream repository: https://github.com/AbsInt/CompCert.git
* Privileged Spec:
* User Spec: 2.0
* ABI:

## Glibc ##

* Maintainer(s): Palmer Dabbelt (SiFive), Andrew Waterman (SiFive), DJ Delorie (Red Hat), Darius Rad (Bluespec)
* Version: 2.27
* Status: Upstream, RISC-V support available starting in 2.27
* Future work:
* RISC-V repository: https://github.com/riscv/riscv-glibc
* Upstream repository: https://sourceware.org/git/?p=glibc.git
* Privileged Spec:
* User Spec: 2.0
* ABI:

## Newlib

* Maintainer(s): Kito Cheng (Andes)
* Version: 2.5.0
* Status: Upstream, RISC-V support available starting in 2.5.0
* Future work: Prepare patches for review.
* RISC-V repository: https://github.com/riscv/riscv-newlib
* Upstream repository: git://sourceware.org/git/newlib-cygwin.git
* Privileged Spec:
* User Spec: 2.0
* ABI:

## Musl ##

* Maintainer(s):
* Version:
* Status:
* Upstreaming status:
* Future work:
* RISC-V repository:
* Upstream repository:
* Privileged Spec:
* User Spec: 2.0
* ABI:

# Boot loaders and monitors

## coreboot ##

* Maintainer(s): Ron Minnich (Google), Jonathan Neuschäfer
* Version: master
* Status: runs on spike, lowRISC/Nexys4DDR. Linux doesn't quite work yet.
* Upstreaming status: upstream
* Future work:
* RISC-V repository:
* Upstream repository: https://review.coreboot.org/cgit/coreboot.git/
* Privileged Spec: 1.9
* User Spec: 2.0
* ABI:

More information:
* https://riscv.org/wp-content/uploads/2016/01/Tues1345-riscvcoreboot.pdf
* https://www.youtube.com/watch?v=-KnwZzbvp1c (coreboot on RISC-V, Ron Minnich, RISC-V workshop)
* https://www.youtube.com/watch?v=CDNIWuf1jAk (coreboot on RISC-V, Ron Minnich, coreboot conference 2016)

## UEFI ##

* Maintainer(s): Abner Chang, Dong Wei (HP Enterprise)
* Version:
* Status:
* Upstreaming status:
* Future work:
* RISC-V repository:
* Upstream repository:
* Privileged Spec:
* User Spec: 2.0
* ABI:

https://riscv.org/wp-content/uploads/2016/01/Tues1415-RISC-V-and-UEFI.pdf

## Proxy Kernel/BBL ##

* Maintainer(s):
* Version:
* Status:
* Upstreaming status:
* Future work:
* Upstream repository: https://github.com/riscv/riscv-pk
* Privileged Spec: 1.9.1
* User Spec: 2.0
* ABI:

# Kernels

## Linux Kernel ##

* Maintainer(s): Andrew Waterman (SiFive), Albert Ou (SiFive), Palmer Dabbelt (SiFive)
* Version: 4.15
* Upstreaming status: Merged
* Future work:
* RISC-V repository: https://github.com/riscv/riscv-linux
* Upstream repository: https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git
* Privileged Spec: 1.10
* User Spec: 2.0
* ABI:

## seL4

* Maintainer(s): Hesham Almatary and Data61/CSIRO
* Version: 9.0.1
* Status: Merged upstream.
* Upstreaming status: Done.
* Future work: Benchmarking.
* RISC-V repository: https://github.com/heshamelmatary/sel4riscv-manifest/blob/master/sel4test-06032018.xml
* Upstream repository: https://github.com/seL4/seL4
* Privileged Spec: 1.10
* User Spec: 2.1
* ABI:
* Links: http://heshamelmatary.blogspot.com.au/2017/06/update-sel4risc-v-smp-support-sel4.html

## RTEMS

* Maintainer(s): Hesham Almatary
* Version: 4.12
* Status: Works for RV32 and RV64, on Spike.
* Upstreaming status: Done.
* Future work: SMP, optimization and more BSP (HW boards, IO, etc) support.
* RISC-V repository:
* Upstream repository: https://git.rtems.org/rtems/
* Privileged Spec: 1.10
* User Spec: 2.1
* ABI:
* Links: http://heshamelmatary.blogspot.com.au/2017/10/risc-v-rtems-port-is-upstream.html


## FreeRTOS

* Maintainer(s):
* Version:
* Status:
* Upstreaming status:
* Future work:
* RISC-V repository:
* Upstream repository:
* Privileged Spec:
* User Spec: 2.0
* ABI:

## Apache Mynewt

* Maintainer(s): James Pace, Runtime
* Version:
* Status:
* Upstreaming status:
* Future work:
* RISC-V repository:
* Upstream repository:
* Privileged Spec:
* User Spec: 2.0
* ABI:
* Links: https://riscv.org/wp-content/uploads/2016/07/Wed930_riscv_apachemynewt_v1.2.pdf

## Zephyr

* Maintainer(s): Karol Gugala (Antmicro), Peter Gielda (Antmicro), Nathaniel Graff (SiFive)
* Version: 1.13.0
* Status: Support for RV32 QEMU Emulation, Zedboard Pulpino, SiFive HiFive1, MicroSemi M2GL025 Mi-V
* Upstreaming status: Done
* Future work:
* Upstream repository: https://github.com/zephyrproject-rtos/zephyr/
* Privileged Spec: 1.9.1
* User Spec: 2.1
* ABI:
* Links: http://docs.zephyrproject.org/boards/riscv32/index.html

# Operating systems

## Fedora ##

* Maintainer(s): Richard WM Jones, Stefan O’Rear, David Abdurachmanov
* Version: 25
* Status: Packages from @Core group (except dracut and plymouth) built against an old ABI; on hold until the bootstrap can be repeated and automated
* Upstreaming status: Some changes upstreamed
* Future work: Redo bootstrap with gcc-7, upstream all patches
* RISC-V repository:
* Upstream repository:
* Privileged Spec: (depends on kernel used)
* User Spec: 2.0
* ABI: ~ September 2016 (not gcc-7)
* Links: http://fedoraproject.org/wiki/Architectures/RISC-V

## Debian ##

* Maintainer(s): Manuel A. Fernandez Montecelo
* Version: unstable (sid)
* Status: GCC and binutils for RISC-V are available in Unstable
* Upstreaming status: Out of tree
* Future work: -
* RISC-V repository: -
* Upstream repository: -
* Privileged Spec: Only important for the kernel, the userland is not affected
* User Spec: 2.0
* ABI:
* Links:
    * https://wiki.debian.org/RISC-V
    * http://riscv.mit.edu/
    * https://content.riscv.org/wp-content/uploads/2016/07/Wed1115_Working_Towards_a_Debian_RISC-V_Port.pdf
    * https://people.debian.org/~mafm/posts/2017/20170422_debian-gnulinux-port-for-risc-v-64-bit-riscv64/

## openSUSE ##

* Maintainer(s): Andreas Schwab (SUSE)
* Version: Tumbleweed
* Status:
* Upstreaming status: 
* Future work:
* RISC-V repository:
* Upstream repository: https://build.opensuse.org/project/show/openSUSE:Factory:RISCV
* Privileged Spec:
* User Spec: 2.2
* ABI:
* Links: https://en.opensuse.org/openSUSE:RISC-V

## Yocto Project/OpenEmbedded ##

* Maintainer(s): Khem Raj
* Version: master
* Status: Support console images
* Upstreaming status: upstream
* Future work: Graphical packages, PIE, SSP
* RISC-V repository: https://github.com/riscv/meta-riscv
* Upstream repository: http://git.yoctoproject.org/
* Privileged Spec: 1.9.1
* User Spec: 2.0
* ABI:

## Poky ##

* Maintainer(s): Martin Maas (University of California, Berkeley)
* Version: master branch as of Oct 13, 2016.
* Status: Support for many packages, supports riscvemu and spike
* Upstreaming status: Out of tree
* Future work:
* RISC-V repository: https://github.com/riscv/riscv-poky
* Upstream repository: http://git.yoctoproject.org/cgit/cgit.cgi/poky/tree/
* Privileged Spec: 1.9.1
* User Spec: 2.0
* ABI:

## Gentoo ##

* Maintainer(s): Palmer Dabbelt (University of California, Berkeley)
* Version:
* Status:
* Upstreaming status: Out of tree
* Future work:
* RISC-V repository: https://github.com/palmer-dabbelt/riscv-gentoo
* Upstream repository: https://github.com/gentoo/gentoo
* Privileged Spec:
* User Spec: 2.0
* ABI:

## Parabola GNU/Linux-libre ##

* Maintainer(s): Andreas Grapentin (University of Potsdam, HPI)
* Version: rolling
* Status: complete base-devel cross-makepkg chroot
* Upstreaming status: 
* Future work: pacstrap bootable base VM 
* RISC-V repository: https://github.com/oaken-source/parabola-riscv64-bootstrap
* Upstream repository: https://git.parabola.nu/abslibre.git
* Privileged Spec:
* User Spec: 2.0
* ABI: stable
* Links:
    * https://parabola.nu

## OpenWrt ##

* Maintainer(s): Zoltan Herpai 
* Version: snapshots/trunk
* Status: Target and patches sit on top of trunk, builds with glibc. 99% of non-core (openwrt/packages) packages are built and availabe for download.
* Upstreaming status: Out of tree until 4.19 is integrated into trunk
* Future work: musl 1.21 integration
* RISC-V repository: https://git.openwrt.org/?p=openwrt/staging/wigyori.git;a=shortlog;h=refs/heads/kitchensink-201810
* Upstream repository: -
* Privileged Spec: 
* User Spec: 2.0
* ABI:
* Links: http://openwrt.uid0.hu (binary repository)

## Busybox

## Buildroot

* Maintainer(s): Mark Corbin (Embecosm)
* Version: master branch as of Sept 25, 2018
* Status: Basic RISC-V 64-bit support for QEMU virtual target
* Upstreaming status: upstream
* Future work: -
* Upstream repository: https://git.busybox.net/buildroot/
* Privileged Spec: 
* User Spec: 
* ABI:

## FreeBSD

* Maintainer(s): Ruslan Bukin (FreeBSD)
* Version: 11.0
* Status: Base system, no ports yet
* Upstreaming status: RISC-V support in FreeBSD 11.0
* Future work: FreeBSD ports system
* Upstream repository: https://github.com/freebsd/freebsd (Mirror)
* Privileged Spec: 1.10
* User Spec: 2.0
* ABI:
* Links: https://wiki.freebsd.org/riscv

https://riscv.org/wp-content/uploads/2016/01/Tues1445-freebsd-riscv-1.pdf

## NetBSD

* Maintainer(s): Matt Thomas (NetBSD), Reinoud Zandijk (NetBSD)
* Version:
* Status:
* Upstreaming status:
* Future work:
* Upstream repository:
http://cvsweb.netbsd.org/bsdweb.cgi/src/?only_with_tag=MAIN
https://github.com/jsonn/src (Git Mirror)
* Privileged Spec: 1.9
* User Spec: 2.0
* ABI:

# Compilers and runtimes for other languages

## Go

* Maintainer(s): Benjamin Barenblat and Michael Pratt (Google), Stef O'Rear
* Version: HEAD
* Status: bootstrapped and passes tests, still missing cgo-related functionality
* Upstreaming status: likely in 2017
* Future work: cgo and toolchain integration
* RISC-V repository: https://github.com/riscv/riscv-go, https://github.com/sorear/riscv-go
* Upstream repository: https://github.com/golang/go
* Privileged Spec: N/A
* User Spec: 2.2
* ABI: N/A due to no C integration

## OCaml

* Maintainer(s): Nicolás Ojeda Bär
* Version: 4.06.1
* Status:
* Upstreaming status: maybe 2018
* Future work:
* RISC-V repository: https://github.com/nojb/riscv-ocaml
* Upstream repository: https://github.com/ocaml/ocaml
* Privileged Spec:
* User Spec: 2.0
* ABI:

## Jikes RVM (Java Virtual Machine)

* Maintainer(s): Martin Maas (University of California, Berkeley)
* Version:
* Status:
* Upstreaming status:
* Future work:
* RISC-V repository: Not yet public
* Upstream repository: https://github.com/JikesRVM/JikesRVM
* Privileged Spec:
* User Spec: 2.0
* ABI:

## OpenJDK/HotSpot (Java Virtual Machine)

* Maintainer(s): Alexey Baturo, Michael Knyszek, Martin Maas
* contact seanhalle at intensivate dot com to join the porting effort
* Version:
* Status: Interpreter near completion (Oct 1, 2018)
* Upstreaming status:
* Future work: Modify MIPS backend code generator to emit RISC-V instructions
* RISC-V repository: contact Sean Halle at Intensivate to be added
* Upstream repository:
* Privileged Spec:
* User Spec: 2.0
* ABI:

## Free Pascal

* Maintainer(s): Laksen
* RISC-V repository: https://svn.freepascal.org/cgi-bin/viewvc.cgi/branches/laksen/riscv/trunk/
* Upstream repositry: https://svn.freepascal.org/cgi-bin/viewvc.cgi/trunk/

## Nim

* Maintainer(s): Andreas Rumpf and others
* Version: 0.18.1
* Status: Initial support added
* RISC-V repository: same as upstream
* Upstream repository: https://nim-lang.org/

## Forth kernels

### muForth

* Maintainer(s): David Frech
* Version:
* Status:
* Upstreaming status: N/A
* Future work:
* RISC-V repository: N/A
* Upstream repository: https://github.com/nimblemachines/muforth
* Privileged Spec:
* User Spec:
* ABI: N/A

### lbForth

* Maintainer(s): Lars Brinkhoff
* Version:
* Status:
* Upstreaming status: N/A
* Future work:
* RISC-V repository: N/A
* Upstream repository: https://github.com/larsbrinkhoff/lbForth
* Privileged Spec:
* User Spec: 2.0
* ABI: N/A

### Mecrisp-Quintus

* Maintainer(s): Matthias Koch
* Version: 0.4
* Status: Experimental
* Upstream repository: http://mecrisp.sourceforge.net/
* Architecture: RV32IM

## Ada (GNAT)

* Maintainer(s): AdaCore
* Website: http://adacore.com
* Version: GNAT Community 18, GNAT pro 19
* Status: actively maintained, fully open source, with commercial support
* Upstreaming status: upstream
* Upstream repository: https://gcc.gnu.org/viewcvs/gcc/trunk/

## Rust

* Maintainer(s): Rust Project
* Website: https://www.rust-lang.org/
* Version: 1.30.0
* Upstreaming status: upstream
* Upstream repository: https://github.com/rust-lang/rust/

# IDEs

## GNU MCU Eclipse

An open source project that includes a family of Eclipse plug-ins and tools for multi-platform embedded development, based on GNU toolchains; includes support for RISC-V.

* Maintainer(s): Liviu Ionescu
* Status: stable
* Web: https://gnu-mcu-eclipse.github.io
* Repositories: https://github.com/gnu-mcu-eclipse
* Binary distribution: https://github.com/gnu-mcu-eclipse/org.eclipse.epp.packages/releases/

# Help Wanted

* V8
* Node.js
* Dart