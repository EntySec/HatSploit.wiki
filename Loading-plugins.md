plugin - loadable part of HatSploit, that allows you to add new functions to main interface.

For learning how to write HatSploit plugin: [[ Writing plugins ]]

## Load plugin

First, we'll try to load first HatSploit fun plugin - `cowsay`.

**NOTE:** For loading plugins you should use `load` command.

```
...

(hsf)> load
Usage: load <plugin>
(hsf)>

...
```

After loading `cowsay` plugin, this cow will appear.

```
...
...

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

...
```

Also, after this, new command will be added to main interface.

```
Cowsay Commands:
 
    Command    Description                
    -------    -----------                
    cowsay     Ask cow to say message.
```

## Unload plugin

Also, to free space, you can unload loaded plugin, just use `unload` command.

```
...

(hsf)> unload cowsay
[*] Unloading cowsay plugin...
[+] Successfully unloaded cowsay plugin!
(hsf)>

...
```