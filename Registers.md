Currently there is a total of 14 registers. AX - DX and R1 - R10. Each register has a size of 32 bit (4 bytes). If you want to store values in memory it is important to know that an integer number will take 4 bytes of memory! By default when you store a value in memory you store only 1 byte which an integer greater than 255 will not fit in. You can only store a value up to 255 into 1 byte. 

```
00000000 11111111
0        255
```

So to store a single integer value (e.g 1984) you have to store it as 4 bytes.

```
00000000 00000000 00000111 11000000
0        0        7        192
```

Otherwise we will end up with only the last byte which is 192.

If you want store integer values greater than 1 byte (255) it is very important to read the secion about memory and how to set the mode data is exchanged!