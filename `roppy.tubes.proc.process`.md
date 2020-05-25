# `roppy.tubes.proc.process - Spawning local process

`roppy` allows you to spawn a local process and interact with it using `roppy.tubes.tube` which will allow you to send and receive the data.

# `process(command, env=None, cwd=None, timeout=None, stdin=PIPE, stdout=PTY, stderr=STDOUT, preexec_fn = lambda: None, raw= True, closed_fds=True)`

```py
>>> p = process("/bin/bash")
[*] Successfully started process. PID - 33818
```
This will spawn a process and PIPE it to the file descriptors which then can be used to PIPE and interact with it.

# Sending and Receiving data

### `send(data, timeout)`
To send data to the spawned process, we can use `send()`:-
> Note: by default it'll print the data which was sent.

```py
>>> p.send("echo hello world")
b'echo hello world'
```

### `recv(size, timeout)`

To receive the data from the process, we can use `recv(n)` where n has a default value of 4096.
```py
>>> p.recv(10)
b'hello worl'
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
b'Pwning'
```

### `recvuntil(delim, timeout)` 

Given a delimiter, it'll receive the data unless it's found. This is useful when you want to receive until a pattern gets encountered.

```py
>>> p.recvuntil("W")
b'Hello W'
>>> p.recv()
b'orld\n'
```

### `sendafter(delim, data, timout)`

This will send the as is unless the delim is found.

### `sendlineafter(delim, data, timeout)`

This will send the given data by appending CRLF - `\n`, it'll be sent after the given delim is found.

### `interactve(timeout)` - Interact with the process

This will allow you to interact with the process by spawning a terminal like interface and sending the data and receiving the data simultaneously.

```py
>>> p.interactive()
[*] Switching to Interactive mode.
$ id
uid=1000(roppy) gid=1000(roppy) groups=1000(roppy)
$ ls
 capstone	    Downloads   Pictures		  pwndocker    Videos
$ exit
[*] Got EOF while reading in interactive
$ 
[*] Got EOF while reading in interactive
```

