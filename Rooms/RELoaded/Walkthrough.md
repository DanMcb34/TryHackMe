# RELoaded
First proper analysis! I think.

## Level 0
*This challenge is the most basic of RE.  It will teach about how to enumerate files and get juicy details.*

Using a narrowed `strings` I managed to get it done.

`strings [file] | grep -i -C 10 .+_.+_.+ | less`

The .+ is a good way of saying 1 or more any character. Kinda like words \w+

## Level 1
*Level 0 was piece of cake for you now I am keeping my cake in the cage.*

This got deleted! But basically I really struggled to actually find main. I tried looking through Strings in ghidra to find something that looks like it would be printed. But I found nothing. So I used the symbols tab, and looked in functions and found `printf` WHICH is normally only used by main!

And thats how far I got! (spent about 3 hours looking at just standard C++ initialization code and thought that this malware was REALLY good haha)

<img width="914" height="340" alt="image" src="https://github.com/user-attachments/assets/38eacd9c-bfaf-48e1-afbb-08a74c119ae5" />

*And that leads us right there!*

## Level 2
*As a security analyst, you found some suspicious app in your organization which enables employees secretly share their file to the rival organization.  Your task is to find who is involved in this treachery, but the app needs some key to log in. Can you patch this app to bypass Authentication?*

OK lets look for a hardcoded value, that checks for an input. I guess.
Starting with strings I wanna try and find if any functions are called something useful or maybe an output

`strings [file] | grep -i "auth"`

<img width="960" height="218" alt="image" src="https://github.com/user-attachments/assets/e46c5c0a-856e-427e-9eda-e4f1ed59420d" />

*NOPE*

**GHIDRA**
Using the same printf technique I found the flag INSTANTLY

<img width="507" height="263" alt="image" src="https://github.com/user-attachments/assets/57a17e96-5a31-4113-b989-d655541f3a53" />

Now we need to know which instruction to modify!

<img width="662" height="378" alt="image" src="https://github.com/user-attachments/assets/2ab224f7-e12a-41ff-906f-65c6e44dd831" />

There are a couple of changes we can make. We can just change the `JMZ` to Jump if not equal so to `JNE` but that would require a `CMP` before hand I think. Eitherway its that instruction we need to change.

## Level 3
*Bob was fired due to his inappropriate behavior with colleagues. While leaving he deleted the code which decrypts the password stored in the code. As a reverse engineer it's your task to recover that master password since the code is in prod now and cant is modified but you have a copy of the app. everything depends on you now  !!!*

Lets try a cheeky `strings` looking for the MASTER PASSWORD!

`strings [file] | grep -i ".+master.+`

<img width="985" height="218" alt="image" src="https://github.com/user-attachments/assets/4011e386-bb13-44da-b616-e31dd2b009b2" />

*I started using -F which is basically a contains() flag!*

**Ghidra**
Using that string we found I located the functions we needed

<img width="559" height="596" alt="image" src="https://github.com/user-attachments/assets/e3a6b63f-b697-4524-8a77-7816d5f18c61" />

<img width="628" height="137" alt="image" src="https://github.com/user-attachments/assets/b418bd44-3fa6-4e84-819d-cf63b52aac0b" />

*This is telling me that Local_40 contains the string we need to work out!*

<img width="375" height="57" alt="image" src="https://github.com/user-attachments/assets/ceaa1512-daf5-425e-bfd4-4cda6a21a029" />

*The plot thickens*
The for loop takes the and creates our master password by putting it through a function and getting one character. We need to find out what Local_28 is and what that function does.

<img width="354" height="95" alt="image" src="https://github.com/user-attachments/assets/bb1fabec-5ea7-4273-b800-e62f890de96f" />

*Firstly local_28 is placed in that function*

<img width="557" height="512" alt="image" src="https://github.com/user-attachments/assets/b2b4dfdf-ba27-4371-857c-3fa9a2e21857" />

Ok I think thats it! It iterates through that array, so I translated it and it was the flag!

## Level 4
**They are back!!! and using some sort of encryption algorithm to communicate. Although we intercepted their messages we cant decode them, Agent 35711 has successfully stolen their test encryption code. Now it's on you to build a decryptor for test messages and save this world.*

BUILD A DECRYPTOR DAMN. Ok so I'm guessing I've been given the ciphertext and the encryption algorithm. I'll trace what it does then try and do the opposite.

<img width="508" height="207" alt="image" src="https://github.com/user-attachments/assets/d7829774-239d-4783-a751-36fd85ff1f04" />

Thats it... It's already decoded.

## Conclusion
After finally being able to find the main function. This became a very easy task! I'm a bit sad about that last task being so easy, but still I feel way more comfortable now with Ghidra!
