This is a HatSploit interface commands reference. Here you can find all commands, their usages and syntax.

* [Core Commands](#Core-Commands)
* [Database Commands](#Database-Commands)
* [Developer Commands](#Developer-Commands)
* [Jobs Commands](#Jobs-Commands)
* [Module Commands](#Module-Commands)
* [Plugin Commands](#Plugin-Commands)
* [Sessions Commands](#Sessions-Commands)

## Core Commands

[`clear`](#clear) | [`exit`](#exit) | [`help`](#help) | [`search`](#search) | [`show`](#show)

### `clear`

Clear terminal window.

```
Usage: clear
```

### `exit`

Exit HatSploit Framework.

```
Usage: exit [option]

  -h, --help   Show this help message.
  -f, --force  Force exit, ignoring active jobs.
```

### `help`

Show available commands.

```
Usage: help
```

### `search`

Search payloads, modules and plugins.

```
Usage: search [option] [<keyword>]

  -w, --where [payloads|modules|plugins]  Select where search.
```

## Database Commands

[`modules_db`](#modules_db) | [`payloads_db`](#payloads_db) | [`plugins_db`](#plugins_db)

### `modules_db`

Manage module databases.

```
Usage: modules_db <option> [arguments]

  -l, --list                        List all connected module databases.
  -d, --disconnect <name>           Disconnect specified module database.
  -c, --connect <name> <path>       Connect new module database.
  -b, --build <path> <output_path>  Build module database from modules path.
```

### `payloads_db`

Manage payload databases.

```
Usage: payloads_db <option> [arguments]

  -l, --list                        List all connected payload databases.
  -d, --disconnect <name>           Disconnect specified payload database.
  -c, --connect <name> <path>       Connect new payload database.
  -b, --build <path> <output_path>  Build payload database from payloads path.
```

### `plugins_db`

Manage plugin databases.

```
Usage: plugins_db <option> [arguments]

  -l, --list                        List all connected plugin databases.
  -d, --disconnect <name>           Disconnect specified plugin database.
  -c, --connect <name> <path>       Connect new plugin database.
  -b, --build <path> <output_path>  Build plugin database from plugins path.
```