There are three types of databases in the HatSploit Framework.

* **2.** Module database - database containing information about modules.
* **3.** Payload database - database containing information about payloads.
* **1.** Plugin database - database containing information about plugins.

## Base Databases

HatSploit base databases are databases that contains HatSploit modules, payloads and plugins from this repository (modules - `hatsploit/modules`, payloads - `hatsploit/payloads`, plugins - `hatsploit/plugins`).

HatSploit will ask you to build base databases automatically at startup.

## Managing Module Databases

For managing module databases, HatSploit has a `modules_db` command.

```
Usage: modules_db <option> [arguments]

  -l, --list                        List all connected module databases.
  -d, --disconnect <name>           Disconnect specified module database.
  -c, --connect <name> <path>       Connect new module database.
  -b, --build <path> <output_path>  Build module database from modules path.
```

### Listing Module Databases

For getting a list of module databases, use `modules_db -l`.

```
(hsf)> modules_db -l

Connected Module Databases:
 
    Number    Name       Path                                                                            
    ------    ----       ----                                                                            
    0         modules    /usr/local/lib/python3.9/site-packages/hatsploit/base/../db/modules.json

(hsf)>
```

### Disconnecting Module Database

To disconnect specified module database, use `modules_db -d <name>`

### Connecting Module Database

To connect specified module database, use `modules_db -c <name> <path>`

### Building Module Database

To build a module database, you should use `modules_db -b <path> <output_path>`, where `<path>` is the path to the directory containing your modules (like `hatsploit/modules`) and `<output_path>` is the path output generated module to.

```
(hsf)> modules_db -b /Users/enty8080/modules /Users/enty8080/modules.json
(hsf)> modules_db -c my_modules /Users/enty8080/modules.json
(hsf)> modules_db -l

Connected Module Databases:

    Number    Name           Path                                                                            
    ------    ----           ----                                                                            
    0         modules        /usr/local/lib/python3.9/site-packages/hatsploit/base/../db/modules.json
    1         my_modules     /Users/enty8080/modules.json

(hsf)>
```

## Managing Payload Databases

For managing payload databases, HatSploit has a `payloads_db` command.

```
Usage: payloads_db <option> [arguments]

  -l, --list                        List all connected payload databases.
  -d, --disconnect <name>           Disconnect specified payload database.
  -c, --connect <name> <path>       Connect new payload database.
  -b, --build <path> <output_path>  Build payload database from payloads path.
```

### Listing Payload Databases

For getting a list of payload databases, use `payloads_db -l`.

```
(hsf)> payloads_db -l

Connected Payload Databases:
 
    Number    Name        Path                                                                            
    ------    ----        ----                                                                            
    0         payloads    /usr/local/lib/python3.9/site-packages/hatsploit/base/../db/payloads.json

(hsf)>
```

### Disconnecting Payload Database

To disconnect specified payload database, use `payloads_db -d <name>`

### Connecting Payload Database

To connect specified payload database, use `payloads_db -c <name> <path>`

### Building Payload Database

To build a payload database, you should use `payloads_db -b <path> <output_path>`, where `<path>` is the path to the directory containing your payloads (like `hatsploit/payloads`) and `<output_path>` is the path output generated module to.

```
(hsf)> payloads_db -b /Users/enty8080/payloads /Users/enty8080/payloads.json
(hsf)> payloads_db -c my_payloads /Users/enty8080/payloads.json
(hsf)> payloads_db -l

Connected Payload Databases:

    Number    Name           Path                                                                            
    ------    ----           ----                                                                            
    0         payloads       /usr/local/lib/python3.9/site-packages/hatsploit/base/../db/payloads.json
    1         my_payloads    /Users/enty8080/payloads.json

(hsf)>
```

## Managing Plugin Databases

For managing plugin databases, HatSploit has a `plugins_db` command.

```
Usage: plugins_db <option> [arguments]

  -l, --list                        List all connected plugin databases.
  -d, --disconnect <name>           Disconnect specified plugin database.
  -c, --connect <name> <path>       Connect new plugin database.
  -b, --build <path> <output_path>  Build plugin database from plugins path.
```

### Listing Plugin Databases

For getting a list of plugin databases, use `plugins_db -l`.

```
(hsf)> plugins_db -l

Connected Plugin Databases:
 
    Number    Name       Path                                                                            
    ------    ----       ----                                                                            
    0         plugins    /usr/local/lib/python3.9/site-packages/hatsploit/base/../db/plugins.json

(hsf)>
```

### Disconnecting Plugin Database

To disconnect specified plugin database, use `plugins_db -d <name>`

### Connecting Plugin Database

To connect specified plugin database, use `plugins_db -c <name> <path>`

### Building Plugin Database

To build a plugin database, you should use `plugins_db -b <path> <output_path>`, where `<path>` is the path to the directory containing your plugins (like `hatsploit/plugins`) and `<output_path>` is the path output generated module to.

```
(hsf)> plugins_db -b /Users/enty8080/plugins /Users/enty8080/plugins.json
(hsf)> plugins_db -c my_plugins /Users/enty8080/plugins.json
(hsf)> plugins_db -l

Connected Plugin Databases:

    Number    Name          Path                                                                            
    ------    ----          ----                                                                            
    0         plugins       /usr/local/lib/python3.9/site-packages/hatsploit/base/../db/plugins.json
    1         my_plugins    /Users/enty8080/plugins.json

(hsf)>
```