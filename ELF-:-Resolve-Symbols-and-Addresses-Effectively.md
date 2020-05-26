# `roppy.loaders.elf` - Resolve Symbols and Addresses Effectively

`roppy.loaders.elf` is based on `pyelftools` which helps you resolve symbols, functions, sections or any strings present in the ELF file.

## Module Members

### class `roppy.loaders.elf.ELF(fpath: str)`

This will encapsulates the ELF class.
```py
>>> elf = ELF("chall")
[*] Analyzing /home/robin/Pwning/rop/ret2libc/chall
```

#### `address`

This will return the base address of the binary. You can also change the base address of the ELF.

```py
>>> elf.address
134512640
>>> elf.address = 0
>>> elf.address
0
>>> elf.got("read")
```

#### `function(func_name: str)`

It resolves the addresses of the all the functions and returns the address defined by `func_name`.

```py
>>> elf.function
<bound method ELF.function of <roppy.loaders.elf.ELF object at 0x7fe441ccdb80>>
>>> elf.function("main")
134513753
>>> hex(elf.function("main"))
'0x8048459'
>>> elf.function()
{'deregister_tm_clones': 134513536, 'register_tm_clones': 134513584, '__do_global_dtors_aux': 134513648, 'frame_dummy': 134513680, '__libc_csu_fini': 134513904, '__x86.get_pc_thunk.bx': 134513520, '_fini': 134513908, 'noob_function': 134513723, '__libc_csu_init': 134513808, '_start': 134513472, 'main': 134513753, '_init': 134513352}
```

#### `symbols(symbol_name: str)`

This will resolve the addresses of all the available symbols in the binary and returns the address of the function defined by `symbol_name`.

```py
>>> elf.symbol
<bound method ELF.symbol of <roppy.loaders.elf.ELF object at 0x7fe441ccdb80>>
>>> elf.symbol("_DYNAMIC")
134520596
>>> hex(elf.symbol("_DYNAMIC"))
'0x8049f14'
>>> elf.symbol()
{'_IO_stdin_used': 134513932, '': 134520864, '__JCR_LIST__': 134520592, 'completed.7209': 134520864, '__do_global_dtors_aux_fini_array_entry': 134520588, '__frame_dummy_init_array_entry': 134520584, '__FRAME_END__': 134514236, '__JCR_END__': 134520592, '__init_array_end': 134520588, '_DYNAMIC': 134520596, '__init_array_start': 134520584, '__GNU_EH_FRAME_HDR': 134513952, '_GLOBAL_OFFSET_TABLE_': 134520832, 'data_start': 134520856, '_edata': 134520864, '__data_start': 134520856, '__dso_handle': 134520860, '_end': 134520868, '_fp_hw': 134513928, '__bss_start': 134520864, '__TMC_END__': 134520864}
```

#### `section(name: str)`

This resolves the address of the given section and return it's address.
```py
>>> elf.section
<bound method ELF.section of <roppy.loaders.elf.ELF object at 0x7fd444c4bb80>>
>>> elf.section(".bss")
134520864
>>> hex(elf.section(".bss"))
'0x804a020'
>>> elf.section()
{'': 0, '.interp': 134512980, '.note.ABI-tag': 134513000, '.note.gnu.build-id': 134513032, '.gnu.hash': 134513068, '.dynsym': 134513100, '.dynstr': 134513196, '.gnu.version': 134513276, '.gnu.version_r': 134513288, '.rel.dyn': 134513320, '.rel.plt': 134513328, '.init': 134513352, '.plt': 134513392, '.plt.got': 134513456, '.text': 134513472, '.fini': 134513908, '.rodata': 134513928, '.eh_frame_hdr': 134513952, '.eh_frame': 134514004, '.init_array': 134520584, '.fini_array': 134520588, '.jcr': 134520592, '.dynamic': 134520596, '.got': 134520828, '.got.plt': 134520832, '.data': 134520856, '.bss': 134520864, '.comment': 0, '.shstrtab': 0, '.symtab': 0, '.strtab': 0}
```


#### `got(func_name: str)`

This lookup the Global offset Table and returns the address of the given function defined by `func_name`.
```py
>>> elf.got
<bound method ELF.got of <roppy.loaders.elf.ELF object at 0x7f223bc1ab80>>
>>> elf.got("read")
134520844
>>> hex(elf.got("read"))
'0x804a00c'
>>> elf.got()
{'read': 134520844, '__libc_start_main': 134520848, 'write': 134520852}
```

#### `plt(func_name: str)`


This lookup the Procedural Linkage Table and returns the address of the given function defined by `func_name`.

```py
>>> elf.plt
<bound method ELF.plt of <roppy.loaders.elf.ELF object at 0x7f223bc1ab80>>
>>> elf.plt("read")
134513408
>>> hex(elf.plt("read"))
'0x8048300'
>>> elf.plt()
{'read': 134513408, '__libc_start_main': 134513424, 'write': 134513440}
```

#### `search(string: bytes)` 

This will search for `string` in the ELF file and if found it'll return the address.

```py
>>> elf = ELF("/lib/i386-linux-gnu/libc.so.6")
[*] Analyzing /lib/i386-linux-gnu/libc.so.6
>>> elf.search(b"/bin/sh\x00")
1647442
>>> hex(elf.search(b"/bin/sh\x00"))
'0x192352'
```

