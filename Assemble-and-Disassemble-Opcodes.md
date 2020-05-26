# `roppy.asm.assembler` - Assemble and disassemble opcodes easily

Powered by capstone and keystone, `roppy` let you assemble and disassemble opcodes saving you a lot of time.

## Module members

Supported architectures: `i386` and `amd64`

#### `assemble(opcode: string, arch: str)`

This will assemble the given `opcode(s)` with respect to the architecture and returns hex bytes.

```py
>>> from roppy import *
>>> sc = '''
...        xor    eax,eax
...        push   eax
...        push   0x68732f2f
...        push   0x6e69622f
...        mov    ebx,esp
...        push   eax
...        push   ebx
...        mov    ecx, esp
...        mov    al, 0xb
...        int    $0x80
...      '''
>>> 
>>> arch = "i386"
>>> assemble(sc, arch)
b'1\xc0Ph//shh/bin\x89\xe3PS\x89\xe1\xb0\x0b'
>>> arch = "amd64"
>>> CODE = '''
...      xor rax, rax
...      push rax
...      xor rdx, rdx
...      xor rsi, rsi
...      movabs rbx, 0x68732f2f6e69622f
...      push rbx
...      push rsp
...      pop rdi
...      mov al, 0x3b
...      syscall
... '''
>>> print(assemble(CODE, arch))
b'H1\xc0PH1\xd2H1\xf6H\xbb/bin//shST_\xb0;\x0f\x05'
```

#### `disassemble(hex_bytes: bytes, arch)`

This will disassemble the given hex bytes and print the opcode.

```py
>>> CODE = b'1\xc0Ph//shh/bin\x89\xe3PS\x89\xe1\xb0\x0b'
>>> print(disasm(CODE, arch, 0x4000))
0x4000:	xor	eax, eax
0x4002:	push	eax
0x4003:	push	0x68732f2f
0x4008:	push	0x6e69622f
0x400d:	mov	ebx, esp
0x400f:	push	eax
0x4010:	push	ebx
0x4011:	mov	ecx, esp
0x4013:	mov	al, 0xb
0x4014: int     0x80
>>>
>>> CODE = b'\x48\x31\xc0\x50\x48\x31\xd2\x48\x31\xf6\x48\xbb\x2f\x62\x69\x6e\x2f\x2f\x73\x68\x53\x54\x5f\xb0\x3b\x0f\x05'
>>> print(disasm(CODE, arch, 0x4000))
0x4000:	xor	rax, rax
0x4003:	push	rax
0x4004:	xor	rdx, rdx
0x4007:	xor	rsi, rsi
0x400a:	movabs	rbx, 0x68732f2f6e69622f
0x4014:	push	rbx
0x4015:	push	rsp
0x4016:	pop	rdi
0x4017:	mov	al, 0x3b
0x4019:	syscall	
>>> 
```

 