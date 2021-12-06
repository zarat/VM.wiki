Currently there is a total of 14 registers. AX - DX and R1 - R10. Each register has a size of 32 bit (4 bytes) but you can define the behavior of how arithmetic operations read your data. By default, registers, the stack and immediate values as interpreted as Char (1 byte).


If you want store integer values greater than 1 byte (255) or float values in memory it is very important to read the secion about memory and how to set the mode data is exchanged!