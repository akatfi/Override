# OverRide - Level00

## Disassembly Analysis

Equivalent C:

```c
int main(void)
{
    puts("***********************************");
    puts("*            -Level00 -           *");
    puts("***********************************");

    printf("Enter code: ");

    int input;
    scanf("%d", &input);

    if (input == 5276)
    {
        puts("Authenticated!");
        system("/bin/sh");
        return 0;
    }

    puts("Invalid Password!");
    return 1;
}
```

---

# Function Prologue

```asm
0x08048494 <+0>:     push   %ebp
                     ; Save caller's base pointer.

0x08048495 <+1>:     mov    %esp,%ebp
                     ; Create a new stack frame.

0x08048497 <+3>:     and    $0xfffffff0,%esp
                     ; Align the stack to a 16-byte boundary (required before calling library functions).

0x0804849a <+6>:     sub    $0x20,%esp
                     ; Reserve 32 bytes for local variables and function arguments.
```

---

# Print Banner

```asm
0x0804849d <+9>:     movl   $0x80485f0,(%esp)
                     ; Store the constant address 0x80485f0 on the stack.
                     ; This address points to the first banner string.

0x080484a4 <+16>:    call   0x8048390 <puts@plt>
                     ; puts("***********************************");

0x080484a9 <+21>:    movl   $0x8048614,(%esp)
                     ; Address of the second banner string.

0x080484b0 <+28>:    call   0x8048390 <puts@plt>
                     ; puts("*            -Level00 -           *");

0x080484b5 <+33>:    movl   $0x80485f0,(%esp)
                     ; Address of the first banner string again.

0x080484bc <+40>:    call   0x8048390 <puts@plt>
                     ; puts("***********************************");
```

---

# Print Prompt

```asm
0x080484c1 <+45>:    mov    $0x804862c,%eax
                     ; EAX = address of the format string.

0x080484c6 <+50>:    mov    %eax,(%esp)
                     ; First argument = format string.

0x080484c9 <+53>:    call   0x8048380 <printf@plt>
                     ; printf((char *)0x804862c);
```

Equivalent C

```c
printf("Enter code: ");
```

---

# Read User Input

```asm
0x080484ce <+58>:    mov    $0x8048636,%eax
                     ; EAX = address of "%d".

0x080484d3 <+63>:    lea    0x1c(%esp),%edx
                     ; EDX = address of a local variable.
                     ; This is later reconstructed as '&input'.

0x080484d7 <+67>:    mov    %edx,0x4(%esp)
                     ; Second argument = &input.

0x080484db <+71>:    mov    %eax,(%esp)
                     ; First argument = "%d".

0x080484de <+74>:    call   0x80483d0 <__isoc99_scanf@plt>
                     ; scanf("%d", &input);
```

---

# Compare Input

```asm
0x080484e3 <+79>:    mov    0x1c(%esp),%eax
                     ; Load the integer entered by the user.

0x080484e7 <+83>:    cmp    $0x149c,%eax
                     ; Compare input with 0x149c (5276 decimal).

0x080484ec <+88>:    jne    0x804850d <main+121>
                     ; Jump to the failure path if input != 5276.
```

Equivalent C

```c
if (input != 5276)
    goto failure;
```

---

# Success Path

```asm
0x080484ee <+90>:    movl   $0x8048639,(%esp)
                     ; Address of the success message.

0x080484f5 <+97>:    call   0x8048390 <puts@plt>
                     ; puts("Authenticated!");

0x080484fa <+102>:   movl   $0x8048649,(%esp)
                     ; Address of "/bin/sh".

0x08048501 <+109>:   call   0x80483a0 <system@plt>
                     ; system("/bin/sh");

0x08048506 <+114>:   mov    $0x0,%eax
                     ; return 0;

0x0804850b <+119>:   jmp    0x804851e <main+138>
                     ; Skip the failure path and return.
```

Equivalent C

```c
puts("Authenticated!");
system("/bin/sh");
return 0;
```

---

# Failure Path

```asm
0x0804850d <+121>:   movl   $0x8048651,(%esp)
                     ; Address of the failure message.

0x08048514 <+128>:   call   0x8048390 <puts@plt>
                     ; puts("Invalid Password!");

0x08048519 <+133>:   mov    $0x1,%eax
                     ; return 1;
```

Equivalent C

```c
puts("Invalid Password!");
return 1;
```

---

# Function Epilogue

```asm
0x0804851e <+138>:   leave
                     ; Restore ESP and EBP.
                     ; Equivalent to:
                     ;   mov esp, ebp
                     ;   pop ebp

0x0804851f <+139>:   ret
                     ; Return to the caller.
```

---

# Reconstructed C Code

```c
int main(void)
{
    puts("***********************************");
    puts("*            -Level00 -           *");
    puts("***********************************");

    printf("Enter code: ");

    int input;

    scanf("%d", &input);

    if (input == 5276)
    {
        puts("Authenticated!");
        system("/bin/sh");
        return 0;
    }

    puts("Invalid Password!");
    return 1;
}
```

---

# Notes

### 32-bit Calling Convention (cdecl)

Function arguments are pushed onto the stack:

```
ESP      → 1st argument
ESP + 4  → 2nd argument
ESP + 8  → 3rd argument
...
```

For example:

```asm
mov %edx, 0x4(%esp)   ; second argument
mov %eax, (%esp)      ; first argument
call scanf
```

is equivalent to:

```c
scanf("%d", &input);
```

---

### Meaning of `$`

```asm
mov $0x80485f0, (%esp)
```

The `$` means **use the immediate (constant) value** `0x80485f0`, not the data stored at that address.

In this case, the constant value is a pointer to a string literal, which becomes the first argument to `puts()`.