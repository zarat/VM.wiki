Currently there is a total of 14 registers. AX - DX and R1 - R10. Each register has a size of 32 bit (4 bytes). By default, registers, the stack and immediate values as interpreted as Char (1 byte). A byte can hold 255 different values which is enough for characters but if you want to use Integer or Float values (4 byte) you have to set the desired `arithmetic mode` using an interrupt call. 

```
9   Char
10  Integer
11  Float
```

See section `Interrupts` for more information.

If you want store integer values greater than 1 byte (255) or float values in memory it is very important to read the secion about memory and how to set the mode data is exchanged!