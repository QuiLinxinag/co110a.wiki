# 第七周作業
## fill
```md
(LOOP)
@KBD
D=M
@BLACK
D;JNE
@WHITE
D;JEQ

(BLACK)
@SCREEN
D=A-1
@R0
M=D
@KBD
D=A
@R1
M=D
(LOOP1)
@R0
M=M+1
D=-1
@R0
M=D
@R0
D=M
@R1
D=M-D
@LOOP1
D;JGT
(endBLACK)
@LOOP
0;JMP

(WHITE)
@SCREEN
D=A-1
@R0
M=D
@KBD
D=A
@R1
M=D
(LOOP2)
@R0
M=M+1
D=0
@R0
M=D
@R0
D=M
@R1
D=M-D
@LOOP2
D;JGT
(endWHITE)

@LOOP
0;JMP

(END)
@END
0;JMP
```
## mult
```md
 //      int R0=5; 
 //      int R1=4;
 //      int R2=0;
@0
D=A
@R2
M=D
    
//loop:
(loop)
 //      if (R0 <= 0) goto end;
@R0
D=M  // R0=D
@end
D;JLE  // D<=0 跳到end
 //      R2=R2+R1;
@R1
D=M  //R1=D
@R2
M=M+D  //R2=R2+D
 //      R0=R0-1;
@R0
M=M-1  //R0=R0-1
 //      goto loop;
@loop
0;JMP
 //      end:
(end)
@end
0;JMP 
```
## 圖
![](https://raw.githubusercontent.com/QuiLinxinag/co110a/master/hw7/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-01-10%20191846.png)
![](https://raw.githubusercontent.com/QuiLinxinag/co110a/master/hw7/%E8%9E%A2%E5%B9%95%E6%93%B7%E5%8F%96%E7%95%AB%E9%9D%A2%202022-01-10%20192124.png)