# OverRide - Level02

## Block 1 — Function Prologue & Local Variables

Equivalent C:

```c
int main(int argc, char *argv[])
{
```

### Assembly

```asm
0x0000000000400814 <+0>:     push   %rbp
                             ; Save caller's base pointer.

0x0000000000400815 <+1>:     mov    %rsp,%rbp
                             ; Create a new stack frame.

0x0000000000400818 <+4>:     sub    $0x120,%rsp
                             ; Reserve 0x120 (288) bytes for local variables.

0x000000000040081f <+11>:    mov    %edi,-0x114(%rbp)
                             ; Save argc.
                             ; In x64, the first function argument is passed in RDI.

0x0000000000400825 <+17>:    mov    %rsi,-0x120(%rbp)
                             ; Save argv.
                             ; In x64, the second function argument is passed in RSI.
```

---

# Block 2 — Initialize `username` buffer (100 bytes)

Equivalent C:

```c
char username[100];

memset(username, 0, 100);
```

Because:

```
12 × 8 = 96 bytes
+4 bytes
---------
100 bytes
```

### Assembly

```asm
0x000000000040082c <+24>:    lea    -0x70(%rbp),%rdx
                             ; RDX = address of username buffer.

0x0000000000400830 <+28>:    mov    $0x0,%eax
                             ; Value to write = 0.

0x0000000000400835 <+33>:    mov    $0xc,%ecx
                             ; Repeat 12 times.

0x000000000040083a <+38>:    mov    %rdx,%rdi
                             ; Destination pointer = username buffer.

0x000000000040083d <+41>:    rep stos %rax,%es:(%rdi)
                             ; Write RCX (=12) qwords of zeros.
                             ; 12 × 8 = 96 bytes.

0x0000000000400840 <+44>:    mov    %rdi,%rdx
                             ; RDI now points just after the 96 bytes written.

0x0000000000400843 <+47>:    mov    %eax,(%rdx)
                             ; Write 4 additional zero bytes.

0x0000000000400845 <+49>:    add    $0x4,%rdx
                             ; Advance pointer (not used afterwards).
```

---

# Block 3 — Initialize `password` buffer (41 bytes)

Equivalent C:

```c
char password[41];

memset(password, 0, 41);
```

Because:

```
5 × 8 = 40 bytes
+1 byte
---------
41 bytes
```

### Assembly

```asm
0x0000000000400849 <+53>:    lea    -0xa0(%rbp),%rdx
                             ; RDX = address of password buffer.

0x0000000000400850 <+60>:    mov    $0x0,%eax
                             ; Fill value = 0.

0x0000000000400855 <+65>:    mov    $0x5,%ecx
                             ; Repeat 5 times.

0x000000000040085a <+70>:    mov    %rdx,%rdi
                             ; Destination = password buffer.

0x000000000040085d <+73>:    rep stos %rax,%es:(%rdi)
                             ; Write 5 qwords.
                             ; 5 × 8 = 40 bytes.

0x0000000000400860 <+76>:    mov    %rdi,%rdx
                             ; Pointer after the memset.

0x0000000000400863 <+79>:    mov    %al,(%rdx)
                             ; Write one additional zero byte.

0x0000000000400865 <+81>:    add    $0x1,%rdx
                             ; Advance pointer.
```

---

# Block 4 — Initialize `input_password` buffer (100 bytes)

Equivalent C:

```c
char input_password[100];

memset(input_password, 0, 100);
```

### Assembly

```asm
0x0000000000400869 <+85>:    lea    -0x110(%rbp),%rdx
                             ; RDX = address of input_password buffer.

0x0000000000400870 <+92>:    mov    $0x0,%eax
                             ; Fill value = 0.

0x0000000000400875 <+97>:    mov    $0xc,%ecx
                             ; Repeat 12 times.

0x000000000040087a <+102>:   mov    %rdx,%rdi
                             ; Destination = input_password.

0x000000000040087d <+105>:   rep stos %rax,%es:(%rdi)
                             ; Write 96 bytes.

0x0000000000400880 <+108>:   mov    %rdi,%rdx
                             ; Pointer after memset.

0x0000000000400883 <+111>:   mov    %eax,(%rdx)
                             ; Write four more zero bytes.

0x0000000000400885 <+113>:   add    $0x4,%rdx
                             ; Advance pointer.
```

---

# Block 5 — Initialize Remaining Local Variables

Equivalent C:

```c
FILE *fp = NULL;
int bytes_read = 0;
```

### Assembly

```asm
0x0000000000400889 <+117>:   movq   $0x0,-0x8(%rbp)
                             ; fp = NULL.

0x0000000000400891 <+125>:   movl   $0x0,-0xc(%rbp)
                             ; bytes_read = 0.
```

---

# Local Variables Reconstructed

```c
int main(int argc, char *argv[])
{
    char username[100];
    char password[41];
    char input_password[100];

    FILE *fp = NULL;
    int bytes_read = 0;
}
```

---

# Notes

### x64 Calling Convention

```
RDI → 1st argument
RSI → 2nd argument
RDX → 3rd argument
RCX → 4th argument
R8  → 5th argument
R9  → 6th argument
```

Unlike 32-bit binaries (RainFall), function arguments are **not** passed on the stack.

---

### Why `rep stos`?

The compiler optimized each `memset()` into the CPU instruction:

```asm
rep stos
```

instead of calling `memset()`.

For example:

```c
memset(username, 0, 100);
```

became:

```asm
rep stos
```

which is much faster because it is implemented directly by the CPU.