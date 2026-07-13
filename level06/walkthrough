## =================== LEVEL06 WALKTHROUGH ===================

### The whole exploit is:
```plaintext
(gdb) b *0x080487ba // Break immediately after ptrace() returns.
Breakpoint 1 at 0x80487ba
(gdb) b *0x08048866 // Break just before the comparison between the computed hash and the user-entered serial.
Breakpoint 2 at 0x8048866
(gdb) r
Starting program: /home/users/level06/level06 
***********************************
*               level06           *
***********************************
-> Enter Login: mhassani
***********************************
***** NEW ACCOUNT DETECTED ********
***********************************
-> Enter Serial: 1111

Breakpoint 1, 0x080487ba in auth ()
(gdb) set $eax=1 // Change ptrace()'s return value from -1 to 1 to bypass the anti-debugging check.
(gdb) c // Continue execution until the next breakpoint.
Continuing.

Breakpoint 2, 0x08048866 in auth ()
(gdb) x/d $ebp-0x10 
// Examine the value of hash_accumulator from its stack location in decimal.
0xffffd6a8:     6234471
// This is the correct serial for the login "mhassani".
```
### run the program:

```plaintext
level06@OverRide:~$ ./level06 
***********************************
*               level06           *
***********************************
-> Enter Login: mhassani    
***********************************
***** NEW ACCOUNT DETECTED ********
***********************************
-> Enter Serial: 6234471
Authenticated!
$ cat /home/users/level07/.pass
GbcPDRgsFK77LNnnuh7QyFYA2942Gp8yKj9KrWD8
```