Remember: The syntax follows the Intel rules where you write the destination first followed by the src or an immidiate value. `instruction destination source`

| Command | Description | Status |
| ------- | ----------- | ------ |
| MOV | move an immediate value or a register into another register. The src register will be deleted. |
| PUSH | push a register on top of the stack. The register will be set to 0. |
| POP | pop a value off the stack into a register. The value will no longer be on top of the stack. |
| LDR | load a register onto the stack. The value will remain in the register. | 
| STR | load the top of the stack into a register. The value will remain on top of the stack. | 
| LDM | load a value from memory onto the stack. location and position has to be on the stack. The value will remain in memory. |
| STM | load the value on top of the stack into memory. value, location and position has to be on the stack. The value will remain on top of the stack. | 
| LDMR | load a range of values from memory onto the stack. location and position has to be on the stack.| Testing |
| STMR | store a range of values from the stack into memory. location, start and end has to be on the stack.| Testing |
| ADD | add a register or value to source register. (src - dest)| 
| SUB | subtract a register or value from src register. (src - dest)| 
| MUL | multiply a register or a value times source register. (src - dest)| 
| DIV | divide a register or a value from src register. (src - dest)| 
| MOD | get the modulo of the source register using another register or a value. (src - dest)| 
| EQ | check if the top two values on the stack are equal. The 2 values will get dropped.| 
| LT| check if the value on top of the stack is lower than the value at stack index -1. The 2 values will get dropped.| 
| GT | check if the value on top of the stack is greater than the value at stack index -1. The 2 values will get dropped.| 
| LEQ | check if the value on top of the stack is lower or equal than the value at stack index -1. The 2 values will get dropped.| 
| GEQ | check if the value on top of the stack is greater or equal than the value at stack index -1. The 2 values will get dropped.| 
| JMP | jump to a label. No return address will get stored.| 
| JZ | jump to a label if the zeroflag is set to true. No return address will get stored and the zeroflag reset to false.| 
| JNZ | jump to a label if the zeroflag is set to false. No return address will get stored and the zeroflag reset to false.| 
| RET | jump to the last storet return address.| 
| PRINT | print the value on top of the stack to screen as integer. The value will get dropped.| 
| PRINTC | print the value on top of the stack to screen as character. The value will get dropped.| 
| READ | read a line from stdin into memory. The memory location has to be on top of the stack. A `0x00` will be appended to mark the end. | 
| WRITE | write a memory location to screen as string. The memory location has to be on top of the stack.| 
| PUTS | store the stack into memory. Data (in reverse order), length and location has to be on top of the stack. The top of the stack will be on position 1 in memory.| 
| GETS | get data from memory onto the stack. The location has to be on the stack. The first position of the data will be on top of the stack.| 
| READC | read a character from stdin| 
| CMP | compare 2 memory locations, Both locations has to be on top of the stack.| Testing |
| PRC | execute a system command and store the result in memory.| Testing |
| SI | store the current stack index into a register.| 
| INC | increment a register.| 
| DEC | decrement a register.| 
| CALL | call a label. The return address will get stored for the next call to return.| 
| INT | interrupt call| Testing |