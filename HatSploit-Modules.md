For learning how to write HatSploit modules: [[Writing Modules]]

## Use Module

For using modules, HatSploit has its own `use` command with pretty simple usage.

```
(hsf)> use
Usage: use <module>
(hfs)>
```

Also, for getting module information, HatSploit uses `info` command. In this guide, we will use `auxiliary/multi/scanner/port_scanner` module as an example.

```
(hsf)> info auxiliary/multi/scanner/port_scanner
[i] Module information:
 
         Name: Port Scanner
       Module: auxiliary/multi/scanner/port_scanner
      Authors: Ivan Nikolsky (enty8080)
  Description: Scan host for opened ports.
         Risk: low
 
(hsf)> 
```

Possible module information can contain these sections:

* `Name` - module name.
* `Module` - module path.
* `Authors` - module authors.
* `Description` - module description.
* `Comments` - module comments. (**optional**)
* `Risk` - module risk. (low, medium, high)

So, let's use it and scan ports on some target.

```
(hsf)> use auxiliary/multi/scanner/port_scanner
(hsf: auxiliary: Port Scanner)>
```

For getting a list of module options, you can use `show options`.

```
(hsf: auxiliary: Port Scanner)> show options
 
Module Options (auxiliary/multi/scanner/port_scanner):
 
    Option    Value      Required    Description       
    ------    -----      --------    -----------       
    RANGE     0-65535    yes         Ports to scan.    
    RHOST                yes         Remote host.      
 
(hsf: auxiliary: Port Scanner)> 
```

Set required options and start scanning. For running module HatSploit has command `run`, also you can run module in background with `run -j`.

```
(hsf: auxiliary: Port Scanner)> run
[*] Scanning 127.0.0.1...
[+] 127.0.0.1/65134 - opened
(hsf: auxiliary: Port Scanner)>
```