# RISC-V Cores and SoC Overview

This document captures the status of various cores and SoCs that endeavor to implement the RISC-V specification. Note that none of these cores/SoCs have passed the in-development RISC-V compliance suite.

Please add to the list and fix inaccuracies.

# Cores

## Rocket

* Maintainer(s): SiFive, UCB BAR
* License: BSD
* Version:
* Repository URL: https://github.com/freechipsproject/rocket-chip, https://github.com/sifive/freedom
* Privileged Spec: 1.11-draft
* User Spec: 2.3-draft
* Links:

## ORCA

* Maintainer: VectorBlox
* License: 3-clause BSD license
* Version: 
* Repository URL: https://github.com/vectorblox/orca
* User Spec: RV32IM

## PULPino

* Maintainers: ETH Zurich and and Università di Bologna
* License: SOLDERPAD HARDWARE LICENSE version 0.51 (similar to Apache 2.0)
* Version:
* Repository URL: https://github.com/pulp-platform/pulpino
* Links: http://www.pulp-platform.org

## OPenV/mriscv

* Maintainers: OnChipUIS
* License: MIT
* Version:
* Repository URL: https://github.com/onchipuis/mriscv
* Links: https://github.com/onchipuis
* User Spec: RV32I(?)

## VexRiscv

* Maintainers: SpinalHDL
* License: MIT
* Version:
* Repository URL: https://github.com/SpinalHDL/VexRiscv
* Links: https://github.com/SpinalHDL/VexRiscv
* User Spec: RV32I[M]

## Roa Logic RV12

* Maintainer(s): Roa Logic
* License: [Non-Commercial License](https://roalogic.com/wp-content/licenses/Non-Commercial_License_Agreement.html)
* Version:
* Repository URL: https://github.com/roalogic/RV12
* Privileged Spec: 1.9.1
* User Spec: 2.1
* Links: https://roalogic.com

## SCR1

* Maintainer(s): Syntacore
* License: [Solderpad Hardware License, Version 0.51](http://solderpad.org/licenses/SHL-0.51/)
* Version:
* Repository URL: https://github.com/syntacore/scr1
* SDK URL: https://github.com/syntacore/scr1-sdk
* Privileged Spec: 1.10
* User Spec: 2.2, RV32I/E[MC]
* Links: http://syntacore.com

## Hummingbird E200

* Maintainer(s): Bob Hu
* License: [Apache License 2.0](http://www.apache.org/licenses/)
* Version:
* Repository URL: https://github.com/SI-RISCV/e200_opensource
* SDK URL: https://github.com/SI-RISCV/e200_opensource/tree/master/sirv-e-sdk
* Privileged Spec: 1.10
* User Spec: 2.2, RV32IMAC
* Links: 

## Shakti

* Maintainer (s): IIT Madras
* License: BSD
* Version: 1.0
* Repository URL: https://bitbucket.org/casl/shakti_public, https://bitbucket.org/casl/c-class
* Privileged Spec: 1.10
* User Spec: 2.2, RV64IMAFD
* Links: 

# SoCs

## Rocket Chip

* Maintainer(s): SiFive, UCB BAR
* License: BSD
* Version:
* Repository URL: https://github.com/freechipsproject/rocket-chip
* Core: Rocket
* Interconnects:
* Blocks: 
* Links:

## LowRISC

* Maintainer(s): LowRISC CIC
* License: BSD
* Version:
* Repository URL: https://github.com/lowRISC/lowrisc-chip
* Core: RV32IM
* Interconnects:
* Blocks: 
* Links:

## Briey

* Maintainer(s): SpinalHDL
* License: MIT License
* Version:
* Repository URL: https://github.com/SpinalHDL/VexRiscv#briey-soc
* Core: VexRiscv
* Interconnects: AXI4 / APB3
* Blocks: 
* Links:
## Riscy
* Maintainer(s): AleksandarKostovic
* License: none
* Version:
* Repository URL: https://github.com/AleksandarKostovic/Riscy-SoC
* Core: RV64I
* Interconnects: 
* Blocks: 
* Links:

# Chips

Include a chip if it has been fabricated and is either available for sale, available for preorder, or running production workloads internally, and if it has at least one RISC-V hard core (no FPGAs, but non-"SoC" products 
 with controller cores are allowed).

## FE310-G000

* Vendor: SiFive
* Core: E31
* ISA: RV32IMAC
* Availability: public since 2016Q4
* Used for: HiFive1 Arduino board
* Links: https://static.dev.sifive.com/FE310-G000.pdf

## Freedom U540

* Vendor: SiFive
* CORE: U54 (4 cores), E51 (1 management core) 
* ISA: RV64GC (application cores), RV64IMAC (management core)
* Used for: HiFive Unleashed development board
* Availability: announced 2018Q1, available for preorder
* Links: https://www.sifive.com/products/hifive-unleashed/

## GAP8

* Vendor: GreenWaves Technologies
* Core: PULP / 1 + 8 RI5CY
* ISA: RV32IMC (+ Priviledged and custom ISA extensions)
* Availability: public since 2018Q1
* Used for: GAPuino development board
* Links: https://greenwaves-technologies.com/en/gap8-product/

# Emulators and Simulators

# TODO: Flesh out these entries

* Sodor: https://github.com/ucb-bar/riscv-sodor
* BOOM: https://github.com/ucb-bar/riscv-boom
* Shakti: https://bitbucket.org/casl/shakti_public
* YARVI: https://github.com/tommythorn/yarvi
* Pulpino: https://github.com/pulp-platform/pulpino
* Imperas: Fast Processor Models: http://www.imperas.com/riscv
* PicoRV32: https://github.com/cliffordwolf/picorv32
* GRVI: Gray Reasearch, LLC: http://fpga.org/grvi-phalanx/
* OVPsim: Open Virtual Platforms: http://www.ovpworld.org/riscv
* Spike
* QEMU: QEMU with RISC-V (RV64G, RV32G) Emulation Support : https://github.com/riscv/riscv-qemu
* RISCVEMU: FAST RISC-V full-system emulator: https://bellard.org/riscvemu
* Gem5
* Renode: https://renode.io
