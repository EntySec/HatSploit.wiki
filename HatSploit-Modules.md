## About Modules

HatSploit modules are like the weapons. Just imagine a gun, just a regular gun and the HatSploit module represents this gun. It shots to the computer system's vulnerable place with the payload for instance. Modules can be different, for example scanners, exploits, post-exploitation tools. By the way, their main purpose it to provide an arsenal of cybersecurity guns.

HatSploit modules can be listed by invoking `modules` command.

HatSploit modules has their **options** that can be listed using `options` command, each option can be set using `set` command. By invoking `use` command with the module name or number from list you will be able to switch to the specified module. For instance, you can list modules and then select one of them:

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

(hsf)> use 0
(hsf: auxiliary: ADB Installation Checker)>
```

Then invoking `options` may help you find option that is not set or misconfigured and `set` might help you to set them:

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