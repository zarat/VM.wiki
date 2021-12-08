Remember: The syntax follows the Intel rules where you write the destination first followed by the src or an immidiate value. `instruction destination source`

| Command | Description | Status |
| ------- | ----------- | ------ |
| MOV | move a value or a register into another register. The src register will be deleted. |
| PUSH | push a register on top of the stack. The register will be set to 0. |
| LDR | load a register onto the stack. The value will remain in the register. |
| POP | pop a value off the stack into a register. The value will no longer be on top of the stack. |
| STR | load the top of the stack into a register. The value will remain on top of the stack. | 
| ADD | add src register or value to dst register. This instruction is affected by `arithmetic mode`. | 
| SUB | subtract src register or value from dst register. This instruction is affected by `arithmetic mode`. | 
| MUL | multiply dst register times src register or a value. This instruction is affected by `arithmetic mode`. | 
| DIV | divide dst register by src register or a value. This instruction is affected by `arithmetic mode`. | 
| MOD | get the modulo of dst register divided by the src register into dst register. | 
| EQ | check if the top two values on the stack are equal. If so, the zeroflag will be set to `true`. Both values will get popped off the stack. | 
| LT| check if the value on top of the stack is lower than the value below. If so, the zeroflag will be set to `true`. Both values will get popped off the stack. | 
| GT | check if the value on top of the stack is greater than the value below. If so, the zeroflag will be set to `true`. Both values will get popped off the stack. | 
| LEQ | check if the value on top of the stack is lower or equal than the value below. If so, the zeroflag will be set to `true`. Both values will get popped off the stack. | 
| GEQ | check if the value on top of the stack is greater or equal than the value below. If so, the zeroflag will be set to `true`. Both values will get popped off the stack. | 
| JMP | jump to a label. No return address will get stored.| 
| JZ | jump to a label if the `zeroflag` is set to `true`. No return address will get stored and the `zeroflag` reset to `false`.| 
| JNZ | jump to a label if the `zeroflag` is set to `false`. No return address will get stored and the `zeroflag` reset to `false`.| 
| RET | jump to the last storet return address.| 
| PUTS | store the stack into memory. Data (in reverse order), length and location has to be on top of the stack. The top of the stack will be on position 0 in memory.| Testing |
| GETS | get data from memory onto the stack. The location has to be on the stack. The first position of the data will be on top of the stack.| Testing | 
| LDM | load a value from memory onto the stack. location and position has to be on the stack. The value will remain in memory. By default memory is read byte by byte. If you want to read an integer (4 bytes at once) you have to set rwmode to `RW_INT`. See the section interrupts and memory for more information on read memory data. | Testing |
| STM | load the value on top of the stack into memory. value, location and position has to be on the stack. The value will remain on top of the stack. By default memory is written byte by byte. If you want to write an integer (4 bytes at once) you have to set rwmode to `RW_INT`. See the section interrupts or memory for more information on write memory data.| Testing |
| LDMR | load a range of values from memory onto the stack. location and position has to be on the stack.| Testing |
| STMR | store a range of values from the stack into memory. location, start and end has to be on the stack.| Testing |
| PRINT | print the value on top of the stack to screen as integer. The value will get dropped.| 
| PRINTC | print the value on top of the stack to screen as character. The value will get dropped.| 
| READ | read a line from stdin into memory. The memory location has to be on top of the stack. A `0x00` will be appended to mark the end. | 
| WRITE | write a memory location to screen as string. The memory location has to be on top of the stack.| 
| READC | read a character from stdin| 
| CMP | compare 2 memory locations, Both locations has to be on top of the stack.| Testing |
| PRC | execute a system command and store the result in memory.| Testing |
| SI | store the current stack index into a register.| 
| INC | increment a register. This instruction is affected by `arithmetic mode`. | 
| DEC | decrement a register. This instruction is affected by `arithmetic mode`. | 
| CALL | call a label. The return address will get stored for the next call to return.| 
| INT | interrupt call. See the menu interrupts for more information. | Testing |