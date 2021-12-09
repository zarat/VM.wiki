Currently there are 14 registers each with a size of 4 bytes and a stack with also 4 bytes for each element.

![](https://github.com/zarat/vm/blob/main/wikiimages/cpu.png?raw=true)

```Assembly
mov ax 1984
```

The registers would look like

```
AX:     00000000.00000000.00000111.11000000 0x000007c0 1984
BX:     00000000.00000000.00000000.00000000 0x00000000 0
CX:     00000000.00000000.00000000.00000000 0x00000000 0
DX:     00000000.00000000.00000000.00000000 0x00000000 0

R1:     00000000.00000000.00000000.00000000 0x00000000 0
R2:     00000000.00000000.00000000.00000000 0x00000000 0
R3:     00000000.00000000.00000000.00000000 0x00000000 0
R4:     00000000.00000000.00000000.00000000 0x00000000 0
R5:     00000000.00000000.00000000.00000000 0x00000000 0

R6:     00000000.00000000.00000000.00000000 0x00000000 0
R7:     00000000.00000000.00000000.00000000 0x00000000 0
R8:     00000000.00000000.00000000.00000000 0x00000000 0
R9:     00000000.00000000.00000000.00000000 0x00000000 0
R10:    00000000.00000000.00000000.00000000 0x00000000 0
```

But be aware:

**When doing calculations, by default values are interpreted as Char (1 byte)**

```Assembly
mov ax 1984
add ax 1984
```

would lead to wrong results.

```
AX:     00000000.00000000.00000111.10000101 0x00000785 1925
BX:     00000000.00000000.00000000.00000000 0x00000000 0
CX:     00000000.00000000.00000000.00000000 0x00000000 0
DX:     00000000.00000000.00000000.00000000 0x00000000 0

R1:     00000000.00000000.00000000.00000000 0x00000000 0
R2:     00000000.00000000.00000000.00000000 0x00000000 0
R3:     00000000.00000000.00000000.00000000 0x00000000 0
R4:     00000000.00000000.00000000.00000000 0x00000000 0
R5:     00000000.00000000.00000000.00000000 0x00000000 0

R6:     00000000.00000000.00000000.00000000 0x00000000 0
R7:     00000000.00000000.00000000.00000000 0x00000000 0
R8:     00000000.00000000.00000000.00000000 0x00000000 0
R9:     00000000.00000000.00000000.00000000 0x00000000 0
R10:    00000000.00000000.00000000.00000000 0x00000000 0
```

#### Arithmetic

A byte usually consists of 8 bits which means it han hold values up to `255`. This is not very much and because we also want to use negative numbers we can only use 7 bits of the byte because the last bit determines if it is signed or not. A 0 at the sign bit will indicate a positive, a 1 indicates a negative value. 

![](https://github.com/zarat/vm/blob/main/wikiimages/int_hex_bin.png?raw=true)

**By default registers and data on the stack are interpreted as Char (1 byte)** even tough they are Integer (4 bytes)! When you want to print numbers greater than 127 or lower than -127 you will get into trouble.

```Assembly
push 128
push 'd'
print

; result: -128
```

Also when you do calculations it wont work as expected.

```Assembly
mov ax 127
mov bx 127

mov cx ax
add cx bx

ldr cx
push 'd'
print

; result: -2
```

In C and other programming languages numbers are stored in multiple bytes to increase the range of possible values. In 32 bit (4 bytes) we can store values from `-2147483647` up to `2147483647` or from `0` up to `4294967295`. 

But we want to use larger numbers and also floating point values don't we? We can do so by defining the desired `arithmetic mode`. The arithmetic mode determines if values are interpreted as Char (1 byte), Integer (4 bytes) or Float (4 bytes) and affects  arithmetic instructions `add`, `sub`, `mul`, `div`. 

![](https://github.com/zarat/vm/blob/main/wikiimages/arith.png?raw=true)

Available modes are:

```
int 9   ; ARITH_CHAR <-- default
int 10  ; ARITH_INT
int 11  ; ARITH_FLOAT
```

Some examples

```Assembly
; Using arithmetic modes
; arithmetic mode affects add sub mul div instructions

call chartest
call inttest
call floattest

jmp end

chartest:    
    int 9 ; ARITH_CHAR
    ; mov is not affected by arith mode
    mov r7 31415
    mov r8 10000
    mov r9 0
    ; add is affected, 3.1415 which dows not fit into a single byte
    add r9 r7
    div r9 r8
    ; print
    ldr r9 push 'c' print push 10 printc
    ret

inttest:
    int 10 ; ARITH_INT
    mov r7 31415
    mov r8 10000
    mov r9 0
    ; div is affected, 3.14 dows fit into 4 bytes but is stored in a different way then integers
    ; so we end up with just the integer value before the decimal point
    add r9 r7
    div r9 r8 
    ; print
    ldr r9 push 'd' print push 10 printc
    ret

floattest:
    int 11 ; ARITH_FLOAT 
    mov r7 31415
    mov r8 10000
    mov r9 0
    add r9 r7
    div r9 r8
    ; print
    ldr r9 push 'f' print
    ret
 
end:
```

After chartest the registers look like

```
REGISTERS # # # # # # # # # # # # # # # # # # # # # # # # #
AX: 0x00000000, BX: 0x00000000  CX: 0x00000000, DX: 0x00000000
R1: 0x0000, R2: 0x0000, R3: 0x0000, R4: 0x0000, R5: 0x0000, R6: 0x0000

R7:     00000000.00000000.01111010.10110111 7ab7 31415
R8:     00000000.00000000.00100111.00010000 2710 10000
R9:     00000000.00000000.00000000.11111100 00fc 252 <-- completely wrong result
R10:    00000000.00000000.00000000.00000000 0000 0
z:0
# # # # # # # # # # # # # # # # # # # # # # # # # # # # # #
```

After inttest the memory look like

```
REGISTERS # # # # # # # # # # # # # # # # # # # # # # # # #
AX: 0x00000000, BX: 0x00000000  CX: 0x00000000, DX: 0x00000000
R1: 0x0000, R2: 0x0000, R3: 0x0000, R4: 0x0000, R5: 0x0000, R6: 0x0000

R7:     00000000.00000000.01111010.10110111 7ab7 31415
R8:     00000000.00000000.00100111.00010000 2710 10000
R9:     00000000.00000000.00000000.00000011 0003 3 <-- only integer value is left, no decimals
R10:    00000000.00000000.00000000.00000000 0000 0
z:0
# # # # # # # # # # # # # # # # # # # # # # # # # # # # # #
```

and after floattest the memory look like

```
REGISTERS # # # # # # # # # # # # # # # # # # # # # # # # #
AX: 0x00000000, BX: 0x00000000  CX: 0x00000000, DX: 0x00000000
R1: 0x0000, R2: 0x0000, R3: 0x0000, R4: 0x0000, R5: 0x0000, R6: 0x0000

R7:     00000000.00000000.01111010.10110111 7ab7 31415
R8:     00000000.00000000.00100111.00010000 2710 10000
R9:     00000001.00110101.00001110.01010110 40490e56 1078529622 <-- correct float representation of 3.1415 = 0x40490e56
R10:    00000000.00000000.00000000.00000000 0000 0
z:0
# # # # # # # # # # # # # # # # # # # # # # # # # # # # # #
```