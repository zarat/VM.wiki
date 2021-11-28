The syntax follows the Intel rules where you write the destination first followed by the src or an immidiate value. `instr dst src`

The command `mov ax bx` would mov the value in bx into ax.

The command `add ax bx` would add ax and bx and stores the result in ax.

The commands `eq`, `lt`, `gt`, `leq`, `geq` checks if the value at top of the stack is .. than the value at index 1. 

<code>
push 1
push 2 <-- top of the stack
gt <-- true

push 1
push 2 <-- top of the stack
geq <-- true
</code>