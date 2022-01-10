# 第九周作業
## Memory
```md
CHIP Memory {
    IN in[16], load, address[15];
    OUT out[16];

    PARTS:
    // Put your code here:
    //0x6000=11000000000(in binary/16bits) for Keyboard
    //0x4000-0x5FFF=>10000000000-101111111111111(in binary/16bits) for screen memory
    //由上方規則可發現若address[14]=1且address[13]=1，則此address並非RAM16K及Screen的address
    //若address[14]=1，address[13]=0，則此為銀幕的address
    //而若address[14]=0，且address[13]=1，則此為RAM16K的位置

    Not(in=address[14],out=isram);
    And(a=isram,b=load,out=raml);

    Or(a=isram,b=address[13],out=isscr1);
    Not(in=isscr1,out=isscr2);
    And(a=isscr2,b=load,out=scrl);

    RAM16K(in=in,load=raml,address=address[0..13],out=rout);
    Screen(in=in,load=scrl,address=address[0..12],out=sout);
    Keyboard(out=kout);

    Mux16(a=sout,b=kout,sel=address[13],out=precho);
    Mux16(a=rout,b=precho,sel=address[14],out=out);
}
```
## Computer
```md
CHIP Computer {

    IN reset;

    PARTS:
    // Put your code here:
    ROM32K(address=pc,out=ins);
    CPU(inM=nm,instruction=ins,reset=reset,writeM=rm,outM=om,addressM=addM,pc=pc);
    Memory(in=om,address=addM,load=rm,out=nm);
}
```

## 圖
![](https://raw.githubusercontent.com/QuiLinxinag/co110a/master/hw9/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-01-10%20201809.png)