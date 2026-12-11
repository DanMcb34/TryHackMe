# Pwn101 Walkthrough
Studying for CEH and I just recently learnt exactly how memory corruption works so I decided to complete this room, I did my best to not research anything and try to understand it purely from a memory perspective

## Challenge 1 - pwn 101

## Challenge 2 - pwn 102

## Challenge 3 - pwn 103

## Challenge 4 - pwn 104

## Challenge 5 - pwn 105

## Challenge 6 - pwn 106

### Enumeration
After downloading and loading the library into GDB, I started a basic run

<img width="747" height="207" alt="image" src="https://github.com/user-attachments/assets/3ae5a1bf-1957-4cf9-9bac-c94c928c7594" />

*Our input is being printed... This clearly demonstrates that our input is being stored and operated on.*

**Functions list**
I reloaded the binary to get the basic starting functions and did `info functions`.

<img width="641" height="337" alt="image" src="https://github.com/user-attachments/assets/559c8464-0130-442c-b013-f40ed70afe51" />

*`main` seems to be the only interesting one so the vulnerability MUST be in there.*

**Main**

```
   0x000000000000123e <+0>: push   %rbp
   0x000000000000123f <+1>: mov    %rsp,%rbp
   0x0000000000001242 <+4>: sub    $0x60,%rsp                        <-- RSP pointer pointing towards the top of the stack
   0x0000000000001246 <+8>: mov    %fs:0x28,%rax
   0x000000000000124f <+17>: mov    %rax,-0x8(%rbp)               <-- Stack canary!!!! Any overflowing is out the window
   0x0000000000001253 <+21>: xor    %eax,%eax
   0x0000000000001255 <+23>: mov    $0x0,%eax
   0x000000000000125a <+28>: call   0x1179 <setup>
   0x000000000000125f <+33>: mov    $0x0,%eax
   0x0000000000001264 <+38>: call   0x1201 <banner>
   0x0000000000001269 <+43>: movabs $0x5b5858587b4d4854,%rax         <-- moveabs moves a 64bit number into 64 bit register 
   0x0000000000001273 <+53>: movabs $0x6465725f67616c66,%rdx         <-- This translates to a redacted Tryhackme flag.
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
   0x00000000000012d6 <+152>: call   0x1060 <read@plt>                        <--  INPUT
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
   0x0000000000001310 <+210>: call   0x1040 <__stack_chk_fail@plt>         <-- Stack canary check!
   0x0000000000001315 <+215>: leave
   0x0000000000001316 <+216>: ret
```

Here is a diagram of what the stack looks like:

<img width="326" height="470" alt="image" src="https://github.com/user-attachments/assets/3d86fec9-22be-4ff2-9d3d-c36dac431d71" />

With that stack canary it instantly rules out any overflow. Also, overflowing the stack won't help us get to the flags, which are stored at the top of the stack. As the stack reads downwards (which is actually upwards). 

So the vulnerability has to be before the stack canary check and after the input.

```
   0x00000000000012d6 <+152>: call   0x1060 <read@plt>                       
   0x00000000000012db <+157>: lea    0xe8f(%rip),%rax        # 0x2171
   0x00000000000012e2 <+164>: mov    %rax,%rdi
   0x00000000000012e5 <+167>: mov    $0x0,%eax
   0x00000000000012ea <+172>: call   0x1050 <printf@plt>
   0x00000000000012ef <+177>: lea    -0x40(%rbp),%rax
   0x00000000000012f3 <+181>: mov    %rax,%rdi
   0x00000000000012f6 <+184>: mov    $0x0,%eax
   0x00000000000012fb <+189>: call   0x1050 <printf@plt>   <-- Prints the users output
```

Doing some research on how they printed, they likely used the exact line: `printf(userinput)`. Normally `printf(userinput)` takes loads of arguments, but normally `RDI` and `RSI` are the first 2 arguments. And only RDI is set before hand. But the thing is that should be something called a format string? `RSI` should hold the string. So `printf` becomes a function we can input into.

<img width="645" height="235" alt="image" src="https://github.com/user-attachments/assets/a09bc4ff-de7b-446b-965f-8bbbd36e367b" />

YES! This just pulled something completely unexpected. Looking at how `printf` works I found that these are the format strings we can input:

<img width="1338" height="620" alt="image" src="https://github.com/user-attachments/assets/8dabb087-d112-4bc6-b3d7-fa3d3f1d8425" />

For this challenge, I think we can just spam `%p` to get what we need! As the 6th argument onwards reads from the top of the stack! And that's where our flag lies!

<img width="1201" height="172" alt="image" src="https://github.com/user-attachments/assets/39858e64-b884-43c8-8ead-cf2d269dd289" />

**THAT WORKED (after translating using cyberchef)**

**Payload:** %p.%p.%p.%p.%p.%p.%p.%p.%p.%p.%p.%p

Onto the next challenge!

## Challenge 7 - pwn 107

## Challenge 8 - pwn 108
