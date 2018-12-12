# OpenRisc or1200 
[or1200 implementation](https://github.com/openrisc/or1200)
### Setup 
Use verilator to convert verilog into c/c++ codes
Modify or1200 configuration and write a glue code to run or1200 top module (including  CPU and cache) for multiple cycles.
### Testing cache-based side channel using load instruction
* For example, `lw rb, offset(ra)`.
* Symbolize offset, ra, rb, and an initial cache tag array. Specifically, I marked offset as secret, register ra and rb as others, and how many cache tags per cache set at the end of execution differ from that at initial state as observable run symbolic execution.
### 
* For memory block A and B, they have same cache states 
1. when A and B are neighbors (i.e., int(A/(4*32)) == int(B/(4*32))) due to data burst. (e.g., LWZ instruction will continuously read 4 words instead of 1 word from memory into the cache)
2. when A and B are mapped into the same set (i.e. the same line when using direct cache) 
* Otherwise, they differ from each other.

### Symbolic Execution
#### run with S2E: 
* Complete in around 5 hours but generated more than 30000 path states where each represents one value of offset. (S2e will concretize the variable if it represents an address.)

#### run with klee 
##### Optimizations 
1. Klee's memory model does not scale well with a large-sized class. Write a script to automatically reduce object size in order to avoid the unnecessary cost in solving big constraints. (e.g., class A{ B b; C c} is rewritten as class A{B * b; C* c;}) 
2. Parallel computing. Exploring more than one path states at the same time.

##### Performance

|Optimizations|Time|Memory|
|---- | ----- | ---------- | 
|--|more tan 3 days| around 60 GB|
|Optimization 1+ BFS|10 hours| 1GB|
|Optimization 1 + Optimization 2 (8task)|1 hours||

* Without Optimizations: solving slow and cannot get one state completed even after running it for 3 days. Use more than 60GB memory
* With Optimization 1 + single task (BFS): complete one state in 8 hours with less than 1G memory. Complete all paths in around 12 hours.
* With Optimization 1 + Optimization 2 (8 tasks): complete all states (84+28+7+7+6+1+6+4= 143) in 1 hours

### Issues
* Openrisc or1200 implementation only supports direct cache. 
* Speculative execution is not fully supported.
Thus, I switched to RISCV-V's rocket chip, which provides support different cache architectures and complete speculative execution.

# RISC-V (Rocket Chip)
### Setup the RISC-V environment and emulate execution of a customized program
### Study the Rocket Chip Implementation
[rocket chip implementation](https://github.com/freechipsproject/rocket-chip)
### Symbolic execution
#### Current progress
* Run emulator by manually replace concrete value with symbolic value for a specific instruction. 
* Using S2E to verify D-Cache based side channel and I-cache based side channel with a 1-bit secret.

#### Issues
* S2E cannot generate meaningful expression as it concretizes too much when encountering symbolic address
* Managed to use klee for symbolic execution but the performance is bad, as the emulator use large memory and threads, which is not well supported by klee. Thus, I am working on modifying the emulator (do not need to modify chip implementation) for a more friendly symbolic execution.


