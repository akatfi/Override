# main()

## 1. Function Prologue

```asm
0x080486c8 <+0>:  push   %ebp
0x080486c9 <+1>:  mov    %esp,%ebp
0x080486cb <+3>:  push   %edi
0x080486cc <+4>:  push   %ebx
0x080486cd <+5>:  and    $0xfffffff0,%esp
0x080486d0 <+8>:  sub    $0xb0,%esp
```

### Explanation

Create the stack frame.

- Save the caller's frame pointer.
- Save `edi` and `ebx` because they are callee-saved registers.
- Align the stack on a 16-byte boundary.
- Reserve **176 bytes** (`0xb0`) for local variables.

Equivalent C:

```c
int main(void)
{
    char buffer[128];      // starts at esp+0x20
    int child_pid;
    int ptrace_result;
    int status;
    ...
}
```

---

# 2. Create a Child Process

```asm
0x080486d6 <+14>: call   fork@plt
0x080486db <+19>: mov    %eax,0xac(%esp)
```

### Explanation

Call `fork()`.

Return value:

- `0`  → Child process
- `>0` → Parent process (PID of child)
- `<0` → Error

Store the return value at `esp+0xac`.

Equivalent C:

```c
child_pid = fork();
```

---

# 3. Clear the Input Buffer

```asm
0x080486e2 <+26>: lea    0x20(%esp),%ebx
0x080486e6 <+30>: mov    $0x0,%eax
0x080486eb <+35>: mov    $0x20,%edx
0x080486f0 <+40>: mov    %ebx,%edi
0x080486f2 <+42>: mov    %edx,%ecx
0x080486f4 <+44>: rep stos %eax,%es:(%edi)
```

### Explanation

`rep stos` repeatedly writes the value in `eax`.

Here:

- `eax = 0`
- `ecx = 32`

so the CPU writes **32 doublewords (4 bytes each)**.

```
32 × 4 = 128 bytes
```

This clears the buffer located at `esp+0x20`.

Equivalent C:

```c
memset(buffer, 0, 128);
```

---

# 4. Initialize Local Variables

```asm
0x080486f6 <+46>: movl $0x0,0xa8(%esp)
0x08048701 <+57>: movl $0x0,0x1c(%esp)
```

### Explanation

Initialize two local integers.

Equivalent C:

```c
ptrace_result = 0;
status = 0;
```

---

# 5. Are We the Child or the Parent?

```asm
0x08048709 <+65>: cmpl $0x0,0xac(%esp)
0x08048711 <+73>: jne 0x8048769
```

### Explanation

Compare the result of `fork()` with zero.

If

```c
child_pid != 0
```

jump to the **parent** code.

Otherwise continue executing the **child** code.

Equivalent C:

```c
if (child_pid == 0)
{
    // child
}
else
{
    // parent
}
```

---

# 6. Child Process: Prevent Debugging

```asm
0x08048713 <+75>: movl $0x1,0x4(%esp)
0x0804871b <+83>: movl $0x1,(%esp)
0x08048722 <+90>: call prctl@plt
```

### Explanation

Call

```c
prctl(1, 1);
```

`1` is `PR_SET_PDEATHSIG`.

This tells Linux:

> "If my parent dies, send me signal 1 (SIGHUP)."

This prevents the child from continuing if the parent disappears.

Equivalent C:

```c
prctl(PR_SET_PDEATHSIG, SIGHUP);
```

---

# 7. Child Process: Allow Parent to Trace It

```asm
0x08048727 <+95>:  movl $0x0,0xc(%esp)
0x0804872f <+103>: movl $0x0,0x8(%esp)
0x08048737 <+111>: movl $0x0,0x4(%esp)
0x0804873f <+119>: movl $0x0,(%esp)
0x08048746 <+126>: call ptrace@plt
```

### Explanation

Arguments:

```
ptrace(
    PTRACE_TRACEME,
    0,
    NULL,
    NULL
);
```

Meaning:

> "Allow my parent process to debug me."

This is a classic anti-debugging technique.

Equivalent C:

```c
ptrace(PTRACE_TRACEME, 0, NULL, NULL);
```

---

# 8. Read User Input

```asm
0x0804874b <+131>: movl $0x8048903,(%esp)
0x08048752 <+138>: call puts@plt

0x08048757 <+143>: lea 0x20(%esp),%eax
0x0804875b <+147>: mov %eax,(%esp)
0x0804875e <+150>: call gets@plt
```

### Explanation

Print a message, then read user input into the 128-byte buffer.

Unfortunately, the program uses

```c
gets()
```

which performs **no bounds checking**.

This is immediately suspicious because `gets()` is inherently vulnerable to buffer overflows.

Equivalent C:

```c
puts("...");

gets(buffer);
```

---

# 9. Exit the Child

```asm
0x08048763 <+155>: jmp 0x804881a
```

### Explanation

After reading the input, the child skips the parent's code and exits normally.

# 10. Parent Process: Wait for the Child

```asm
0x08048769 <+161>: lea    0x1c(%esp),%eax
0x0804876d <+165>: mov    %eax,(%esp)
0x08048770 <+168>: call   wait@plt
```

### Explanation

The parent waits until the child changes state (stops, exits, receives a signal, etc.).

