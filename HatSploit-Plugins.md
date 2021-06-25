For learning how to write HatSploit plugins: [[Writing Plugins]]

## About Plugins

HatSploit plugins are intended to customise main interface and add new commands to it.

## Load Plugin

First, we'll try to load the first HatSploit fun plugin - `cowsay`. For this purpose, HatSploit has its own `load` command with pretty simple usage.

```
(hsf)> load
Usage: load <plugin>
(hsf)>
```

After loading `cowsay` plugin, this cow will appear.

```
(hsf)> load cowsay
[*] Loading cowsay plugin...
 ________________
< Cow here, moo! >
 ----------------
         \   ^__^ 
          \  (oo)\_______
             (__)\       )\/\
                 ||----w |
                 ||     ||
        
[i] Use cowsay to call me.
[+] Successfully loaded cowsay plugin!
(hsf)> help
```

Also, after this, new command will be added to the main HatSploit interface.

```
Cowsay Commands:
 
    Command    Description                
    -------    -----------                
    cowsay     Ask cow to say message.
```

## Unload Plugin

To free space, you can unload loaded plugin, just use `unload` command.

```
(hsf)> unload cowsay
[*] Unloading cowsay plugin...
[+] Successfully unloaded cowsay plugin!
(hsf)>
```