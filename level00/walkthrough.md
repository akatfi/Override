## ============== LEVEL00 WALKTHROUGH ===============

using `info functions` we notice that we have only one function (main).

Disassemble it:

> (gdb) disas main

The important part is:
```plaintext
call __isoc99_scanf
mov    0x1c(%esp), %eax
cmp    $0x149c, %eax
```
This shows that:

the program reads an integer using `scanf()`,
compares it against the constant **`0x149c`** which is equal to **`5276`**.

If the comparison succeeds:

> call system("/bin/sh");

is executed.

```plaintext
level00@OverRide:~$ ./level00 
***********************************
*            -Level00 -           *
***********************************
Password:5276

Authenticated!
$ whoami
level01
$ cat /home/users/level01/.pass
uSq2ehEGT6c9S24zbshexZQBXUGrncxn5sD5QfGL
```