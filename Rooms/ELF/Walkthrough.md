# Reversing Elf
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

*Read the source? Hmmm not sure ltrace will do that. Maybe Ghidra?*

Ok opening Ghidra, starting a new project, importing crackme6, analysing, and opening main showed me the decompiled C code:
<img width="462" height="333" alt="image" src="https://github.com/user-attachments/assets/54ab52af-715f-4702-9b4a-0d6ce3dc43bc" />

So that uses this function

<img width="476" height="333" alt="image" src="https://github.com/user-attachments/assets/2827c07f-4529-427c-bc82-ff1ea9fa33e1" />

Which uses this function

<img width="474" height="658" alt="image" src="https://github.com/user-attachments/assets/a2bd2542-eb0b-470d-a0ca-8cc97b923518" />

WAIT THATS THE ANSWER. It just indexes through the entire input. Threw me off with the `= '0\'`

## Challenge 7 - Crackme7
*Analyze the binary to get the flag*

Ok lets try strings again! I want to avoid running it, as yes I'm in a safe environment but getting as much information before interaction is the safest bet.


<img width="974" height="792" alt="image" src="https://github.com/user-attachments/assets/09fdc964-2063-4aae-a457-bdb07c9bdf3d" />

*Flag not here, seems like we do have some sort of menu system that can either say your name or add 2 numbers together. I'm getting buffer overflow vibes but I don't think that's part of the scope. Lets try ghidra first*

<img width="403" height="351" alt="image" src="https://github.com/user-attachments/assets/bb3c9379-0936-4157-ad27-682ba326018a" />

*Ok this is the condition we need to get to the get the flag.*

I think I have to input what Local_14 is equal to when we are trying to add numbers?


<img width="621" height="337" alt="image" src="https://github.com/user-attachments/assets/a3e81df8-968f-44b6-9ca7-c6b8a24d05a3" />

Again, I can't shake this feeling that I'm supposed to overflow. Because I can't directly edit local 14. If I get to Local 18 I can overflow upwards and edit the entire thing. So I'm doing that instead.

<img width="970" height="491" alt="image" src="https://github.com/user-attachments/assets/2321ddf1-6c21-447b-ad9f-7d97723d2259" />

*Nope not an overflow. It maxes out at uint32.*

<img width="527" height="78" alt="image" src="https://github.com/user-attachments/assets/5ecb6db0-037c-4d58-be5b-e0edf662b1d0" />

I really have to stop overthinking this. I think I got a bit confused by the which is the variable. But Local 14 is holding the location in the stack where our input is being stored so oops.

## Challenge 8 - Crackme8
*Analyze the binary and obtain the flag*

<img width="1005" height="564" alt="image" src="https://github.com/user-attachments/assets/86a044d7-1c98-4858-8028-6b088ef687f4" />

*Not much in strings!*

<img width="365" height="138" alt="image" src="https://github.com/user-attachments/assets/0d3458bf-70d5-42fa-806e-cb8851bb6857" />

*Thats in main()*

So `atoi` converts ASCII to INT. We need our input to equal `-0x35010ff3`

`-889262067` converts to that so slap it in and that should be us done!

<img width="729" height="82" alt="image" src="https://github.com/user-attachments/assets/287e2e3d-ee05-438f-9f4c-cd472ead6e23" />

*Nice!*

## Conclusion
A nice introduction to reverse engineering! I liked going through the basics tools again as it ensured I hadn't missed any of the basics. Studying alone means I tend to miss some of the basics stuff. Ghidra is nice and easy to setup but reading it can be a bit confusing. Sometimes, I preferred just reading the assembly code as the translated C code seemed to have misleading conditions. For instance the conditional operator `==` translated to `!=` which threw me off a bit! Otherwise, that room was quite easy!



