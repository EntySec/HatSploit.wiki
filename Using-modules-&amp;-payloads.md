* module - usable part of HatSploit Framework that can be anything from just auxiliary scanner to exploit.
* payload - something that should be sent to target after exploitation, payloads used with modules through `PAYLOAD` option.

For learning how to write HatSploit module: [[Writing modules]]

For learning how to write HatSploit payload: [[Writing payloads]]

## Using modules

For using modules HatSploit has its own command with pretty simple usage.

```
...

(hsf)> use
Usage: use <module>
(hfs)>

...
```

Also for getting module information HatSploit uses `info` command. In this guide we will use `auxiliary/multi/scanner/port_scanner` module as an example.

```
...

(hsf)> info auxiliary/multi/scanner/port_scanner
[i] Module information:
 
         Name: Port Scanner
       Module: auxiliary/multi/scanner/port_scanner
      Authors: Ivan Nikolsky (enty8080)
  Description: Scan host for opened ports.
         Risk: low
 
(hsf)> 

...
```

So, let's use it and scan ports on some target.

```
...

(hsf)> use auxiliary/multi/scanner/port_scanner
(hsf: auxiliary: Port Scanner)>

...
```

For showing module options you should use `show options`.

```
...

(hsf: auxiliary: Port Scanner)> show options
 
Module Options (auxiliary/multi/scanner/port_scanner):
 
    Option    Value      Required    Description       
    ------    -----      --------    -----------       
    RANGE     0-65535    yes         Ports to scan.    
    RHOST                yes         Remote host.      
 
(hsf: auxiliary: Port Scanner)> 

...
```

Set required options and start scanning.

```
...

(hsf: auxiliary: Port Scanner)> run
[*] Scanning 127.0.0.1...
[+] 127.0.0.1/65134 - opened
(hsf: auxiliary: Port Scanner)>

...
```