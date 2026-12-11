# Pwn101 Walkthrough
Studying for CEH and I just recently learnt exactly how memory corruption works so I decided to complete this room, I did my best to not research anything and try to understand it purely from a memory perspective

## Challenge 1

## Challenge 2

## Challenge 3

## Challenge 4

## Challenge 5

## Challenge 6

### Enumeration
After downloading and loading the library into GDB, I started a basic run

<img width="747" height="207" alt="image" src="https://github.com/user-attachments/assets/3ae5a1bf-1957-4cf9-9bac-c94c928c7594" />

*Our input is being printed...*

**Functions list**
I reloaded the binary to get the basic starting functions and did `info functions`

<img width="641" height="337" alt="image" src="https://github.com/user-attachments/assets/559c8464-0130-442c-b013-f40ed70afe51" />

*`main` seems to be the only interesting one so the vulnerability MUST be in there*

**Main**

```
   0x000000000000123e <+0>: push   %rbp
   0x000000000000123f <+1>: mov    %rsp,%rbp
   0x0000000000001242 <+4>: sub    $0x60,%rsp
   0x0000000000001246 <+8>: mov    %fs:0x28,%rax
   0x000000000000124f <+17>: mov    %rax,-0x8(%rbp)
   0x0000000000001253 <+21>: xor    %eax,%eax
   0x0000000000001255 <+23>: mov    $0x0,%eax
   0x000000000000125a <+28>: call   0x1179 <setup>
   0x000000000000125f <+33>: mov    $0x0,%eax
   0x0000000000001264 <+38>: call   0x1201 <banner>
   0x0000000000001269 <+43>: movabs $0x5b5858587b4d4854,%rax
   0x0000000000001273 <+53>: movabs $0x6465725f67616c66,%rdx
   0x000000000000127d <+63>: mov    %rax,-0x60(%rbp)
   0x0000000000001281 <+67>: mov    %rdx,-0x58(%rbp)
   0x0000000000001285 <+71>: movabs $0x58585d6465746361,%rax
   0x000000000000128f <+81>: mov    %rax,-0x50(%rbp)
   0x0000000000001293 <+85>: movw   $0x7d58,-0x48(%rbp)
   0x0000000000001299 <+91>: movb   $0x0,-0x46(%rbp)
   0x000000000000129d <+95>: lea    0xe75(%rip),%rax        # 0x2119
   0x00000000000012a4 <+102>: mov    %rax,%rdi
   0x00000000000012a7 <+105>: call   0x1030 <puts@plt>
   0x00000000000012ac <+110>: lea    0xe85(%rip),%rax        # 0x2138
   0x00000000000012b3 <+117>: mov    %rax,%rdi
   0x00000000000012b6 <+120>: mov    $0x0,%eax
   0x00000000000012bb <+125>: call   0x1050 <printf@plt>
   0x00000000000012c0 <+130>: lea    -0x40(%rbp),%rax
   0x00000000000012c4 <+134>: mov    $0x32,%edx
   0x00000000000012c9 <+139>: mov    %rax,%rsi
   0x00000000000012cc <+142>: mov    $0x0,%edi
   0x00000000000012d1 <+147>: mov    $0x0,%eax
   0x00000000000012d6 <+152>: call   0x1060 <read@plt>
   0x00000000000012db <+157>: lea    0xe8f(%rip),%rax        # 0x2171
   0x00000000000012e2 <+164>: mov    %rax,%rdi
   0x00000000000012e5 <+167>: mov    $0x0,%eax
   0x00000000000012ea <+172>: call   0x1050 <printf@plt>
   0x00000000000012ef <+177>: lea    -0x40(%rbp),%rax
   0x00000000000012f3 <+181>: mov    %rax,%rdi
   0x00000000000012f6 <+184>: mov    $0x0,%eax
   0x00000000000012fb <+189>: call   0x1050 <printf@plt>
   0x0000000000001300 <+194>: nop
   0x0000000000001301 <+195>: mov    -0x8(%rbp),%rax
   0x0000000000001305 <+199>: sub    %fs:0x28,%rax
   0x000000000000130e <+208>: je     0x1315 <main+215>
   0x0000000000001310 <+210>: call   0x1040 <__stack_chk_fail@plt>
   0x0000000000001315 <+215>: leave
   0x0000000000001316 <+216>: ret
```


## Challenge 7

## Challenge 8
