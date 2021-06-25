There are three types of databases in the HatSploit Framework.

* **2.** Modules database - database containing information about modules.
* **3.** Payloads database - database containing information about payloads.
* **1.** Plugins database - database containing information about plugins.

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
Connected Modules Databases:
 
    Number    Name        Path                                                                            
    ------    ----        ----                                                                            
    0         stdalone    /usr/local/lib/python3.9/site-packages/hatsploit/base/../db/stdalone_modules.json
```

### Disconnecting Modules Database

To disconnect specified modules database, use `modules_db -d <name>`

### Connecting Modules Database

To connect specified modules database, use `modules_db -c <name> <path>`

### Building Modules Database

To build a modules database, you should use `modules_db -b <path> <output_path>`, where `<path>` is the path to the directory containing your modules (like `hatsploit/modules`) and `<output_path>` is the path output generated module to.

```
(hsf)> modules_db -b /Users/enty8080/modules /Users/enty8080/modules.json
[*] Generating database from /Users/enty8080/modules...
[+] Generated database saved to /Users/enty8080/modules.json!
(hsf)>
```

