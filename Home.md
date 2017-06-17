Welcome to the compiler-project wiki!

1. Clone the repository
2. Compile the repository
```bash
$ mkdir build && cd build
$ cmake -DCMAKE_BUILD_TYPE=Release -DLLVM_ENABLE_ASSERTIONS=On -DLLVM_TARGETS_TO_BUILD=X86 ..
$ taskset -c 0-11 make -j24 llc
```