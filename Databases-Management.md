There are three types of databases in the HatSploit Framework.

* **2.** Modules database - database containing information about modules.
* **3.** Payloads database - database containing information about payloads.
* **1.** Plugins database - database containing information about plugins.

## Stdalone Databases

HatSploit stdalone databases are databases that contains HatSploit modules, payloads and plugins from this repository (modules - `hatsploit/modules`, payloads - `hatsploit/payloads`, plugins - `hatsploit/plugins`).

HatSploit will ask you to build stdalone databases automatically at startup.

## Managing Modules Databases

For managing modules databases, HatSploit has `modules_db` command.

```
Usage: modules_db <option> [arguments]

  -l, --list                        List all connected modules databases.
  -d, --disconnect <name>           Disconnect specified modules database.
  -c, --connect <name> <path>       Connect new modules database.
  -b, --build <path> <output_path>  Build modules database from modules path.
```

### Listing Modules Databases

For getting a list of modules databases, use `modules_db -l`.

```
(hsf)> modules_db -l

Connected Modules Databases:
 
    Number    Name                Path                                                                            
    ------    ----                ----                                                                            
    0         stdalone_modules    /usr/local/lib/python3.9/site-packages/hatsploit/base/../db/stdalone_modules.json

(hsf)>
```

### Disconnecting Modules Database

To disconnect specified modules database, use `modules_db -d <name>`

### Connecting Modules Database

To connect specified modules database, use `modules_db -c <name> <path>`

### Building Modules Database

To build a modules database, you should use `modules_db -b <path> <output_path>`, where `<path>` is the path to the directory containing your modules (like `hatsploit/modules`) and `<output_path>` is the path output generated module to.

```
(hsf)> modules_db -b /Users/enty8080/modules /Users/enty8080/modules.json
(hsf)> modules_db -c my_modules /Users/enty8080/modules.json
(hsf)> modules_db -l

Connected Modules Databases:

    Number    Name                Path                                                                            
    ------    ----                ----                                                                            
    0         stdalone_modules    /usr/local/lib/python3.9/site-packages/hatsploit/base/../db/stdalone_modules.json
    1         my_modules          /Users/enty8080/modules.json

(hsf)>
```

## Managing Payloads Databases

For managing payloads databases, HatSploit has `payloads_db` command.

```
Usage: payloads_db <option> [arguments]

  -l, --list                        List all connected payloads databases.
  -d, --disconnect <name>           Disconnect specified payloads database.
  -c, --connect <name> <path>       Connect new payloads database.
  -b, --build <path> <output_path>  Build payloads database from payloads path.
```

### Listing Payloads Databases

For getting a list of payloads databases, use `payloads_db -l`.

```
(hsf)> payloads_db -l

Connected Payloads Databases:
 
    Number    Name                 Path                                                                            
    ------    ----                 ----                                                                            
    0         stdalone_payloads    /usr/local/lib/python3.9/site-packages/hatsploit/base/../db/stdalone_payloads.json

(hsf)>
```

### Disconnecting Payloads Database

To disconnect specified payloads database, use `payloads_db -d <name>`

### Connecting Payloads Database

To connect specified payloads database, use `payloads_db -c <name> <path>`

### Building Payloads Database

To build a payloads database, you should use `payloads_db -b <path> <output_path>`, where `<path>` is the path to the directory containing your payloads (like `hatsploit/payloads`) and `<output_path>` is the path output generated module to.

```
(hsf)> payloads_db -b /Users/enty8080/payloads /Users/enty8080/payloads.json
(hsf)> payloads_db -c my_payloads /Users/enty8080/payloads.json
(hsf)> payloads_db -l

Connected Payloads Databases:

    Number    Name                 Path                                                                            
    ------    ----                 ----                                                                            
    0         stdalone_payloads    /usr/local/lib/python3.9/site-packages/hatsploit/base/../db/stdalone_payloads.json
    1         my_payloads          /Users/enty8080/payloads.json

(hsf)>
```

## Managing Plugins Databases

For managing plugins databases, HatSploit has `plugins_db` command.

```
Usage: plugins_db <option> [arguments]

  -l, --list                        List all connected plugins databases.
  -d, --disconnect <name>           Disconnect specified plugins database.
  -c, --connect <name> <path>       Connect new plugins database.
  -b, --build <path> <output_path>  Build plugins database from plugins path.
```

### Listing Plugins Databases

For getting a list of plugins databases, use `plugins_db -l`.

```
(hsf)> plugins_db -l

Connected Plugins Databases:
 
    Number    Name                Path                                                                            
    ------    ----                ----                                                                            
    0         stdalone_plugins    /usr/local/lib/python3.9/site-packages/hatsploit/base/../db/stdalone_plugins.json

(hsf)>
```

### Disconnecting Plugins Database

To disconnect specified plugins database, use `plugins_db -d <name>`

### Connecting Plugins Database

To connect specified plugins database, use `plugins_db -c <name> <path>`

### Building Plugins Database

To build a plugins database, you should use `plugins_db -b <path> <output_path>`, where `<path>` is the path to the directory containing your plugins (like `hatsploit/plugins`) and `<output_path>` is the path output generated module to.

```
(hsf)> plugins_db -b /Users/enty8080/plugins /Users/enty8080/plugins.json
(hsf)> plugins_db -c my_plugins /Users/enty8080/plugins.json
(hsf)> plugins_db -l

Connected Plugins Databases:

    Number    Name                Path                                                                            
    ------    ----                ----                                                                            
    0         stdalone_plugins    /usr/local/lib/python3.9/site-packages/hatsploit/base/../db/stdalone_plugins.json
    1         my_plugins          /Users/enty8080/plugins.json

(hsf)>
```