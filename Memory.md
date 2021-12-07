When exchanging data with memory it will be interpreted as single bytes. This is the default behavior. 

If you want to store larger numbers or even floating point values (4 byte) you have to set the desired `read/write` mode using an interrupt call.

```
1   Char
2   Integer/Float
```

See section `Interrupts` for more information.