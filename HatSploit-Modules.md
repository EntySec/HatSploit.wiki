## About Modules

HatSploit modules are like weapons. Just imagine a "gun", just a regular "gun" and the HatSploit module represents this "gun". Thats it, module shots to the computer system's vulnerable place. Modules can be different, for example scanners, exploits, post-exploitation tools. By the way, their main purpose is to provide an arsenal of cybersecurity guns.

You can list modules with `modules` and then select one of them:

```
(hsf)> modules

Modules (modules):

    Number    Category     Module                                                      Rank      Name
    ------    --------     ------                                                      ----      ----
    0         auxiliary    auxiliary/android/checker/check_adb_installation            low       ADB Installation Checker
    1         auxiliary    auxiliary/apple_ios/checker/jailbroken_or_not               low       Jailbreak Installation Checker
    2         auxiliary    auxiliary/generic/generator/payload                         low       Generic Payload Generator
    3         auxiliary    auxiliary/generic/scanner/directory_scanner                 medium    WEB Directory Scanner
    4         auxiliary    auxiliary/generic/scanner/port_scanner                      low       Port Scanner
    5         exploit      exploit/android/adb/remote_code_execution                   high      Android ADB Remote Code Execution
    6         exploit      exploit/apple_ios/safari/webkit_filter_dos                  high      iOS Safari WebKit Filter DoS
...
```

By invoking `use` command with the module name or number from list you will be able to switch to the specified module:

```
(hsf)> use 0
(hsf: auxiliary: ADB Installation Checker)>
```

HatSploit modules have their **options** that can be listed using `options` command, each option can be set using `set` command. So, invoking `options` may help you find option that is not set or misconfigured and `set` might help you to set them:

```
(hsf: auxiliary: ADB Installation Checker)> options
 
Module Options (auxiliary/android/checker/check_adb_installation):
 
    Option    Value    Required    Description     
    ------    -----    --------    -----------     
    HOST               yes         Remote host.    
 
(hsf: auxiliary: ADB Installation Checker)> set host 192.168.1.201
[i] HOST ==> 192.168.1.201
(hsf: auxiliary: ADB Installation Checker)>
```

Final step is executing the attack, it can be done by using `run` command which simply executes the current module:

```
(hsf: auxiliary: ADB Installation Checker)> run
 
[*] Checking 192.168.1.201...
[+] ADB installation found!
[+] Auxiliary module completed!
(hsf: auxiliary: ADB Installation Checker)>
```

## Modules with payloads

This type of modules is like the previous one but with one difference. These modules are no just "guns", but guns with "bullets", they are called **payloads**. Of course payloads can be different and we recommend you to read this article in order to understand what these "bullets" do and why we call them "bullets" - [[HatSploit Payloads]].

Let's select one, for instance `exploit/generic/ssh/server_code_execution` — module which connects to the target over SSH and executes the payload:

```
(hsf)> use exploit/generic/ssh/server_code_execution
(hsf: exploit: SSH Server Code Execution)> options

Module Options (exploit/generic/ssh/server_code_execution):
 
    Option      Value    Required    Description        
    ------      -----    --------    -----------        
    BLINDER     yes      yes         Use Blinder.       
    HOST                 yes         Remote host.       
    PASSWORD             yes         SSH password.      
    PAYLOAD              no          Payload to use.    
    PORT        22       yes         Remote port.       
    USERNAME             yes         SSH username.

(hsf: exploit: SSH Server Code Execution)>
```

So, in this type of module there are some new options added: `BLINDER` and `PAYLOAD`. What are they doing here? Do not panic, it is pretty simple.

* `BLINDER` - Do not send the payload, just raw commands through the module exploitation vector (sender).
* `PAYLOAD` - Set the payload which will be sent to the target after successful exploitation through the exploitation vector (sender).

For example, if you decide not to send payload you should leave `BLINDER` set `yes` and after module executed you will get this result:

```

```