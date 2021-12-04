Currently a total of 14 registers, AX - DX and R1 - R10 are available. The syntax follows the Intel rules where you write the destination first followed by the src or an immidiate value. `instr dst src`

```Assembly
instruction  
 |  destination register 
 |    |    source register or value
 |    |    |
 |    |    |
mov  ax   bx
mov  cx   3
```
The commands `eq`, `lt`, `gt`, `leq`, `geq` checks if the value on top of the stack is .. than the value at index 1. 

```Assembly
push 1
push 2    ; top of the stack
gt        ; 2 > 1 -> true
jz label  ; 'gt' resolve to true so jz will fire
```

More information is coming soon.