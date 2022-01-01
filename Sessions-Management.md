HatSploit sessions are handled connections (reverse shells) saved as images in storage. You can send commands to them, close them or interact with them.

For managing sessions, HatSploit has a `sessions` command.

```
Usage: sessions <option> [arguments]

  -l, --list                                              List all opened sessions.
  -i, --interact <session_id>                             Interact with specified session.
  -d, --download <session_id> <remote_file> <local_path>  Download file from session.
  -u, --upload <session_id> <local_file> <remote_path>    Upload file to session.
  -c, --close <session_id>                                Close specified session.
  --auto-interaction [on|off]                             Interact with session after opening.
```

Sessions have an id, platform, type, host, and port. Type can be for example `shell` (simple shell connection). Platforms can be for example `macos` or `windows` or also `apple_ios`. Host and port are connected.

## Opening Session

You cannot open a session manually, you can just use a module that handles a session after execution, for example, `exploit/unix/handler/reverse_tcp`.

```
(hsf: exploit: Reverse TCP Handler)> run

[*] Starting TCP listener on port 8888...
[*] Establishing connection (192.168.2.113:49276 -> 0.0.0.0:8888)...
[*] Sending command payload stage...
[*] Starting TCP listener on port 8888...
[*] Establishing connection (192.168.2.113:49277 -> 0.0.0.0:8888)...
[+] Shell session 0 opened at 2021-12-24 01:38:23 CET!
[+] Exploit module completed!
(hsf: exploit: Reverse TCP Handler)> sessions -l
 
Opened Sessions:
 
    ID    Platform    Architecture    Type     Host             Port    
    --    --------    ------------    ----     ----             ----    
    0     unix        generic         shell    192.168.2.113    8888    
 
(hsf: exploit: Reverse TCP Handler)>
```

## Listing Sessions

For getting a list of all opened sessions, you can use `sessions -l`.

```
(hsf: exploit: Reverse TCP Handler)> sessions -l
 
Opened Sessions:
 
    ID    Platform    Architecture    Type     Host             Port    
    --    --------    ------------    ----     ----             ----    
    0     unix        generic         shell    192.168.2.113    8888    
 
(hsf: exploit: Reverse TCP Handler)>
```

## Closing Session

You can close an opened session just knowing its platform and id. Use `sessions -c <session_id>`.

## Interacting with Session

To interact with session, you can use `sessions -i <session_id>`.

```
(hsf: exploit: Reverse TCP Handler)> sessions -i 0
[*] Interacting with session 0...
[i] Type quit to stop interaction.

sh -i
sh: no job control in this shell
sh-3.2$ whoami
enty8080
sh-3.2$ 
```