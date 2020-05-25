# `roppy.misc.packing` - Packing and Unpacking Values

This allows you to pack integers which will be interpreted as packed binary data.

## 32 bit integer

#### Packing

```py
>>> p32(0xdeadbeef)
b'\xef\xbe\xad\xde'
```

### Unpacking 

```py
>>> data = p32(0xdeadbeef)
>>> data
b'\xef\xbe\xad\xde'
>>> u32(data)
3735928559
>>> hex(u32(data))
'0xdeadbeef'
```

## 64 bit

Packing and Unpacking 64 bit integers

#### Packing

```py
>>> data = p64(0xdeadbeef)
>>> data
b'\xef\xbe\xad\xde\x00\x00\x00\x00'
```

#### Unpacking

```py
>>> u64(data)
3735928559
>>> hex(u64(data))
'0xdeadbeef'
```

## Packing and Unpacking 8 and 16 byte integers

* `p8` : Pack 8 byte integer
* `u8` : Unpack 8 byte integer
* `p16` : Pack 16 byte integer
* `u16` : Unpack 16 byte integer

```py
>>> data = p8(0x13)
>>> data
b'\x13'
>>> u8(data)
19
>>> data = p16(0x132)
```