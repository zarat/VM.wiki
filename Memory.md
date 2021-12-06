**This does not apply for values exchanged between registers and the stack! Please see the sections registers and stack for more information.**

When exchanging data with memory it will be read/written byte by byte. This is the default behavior. If you want to store `0x01 0x02 0x03` in memory you have to put the 3 values on the stack, put the length on the stack and put the location to store at on top of the stack.

``` Assembly
push 3
push 2
push 1

push 3 ; length
push 1 ; memory location

puts
```

After that the memory at location 1 have 3 bytes and look like


```
00001: 0x01 0x02 0x03
```

So if you want to store an integer which is greater then 255 you would get into trouble.

``` Assembly
push 1984
push 1
push 1
puts
```

The memory would look like

```
00001: 0xc0
```

which is 192 and not 1984. This is because an integer needs 4 bytes in memory and we tried to put it into a space of 1 byte. An integer 1984 would look like

```
00001: 0xc0 0x07 0x00 0x00
```

To store an integer which has 4 bytes you would have to store each byte separately in the correct endian order. 

``` Assembly
push 0x00
push 0x00
push 0x07
push 0xc0
push 4 ; length
push 1 ; location
puts
```

But you dont want this. To overcome this trouble you can define the behavior how data is exchanged by using an interrupt call. See section `Interrupts` for more information.

``` Assembly
int 2 ; interrupt 2 set r/w mode to 4 bytes (Integer).

push 1984
push 1 ; count
push 1 ; location
puts

int 1 ; set r/w mode back to 1 byte (Char)
```