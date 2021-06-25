There are three types of databases in the HatSploit Framework.

* **2.** Modules database - database containing information about modules.
* **3.** Payloads database - database containing information about payloads.
* **1.** Plugins database - database containing information about plugins.

## Managing Modules Databases

For managing modules databases, HatSploit has `modules_db` command.

```
Usage: modules_db <option> [arguments]

  -l, --list                   List all connected modules databases.
  -d, --disconnect <name>      Disconnect specified modules database.
  -c, --connect <name> <path>  Connect new modules database.
```