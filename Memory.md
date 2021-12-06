**This does not apply for values exchanged between registers and the stack! Please see the sections registers and stack for more information.**

When exchanging data with memory it will be read/written as Char (1 byte). This is the default behavior. If you want to store 1, 2 and 3 in memory it will store 3 bytes. After that the memory would look like

```
00001: 0x01 0x02 0x03
```

If you want to store a number in memory which is greater then 255 you would get into trouble. For e.g using 1984 - when you store it as Char the memory would look like

```
00001: 0xc0
```

which is 192 and not 1984. 3 bytes got lost. This is because we tried to store an Integer (4 bytes) into a range of a Char (1 byte). An Integer 1984 would look like

```
00001: 0xc0 0x07 0x00 0x00
```

To store an integer which has 4 bytes you would have to store each byte separately in the correct endian order but we dont want that, right? To overcome this trouble you can define the behavior how data is exchanged by using an interrupt call. 

```
1   Char
2   Integer/Float
```

See section `Interrupts` for more information.

``` Assembly
int 2 ; interrupt 2 set r/w mode to 4 bytes (Integer).

push 1984
push 1 ; count
push 1 ; location
puts

int 1 ; set r/w mode back to 1 byte (Char)
```