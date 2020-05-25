# `roppy.tubes.sock.remote` - Connect to server and Interact

`roppy` allows you to connect to a server and interact with it using `roppy.tubes.tube` which will allow you to send and receive the data.

### `remote(host: str, port: int)`

```py
>>> p = remote("localhost", 31337)
```
This will spawn a process and PIPE it to the file descriptors which then can be used to PIPE and interact with it.

### `send(data, timeout)`
To send data to the spawned process, we can use `send()`

### `recv(size, timeout)`

To receive the data from the process, we can use `recv(n)` where n has a default value of 4096.
```py
>>> p.recv()
 b'Address: 0x7ffd4f1f11c0''
```

### `sendline(data, timeout)`

This will send the data by appending a CRLF - `\n`, making the data sent as a line.

```py
>>> p.sendline("echo Pwning")
```

### `recvline(timeout)` data

This will receive the data until a CRLF-'\n' is encountered. 
```py
>>> p.recvline()
b'Address: 0x7ffd4f1f11c0'
```
### `recvuntil(delim, timeout)` 

Given a delimiter, it'll receive the data unless it's found. This is useful when you want to receive until a pattern gets encountered.

### `sendafter(delim, data, timout)`

This will send the as is unless the delim is found.

### `sendlineafter(delim, data, timeout)`

This will send the given data by appending CRLF - `\n`, it'll be sent after the given delim is found.

### `interactve(timeout)` - Interact with the process

This will allow you to interact with the process by spawning a terminal like interface and sending the data and receiving the data simultaneously.

```py
>>> p.interactive()
[*] Switching to Interactive mode.
Address: 0x7ffe57c0c9b0
Echo: $ helloworld
You said: helloworld
$ 
[*] Got EOF while reading in interactive
```

