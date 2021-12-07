Currently there is a total of 14 registers. AX - DX and R1 - R10. Each register has a size of 32 bit (4 bytes) but **by default, registers and values on the stack get interpreted as Char (1 byte)** even tough they are 4 bytes. 

This is important because a byte can hold 255 different values which is enough for characters but if you want to use larger numbers or even floating point values (4 byte) for calculations you have to set the desired `arithmetic mode` using an interrupt call.

### Arithmetic

By modifying the `arithmetic mode` you can interpret registers and values on the stack as Char (1 byte), Integer (4 bytes) or Float (4 bytes). You just have to call the desired interrupt call listed below.

```
int 9   ; ARITH_CHAR <-- default
int 10  ; ARITH_INT
int 11  ; ARITH_FLOAT
```

The arithmetic mode affects arithmetic instructions `add`, `sub`, `mul`, `div`.

See section `Interrupts` for more information.

If you want store Integer or Float values in memory it is very important to read the secion about `Memory` and how to set the mode data is exchanged!