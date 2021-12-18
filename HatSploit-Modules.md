## About Modules

HatSploit modules can be scanners, exploits, and other methods of attack, they can be simply used from HatSploit to exploit for example vulnerability in a camera, router, or some computer system.

For example, `exploit/unix/nostromo/remote_code_execution` module exploits a vulnerability in Nostromo http server or `auxiliary/multi/scanner/port_scanner` module just scans a specified host for opened ports.

For learning how to write HatSploit modules: [[Writing Modules]]

## Use Module

For using modules, HatSploit has its own `use` command with pretty simple usage.

```
(hsf)> use
Usage: use <module|number>
(hfs)>
```

**NOTE:** You can use the module by its number from `search` or `show` lists.

Also, to get module information, HatSploit uses the `info` command. In this guide, we will use the `auxiliary/multi/scanner/port_scanner` module as an example.

```
(hsf)> info auxiliary/multi/scanner/port_scanner
[i] Module information:
 
         Name: Port Scanner
       Module: auxiliary/multi/scanner/port_scanner
      Authors: Ivan Nikolsky (enty8080)
  Description: Scan host for opened ports.
         Rank: low
 
(hsf)> 
```

Possible module information can contain these sections:

* `Name` - module name.
* `Module` - module path.
* `Authors` - module authors.
* `Description` - module description.
* `Comments` - module comments. (**optional**)
* `Rank` - module rank. (low, medium, high)

So, let's use it and scan ports on some target.

```
(hsf)> use auxiliary/multi/scanner/port_scanner
(hsf: auxiliary: Port Scanner)>
```

HatSploit module has options, and they can be set using the `set` command. For getting a list of module options, you can use the `show options` command.

```
(hsf: auxiliary: Port Scanner)> show options
 
Module Options (auxiliary/multi/scanner/port_scanner):
 
    Option    Value      Required    Description       
    ------    -----      --------    -----------       
    RANGE     0-65535    yes         Ports to scan.    
    RHOST                yes         Remote host.      
 
(hsf: auxiliary: Port Scanner)> set rhost 127.0.0.1
```

**NOTE:** If you want to set a file with values, use `file:<path>`. For example `set rhost file:/tmp/hosts`.

Set required options and start scanning. For running module HatSploit has the command `run`, also you can run the module in the background with `run -j`.

```
(hsf: auxiliary: Port Scanner)> run

[*] Scanning 127.0.0.1...
[+] 127.0.0.1/65134 - opened
[+] Auxiliary module completed!
(hsf: auxiliary: Port Scanner)>
```

## Modules with Payloads

HatSploit module can contain a payload, for example, to send it to the target after successful exploitation.

Learn about payloads and how to use them in modules here - [[HatSploit Payloads]]