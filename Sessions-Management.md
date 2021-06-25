HatSploit sessions are handled connections (reverse shells) saved as images in storage. You can send commands to them, close them or interact with them.

For managing sessions, HatSploit has `sessions` command.

```
Usage: sessions <option> [arguments]

  -l, --list [session_platform]                   List all opened sessions
                                                  [for specified session platform].
  -i, --interact <session_platform> <session_id>  Interact with specified session.
  -c, --close <session_platform> <session_id>     Close specified session.
```

Sessions has type, platform and id. Type can be for example `shell` (simple shell connection). Platform can be for example `macos` or `windows` or also `iphoneos`.

## Opening Session

You cannot open a session manually, you can just use a module that handles a session after execution, for example `unix/stager/reverse_tcp`.

## Listing Sessions

For getting a list of all opened sessions, you can use `sessions -l`.

```
(hsf: exploit: Reverse TCP Stager)> sessions -l
 
Opened Sessions (unix):
 
    ID    Type     Host             Port    
    --    ----     ----             ----    
    0     shell    192.168.2.110    8888    
    1     shell    192.168.2.110    8888    
    2     shell    192.168.2.110    8888    
 
(hsf: exploit: Reverse TCP Stager)> 
```

## Closing Session

You can close an opened session just knowing its platform and id. Use `sessions -c <session_platform> <session_id>`.