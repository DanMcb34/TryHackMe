<img width="816" height="411" alt="image" src="https://github.com/user-attachments/assets/0cda39cf-0051-47c1-9c20-9bf1dda6c511" /># Reversing Elf
With the knowledge I have now, I should be able to understand malware a lot more. So lets try out some reverse engineering

## Challenge 1 - Crackme1
*Let's start with a basic warmup, can you run the binary?*

It tells me to run the binary. Lets use chmod and execute it!

`chmod +x`

*This will add the `x` permission (execute) to everyone for that file.*

`./crackme1`

*How you run binaries in Linux*

<img width="529" height="64" alt="image" src="https://github.com/user-attachments/assets/c5b3c4fb-1ff1-4b03-a737-507712115731" />

*Nice! That was easy!*

## Challenge 2 - Crackme2
*Find the super-secret password! and use it to obtain the flag*

If you ask me this SCREAMS the `strings` command!

`strings crackme2`

*This will print a list of all words in the file*

<img width="918" height="518" alt="image" src="https://github.com/user-attachments/assets/d44ed9ee-6486-438e-8422-0287767020e9" />

*Perfect!*

Now that we have the password, lets chmod and run it

<img width="723" height="127" alt="image" src="https://github.com/user-attachments/assets/c7d97204-a1bd-4ed3-b0d2-8fb1416c0f66" />

*Running it without any parameters prompted me to use a password as its only argument*

## Challenge 3 - Crackme3
*Use basic reverse engineering skills to obtain the flag*

Time to learn the basics! I'm going to try using `strings` first, then running it and maybe using ghidra.

<img width="746" height="663" alt="image" src="https://github.com/user-attachments/assets/fba1b7bd-e031-4973-aaea-8715d4265453" />

*That gave me a potential password that's been encoded with I think base 64 (the '==' at the end is giving it away).*

Converting that string from base64 gave me the flag! 

## Challenge 4 - Crackme4
*Analyze and find the password for the binary?*

Ok, seems like another `strings` time.

<img width="601" height="427" alt="image" src="https://github.com/user-attachments/assets/c949b956-c737-49c3-a369-28db49cecbd9" />

*Guess not! This means that the password we're looking for is not being stored in plain text, so we can't see it using strings!*

The function strcmp is also being used to compare our input with the expected password. We can use a command called `ltrace` (Library Trace). This will intercept and print every call a program makes to a shared library.

`ltrace ./crackme4 dummypassword`

*Don't forget to chmod the file first!*

<img width="1244" height="175" alt="image" src="https://github.com/user-attachments/assets/a3814fdd-1491-4581-ae75-c1e2941ee4b7" />

*That worked!*

## Challenge 5 - Crackme5
*What will be the input of the file to get output `Good game` ?*

I'm either going to have to trace through the functions and guess what `Good game` will make, or I can just input it.
<img width="543" height="85" alt="image" src="https://github.com/user-attachments/assets/52c2755a-5d0e-4594-b9b4-e635bf154338" />


OOHHH no I read that completely wrong. I have to get the `Good game`. So my guess is `ltrace` again!

<img width="816" height="411" alt="image" src="https://github.com/user-attachments/assets/c7d852f3-e390-4af9-b134-ea42502ffedf" />

*So it takes our input, compares it to OfdlDSA|3tXb32~X3tX@sX`4tXtz and , 28. The 28 is just how many characters we will compare (this means we are in `strncmp` not `strcmp`!)*

Really overthought this one! Tried testing different values to see what made that `= -30` change! Forgetting that we are trying to create a string that is equal to the one being compared! So thats the answer!

## Challenge 6 - Crackme6
*Analyze the binary for the easy password*

Lets start with strings!

<img width="623" height="327" alt="image" src="https://github.com/user-attachments/assets/97c457cd-8a5d-4da1-beea-85d2335e0279" />

*Read the source? Hmmm not sure ltrace will do that. Maybe Ghidra?

Ok opening Ghidra, starting a new project, importing crackme6, analysing, and opening main showed me the decompiled C code:
<img width="462" height="333" alt="image" src="https://github.com/user-attachments/assets/54ab52af-715f-4702-9b4a-0d6ce3dc43bc" />

So that uses this function

<img width="476" height="333" alt="image" src="https://github.com/user-attachments/assets/2827c07f-4529-427c-bc82-ff1ea9fa33e1" />

Which uses this function

<img width="474" height="658" alt="image" src="https://github.com/user-attachments/assets/38bd92e1-ad62-4476-b736-5172c917e99f" />




