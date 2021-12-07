Each register has a size of 32 bit (4 bytes).

Currently there is a total of 14 registers. AX - DX and R1 - R10. 

By default, registers, the stack and immediate values as interpreted as Char (1 byte).  

### Arithmetic
A byte can hold 255 different values which is enough for characters but if you want to use Integer or Float values (4 byte) for calculations you have to set the desired `arithmetic mode` using an interrupt call. The arithmetic mode affects arithmetic instructions `add`, `sub`, `mul`, `div`.

```
9   Char
10  Integer
11  Float
```

See section `Interrupts` for more information.

If you want store Integer or Float values in memory it is very important to read the secion about `Memory` and how to set the mode data is exchanged!