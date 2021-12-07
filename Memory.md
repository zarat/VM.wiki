When exchanging data with memory it will be interpreted as single bytes. This is the default behavior. If you want to store larger numbers or even floating point values (4 byte) you have to set the desired `read/write` mode using an interrupt call.

```
int 1 ; RW_CHAR
int 2 ; RW_INT / RW_FLOAT
```

![](https://github.com/zarat/vm/blob/main/wikiimages/rw.png?raw=true)

```Assembly
; Using memory r/w modes
; this mode affects how data is stored in memory

call chartest
call inttest
call floattest

jmp end

chartest:    
    ; store 65 as char into memory location 1
    int 1 ; RW_CHAR
    push 65
    push 1
    push 1
    puts    
    ; get it from memory back onto the stack
    push 1
    gets  
    ret

inttest:    
    ; store 65 as integer into memory location 1
    int 10 ; ARITH_INT
    int 2 ; RW_INT
    push 65
    push 1
    push 2
    puts    
    ; get it from memory back onto the stack
    push 2
    gets   
    ret
    
floattest:    
    ; store 65 as float into memory location 1
    int 11 ; ARITH_FLOAT
    int 2 ; RW_INT
    mov ax 65
    mov bx 1
    div ax bx
    ldr ax
    push 1
    push 3
    puts    
    ; get it from memory back onto the stack
    push 3
    gets    
    ret

end:
```

The memory would look like

```
MEMORY DUMP # # # # # # # # # # # # # # # # # # # # # # # #
[ 1 ] 0x41 <- char 41
[ 2 ] 0x41 0x00 0x00 0x00 <- integer 41
[ 3 ] 0x00 0x00 0x82 0x42 <- float 41.0
Virtual addresses: 3, Stored data: 9 (bytes)
# # # # # # # # # # # # # # # # # # # # # # # # # # # # # #
```