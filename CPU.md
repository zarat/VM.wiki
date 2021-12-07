Currently there are 14 registers each with a size of 4 bytes and a stack with also 4 bytes for each index.

![](https://github.com/zarat/vm/blob/main/wikiimages/cpu.png?raw=true)

## Arithmetic mode

**By default when you do arithmetic operations registers are interpreted as Char (1 byte)** even tough they are 4 bytes! So when you store `1984` into a register you will get a wrong result when you do calculations because `1984` does not fit into a single byte. Using the `arithmetic mode` you can define how registers are interpreted. If you want to use larger numbers or even floating point values (4 byte) for calculations you have to set the desired `arithmetic mode`. The arithmetic mode affects only arithmetic instructions `add`, `sub`, `mul`, `div`.

![](https://github.com/zarat/vm/blob/main/wikiimages/arith.png?raw=true)

The available modes are:

```
int 9   ; ARITH_CHAR <-- default
int 10  ; ARITH_INT
int 11  ; ARITH_FLOAT
```

## Memory mode

When exchanging data with memory it will be interpreted as single bytes. This is the default behavior. If you want to store larger numbers or even floating point values (4 byte) you have to set the desired `read/write` mode using an interrupt call.

```
int 1 ; RW_CHAR
int 2 ; RW_INT / RW_FLOAT
```

![](https://github.com/zarat/vm/blob/main/wikiimages/rw.png?raw=true)