# `roppy.rop.srop` - Create SROP payload

This allows you to create the SROP easily and you only need to give the register and their values.

### `SigreturnFrame(arch)`

This will initialize the `SigreturnFrame` class.
> Only `amd64` and `i386` arch is supported as of now.

```py
>>> from roppy import *
>>> frame = SigreturnFrame(arch="amd64")
```

### `set_regvalue(regs, value)`

This will set the value of a provided register.

```py

>>> frame.set_regvalue("rdi", bin_sh)
>>> frame.set_regvalue("rax", 59)
>>> frame.set_regvalue("rip", syscall)
```

# Supported Registers

* `i386`: ["gs",   "fs",  "es",  "ds",   "edi",  "esi", "ebp", "esp", "ebx",
             "edx",  "ecx", "eax", "JUNK", "JUNK", "eip", "cs",  "eflags",
             "JUNK", "ss",  "floa"]
* `amd64` : ["uc_flags", "&uc", "uc_stack.ss_sp", "uc_stack.ss_flags", "uc_stack.ss_size",
                "r8", "r9", "r10", "r11", "r12", "r13", "r14", "r15", "rdi", "rsi", "rbp",
                "rbx", "rdx", "rax", "rcx", "rsp", "rip", "eflags", "csgsfs", "err", "trapno",
                "oldmask", "cr2", "&fpstate", "__reserved", "sigmask"]