# Windows Reversing Intro
Another Reverse engineering room! This time we're in windows and using IDA. This is much more of an informational room, so I'll mainly be using this to take notes and compare it to GDB and Ghidra. 

## Function Call Sample

**Renaming Functions**

<img width="774" height="732" alt="image" src="https://github.com/user-attachments/assets/194f9200-19c1-4998-a00e-8fc54e8cb054" />

*So originally the `printf` was called `sub_###`, in GDB that was done automatically but here I can rename it myself. Cool but might be confusing.

Where's the strings???

<img width="858" height="530" alt="image" src="https://github.com/user-attachments/assets/bfc6dd50-4d19-4809-8609-e00becf5f06d" />

*Any string is stored here. (View/Open Subviews/Strings (Shift + F12). Double click to locate where its called!*

Right now, I like that feature a lot. Having all the strings in one place will make it easy to identify anything hidden. It also feels a lot cleaner. Alternatively, you can just double click the placeholder on assembly code.

We also see an example of function inlining. This is when compilers shorten function calls that aren't being used. For instance

```
func Add(x,y) {
  return x + y
}

func main (x,y) {
  print(Add(x,y))
}
//As you can see the Add function is redundant. And as its only ever called once it can be shortened to

func main(x,y) { 
  print(x + y)
}
```

For the task it's one of the lines in the `main` function (not the one I've written)

## Loop Sample
Here we look at a loop that counts all the lower case characters.


<img width="386" height="173" alt="image" src="https://github.com/user-attachments/assets/acb4502f-7ecb-4338-86e2-6638b85b0209" />

A useful thing about this if var is being used its just a data type and if Block is being used its a buffer.

<img width="624" height="505" alt="image" src="https://github.com/user-attachments/assets/ea72e07f-d061-443e-862a-cdb935dd5c4d" />

Using the graph view, we can very clearly see that this is a loop as the function at the bottom loops around to the top. And looking at the top 2 functions we can see that. It:

```
lea     rax, [rsp+58h+Block] -> Pulls the location of the string that was inputted
cmp     rsi, 10h
cmovnb  rax, rdi
cmp     byte ptr [rax+rcx], 61h ; 'a' --> Adds RCX (our index) to this location (RAX) thus indexing through the string. It compares it to 61h (the ASCII code of 'a')
jl      short loc_14000132A --> If this is less than then it jumps to the bottom function. (incrementing our index and continuing the loop) If it is greater than it will go to the next function which checks if its less than ASCII  code of 'z'. Checking if its lowercase in ascii! 
```

## Conclusion
That's about it for that room! I did enjoy following the assembly code a lot more than the other rooms, but it was more of a walkthrough than anything.
