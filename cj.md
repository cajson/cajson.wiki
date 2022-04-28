# Cajson Compiler

Our Cajson compiler cj will compile *.cj into *.ll file for LLVM, and use the LLVM backend to compile *.ll into execution file.   

## cj

```
$ cj sample.cj
$ llvm-as < sample.ll | llc               // will output  execution file ./sample
```

## reference

* https://llvm.org/docs/
    * https://llvm.org/docs/GarbageCollection.html
* https://stackoverflow.com/questions/9148890/how-to-make-clang-compile-to-llvm-ir
* https://www.baeldung.com/jvm-epsilon-gc-garbage-collector

