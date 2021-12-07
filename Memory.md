When exchanging data with memory it will be interpreted as single bytes. This is the default behavior. 

If you want to store larger numbers or even floating point values (4 byte) you have to set the desired `read/write` mode using an interrupt call.

```
int 1 ; RW_CHAR
int 2 ; RW_INT / RW_FLOAT
```

See section `Interrupts` for more information.

![](https://github.com/zarat/vm/blob/main/wikiimages/rw.png?raw=true)