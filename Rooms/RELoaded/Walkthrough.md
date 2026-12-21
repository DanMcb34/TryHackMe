# RELoaded
First proper analysis! I think.

## Level 0
*This challenge is the most basic of RE.  It will teach about how to enumerate files and get juicy details.*

Using a narrowed `strings` I managed to get it done.

`strings [file] | grep -i -C 10 .+_.+_.+ | less`

The .+ is a good way of saying 1 or more any character. Kinda like words \w+

## Level 1

