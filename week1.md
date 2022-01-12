# NOT
```
CHIP Not{
    IN in;
    OUT out;

    PARTS:
    // Put your code here:
    Nand(a=in,b=in,out=out);
}
```
![](https://cdn.discordapp.com/attachments/805082705393614858/930813846241837086/unknown.png)
# And
```
CHIP And{
    IN a,b;
    OUT out;

    PARTS:
    // Put your code here:
    Nand (a=a,b=b,out=ab);
    Not(in=ab,out=out);

}
```
![](https://cdn.discordapp.com/attachments/805082705393614858/930815915774332958/unknown.png)
# Or
```
CHIP Or{
    IN a,b;
    OUT out;

    PARTS:
    // Put your code here:
    Not(in=a,out=na);
    Not(in=b,out=nb);
    Nand(a=na,b=nb,out=out);
}
```
![](https://cdn.discordapp.com/attachments/805082705393614858/930818478351450142/unknown.png)
# Xor
```
CHIP Xor{
    IN a,b;
    OUT out;
    
    PARTS:
    //Put your code here:
    Not(in=a, out=na);
    Not(in=b, out=nb);
    And(a=a, b=nb ,out=c);
    And(a=na, b=b, out=d);
    Or(a=c, b=d, out=out); 
}
```
![](https://cdn.discordapp.com/attachments/805082705393614858/930827219977265224/unknown.png)
# Mux
```
CHIP Mux {
    IN a, b, sel;
    OUT out;

    PARTS:
    // Put your code here:
    Not(in=sel, out=nsel);
    And(a=a,b=nsel,out=c);
    And(a=b,b=sel,out=d);
    Or(a=c,b=d,out=out);
}
```
![](https://cdn.discordapp.com/attachments/805082705393614858/930828394894073856/unknown.png)
# DMux
```
CHIP DMux {
    IN in, sel;
    OUT a, b;

    PARTS:
    // Put your code here:
    Not(in=sel,out=nsel);
    And(a=in, b=nsel, out=a);
    And(a=in, b=sel, out=b);
}
```
![](https://cdn.discordapp.com/attachments/805082705393614858/930829860560052284/unknown.png)