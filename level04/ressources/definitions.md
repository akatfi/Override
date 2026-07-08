### The ret2libc (return-to-libc) method 
The ret2libc (return-to-libc) method is a binary exploitation technique used to bypass Data Execution Prevention (DEP) or No-Execute (NX) bit protections, which prevent attackers from executing custom shellcode on the stack.  Instead of injecting code, attackers overwrite a function's return address to redirect execution to existing functions within the standard C library (libc), such as system() or exit().
### EIP: 
A CPU register that dynamically tracks the address of the instruction currently being processed or about to be processed. 
### Return Address: 
A saved copy of the EIP stored on the stack, used by the RET instruction to restore the EIP after a function finishes. 
### Relationship: 
The return address is essentially a snapshot of the EIP at the time of the call, allowing the program to resume execution at the correct location after the called function completes. 