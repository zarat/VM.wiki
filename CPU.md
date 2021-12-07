Currently there are 14 registers each with a size of 4 bytes and a stack with also 4 bytes for each index.

![](https://github.com/zarat/vm/blob/main/wikiimages/cpu.png?raw=true)

**By default when you do arithmetic operations registers are interpreted as Char (1 byte)** even tough they are 4 bytes! So when you store `255` into a register you will get a wrong result when you add `255` because `510` does not fit into a single byte.

## Registers 

This is important because a byte can hold 255 different values which is enough for characters but if you want to use larger numbers or even floating point values (4 byte) for calculations you have to set the desired `arithmetic mode` using one of the interrupt calls listed below.

```
int 9   ; ARITH_CHAR <-- default
int 10  ; ARITH_INT
int 11  ; ARITH_FLOAT
```

![](https://github.com/zarat/vm/blob/main/wikiimages/arith.png?raw=true)

The arithmetic mode affects arithmetic instructions `add`, `sub`, `mul`, `div`.

## Stack

Each value on the stack has a size of 32 bit (4 byte) but **by default a value on the stack is interpreted as Char (1 byte).** even tough it has 4 bytes. A single byte can hold 255 different values which is enough for characters but if you want to use Integer or Float values (4 byte) you have to set the desired arithmetic mode using an interrupt call.

```
int 9   ; ARITH_CHAR <-- default
int 10  ; ARITH_INT
int 11  ; ARITH_FLOAT
```