`wait()` stores the child's status at `esp+0x1c`.

Equivalent C:

```c
wait(&status);
```

---

# 11. Save the Child Status

```asm
0x08048775 <+173>: mov    0x1c(%esp),%eax
0x08048779 <+177>: mov    %eax,0xa0(%esp)
```

### Explanation

Copy the status returned by `wait()` into another local variable.

Equivalent C:

```c
int tmp = status;
```

---

# 12. Did the Child Exit Normally?

```asm
0x08048780 <+184>: mov    0xa0(%esp),%eax
0x08048787 <+191>: and    $0x7f,%eax
0x0804878a <+194>: test   %eax,%eax
0x0804878c <+196>: je     0x80487ac
```

### Explanation

Linux encodes the child's exit status inside an integer.

Masking with

```asm
and $0x7f
```

extracts the signal number.

If the result is **0**, the child terminated normally.

Equivalent C:

```c
if ((status & 0x7f) == 0)
{
    // child exited normally
}
```

---

# 13. Was the Child Stopped by a Signal?

```asm
0x0804878e <+198>: mov    0x1c(%esp),%eax
0x08048792 <+202>: mov    %eax,0xa4(%esp)

0x08048799 <+209>: mov    0xa4(%esp),%eax
0x080487a0 <+216>: and    $0x7f,%eax
0x080487a3 <+219>: add    $0x1,%eax
0x080487a6 <+222>: sar    %al
0x080487a8 <+224>: test   %al,%al
0x080487aa <+226>: jle    0x80487ba
```

### Explanation

This is compiler-generated code implementing one of the standard Linux wait macros.

It determines whether the child is currently **stopped** (for example after executing `PTRACE_TRACEME`).

If the child is stopped, execution continues.

Otherwise, the parent assumes something went wrong.

Equivalent C (conceptually):

```c
if (!WIFSTOPPED(status))
{
    ...
}
```

You don't need to memorize the bit manipulations—the important point is that the compiler is checking the child's execution state.

---

# 14. Child Finished Too Early

```asm
0x080487ac <+228>: movl   $0x804891d,(%esp)
0x080487b3 <+235>: call   puts@plt
0x080487b8 <+240>: jmp    0x804881a
```

### Explanation

If the child exited instead of stopping, print an error message and terminate.

Equivalent C:

```c
puts("child exited");

return 0;
```

(The exact string isn't important here.)

---

# 15. Inspect the Child's Registers

```asm
0x080487ba <+242>: movl   $0x0,0xc(%esp)
0x080487c2 <+250>: movl   $0x2c,0x8(%esp)
0x080487ca <+258>: mov    0xac(%esp),%eax
0x080487d1 <+265>: mov    %eax,0x4(%esp)
0x080487d5 <+269>: movl   $0x3,(%esp)

0x080487dc <+276>: call   ptrace@plt
```

### Explanation

The parent calls

```c
ptrace(
    PTRACE_PEEKUSER,
    child_pid,
    44,
    NULL
);
```

where

```
PTRACE_PEEKUSER = 3
```

and

```
44
```

is an offset inside the child's USER structure.

On 32-bit Linux, offset **44** corresponds to the **EAX register**.

So the parent is reading the child's current value of **EAX**.

Equivalent C:

```c
ptrace_result =
    ptrace(PTRACE_PEEKUSER,
           child_pid,
           44,
           0);
```

---

# 16. Save the Register Value

```asm
0x080487e1 <+281>: mov    %eax,0xa8(%esp)
```

### Explanation

Store the value returned by `ptrace()`.

Equivalent C:

```c
ptrace_result = ptrace(...);
```

---

# 17. Detect execve()

```asm
0x080487e8 <+288>: cmpl   $0xb,0xa8(%esp)
0x080487f0 <+296>: jne    0x8048768
```

### Explanation

Compare EAX with

```
11
```

On 32-bit Linux,

```
11 == __NR_execve
```

which is the syscall number for

```c
execve()
```

If the child is about to execute

```c
execve("/bin/sh")
```

then

```
EAX == 11
```

The parent immediately detects it.

Equivalent C:

```c
if (ptrace_result == 11)
{
    ...
}
```

---

# 18. Kill the Child

```asm
0x080487f6 <+302>: movl   $0x8048931,(%esp)
0x080487fd <+309>: call   puts@plt

0x08048802 <+314>: movl   $0x9,0x4(%esp)
0x0804880a <+322>: mov    0xac(%esp),%eax
0x08048811 <+329>: mov    %eax,(%esp)

0x08048814 <+332>: call   kill@plt
```

### Explanation

If the child attempts to execute `execve()`, the parent:

1. Prints a warning message.
2. Sends **SIGKILL (9)** to the child.

Equivalent C:

```c
puts("no exec() for you!");

kill(child_pid, SIGKILL);
```

---

# 19. Function Epilogue

```asm
0x0804881a <+338>: mov    $0x0,%eax
0x0804881f <+343>: lea    -0x8(%ebp),%esp
0x08048822 <+346>: pop    %ebx
0x08048823 <+347>: pop    %edi
0x08048824 <+348>: pop    %ebp
0x08048825 <+349>: ret
```

### Explanation

Restore the saved registers, destroy the stack frame, and return.

Equivalent C:

```c
return 0;
```