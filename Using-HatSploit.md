So, the main question is - How to start working with HatSploit? We have an answer, this guide is for learning how to use HatSploit.

## First run

First of all you need to run HatSploit. For this, open your terminal and type `hsf`.

After this you will see the Terms of Service message, accept it and continue.

```
[i] --( The HatSploit Terms of Service )--

The HatSploit Framework is designed purely for good and not evil. 

All HatSploit Framework modules are provided for educational purposes. 
Adequate defenses can only be built by researching attack techniques available to malicious actors. 
Using this modules against target systems without prior permission is illegal in most jurisdictions. 
The authors are not liable for any damages from misuse of this information or code.

If you are planning on using HatSploit Framework for malicious purposes that are not authorized by the company 
you are performing assessments for, you are violating the terms of service and license of this Framework. 

By accepting our terms of service, you agree that you will only use this tool for lawful purposes only.

[?] Accept HatSploit Framework Terms of Service? [y/n]
```

**NOTE:** Hit `y` to accept and continue.

After this, HatSploit will ask you to build stdalone databases, that means that HatSploit will load all modules, plugins and payloads and will save them to database. Hit `y` to continue.

```
[?] Do you want to build and connect stdalone databases? [y/n]
```

After all this setup steps completed, the main HatSploit interface appears.

```

  IIIIII     dTb.dTb
    II      4'  v  'B        ____     __
    II      6.     .P       |    \.-``  )
    II      'T;. .;P'       |---``\  _.'
    II       'T; ;P'     .-`'---``_.'
  IIIIII      'YvP'      (__...--``
 
    --=( HatSploit Framework Paranoid v2.0.0
--==--=( Developed by EntySec (https://entysec.netlify.app/)
    --=( 49 modules | 30 payloads | 1 plugins

HatSploit Tip: Run exec to execute system commands
 
(hsf)> 
```

## Using HatSploit commands

HatSploit has a various commands for interacting with its function. Type `help` for list of commands. After getting a list of commands, you will see description for each of them.

```
..snip..

(hsf)> help
 
Core Commands:
 
    Command    Description                              
    -------    -----------                              
    clear      Clear terminal window.                   
    exit       Exit HatSploit Framework.                
    help       Show available commands.                 
    search     Search payloads, modules and plugins.    
    show       Show specified information.

..snip..
```