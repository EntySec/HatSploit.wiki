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

Manage modules databases.

```
Usage: modules_db <option> [arguments]

  -l, --list                        List all connected modules databases.
  -d, --disconnect <name>           Disconnect specified modules database.
  -c, --connect <name> <path>       Connect new modules database.
  -b, --build <path> <output_path>  Build modules database from modules path.
```

### `payloads_db`

Manage payloads databases.

```
Usage: payloads_db <option> [arguments]

  -l, --list                        List all connected payloads databases.
  -d, --disconnect <name>           Disconnect specified payloads database.
  -c, --connect <name> <path>       Connect new payloads database.
  -b, --build <path> <output_path>  Build payloads database from payloads path.
```

### `plugins_db`

Manage plugins databases.

```
Usage: plugins_db <option> [arguments]

  -l, --list                        List all connected plugins databases.
  -d, --disconnect <name>           Disconnect specified plugins database.
  -c, --connect <name> <path>       Connect new plugins database.
  -b, --build <path> <output_path>  Build plugins database from plugins path.
```