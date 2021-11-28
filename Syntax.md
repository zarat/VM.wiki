The syntax follows the Intel rules where you write the destination first followed by the src or an immidiate value. `instr dst src`

```Assembly
instruction  
 |  destination  
 |    |    source
 |    |    |
 |    |    |
mov  ax   bx
mov  cx   3
```
The commands `eq`, `lt`, `gt`, `leq`, `geq` checks if the value at top of the stack is .. than the value at index 1. 

```Assembly
push 1
push 2 ; top of the stack
gt     ; true

push 1
push 2 ; top of the stack
geq    ; true
```