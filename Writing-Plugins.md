What is a HatSploit plugin? - [[HatSploit Plugins]]

## Writing Plugin

So, it's pretty easy to start writing the HatSploit plugin. First, you need to know that the base plugins are placed in `hatsploit/plugins`, but if you do not want to make it base, you can write your own plugins database and connect it in HatSploit. (Learn about databases - [[Databases Management]])

## Plugin Template

```python
#!/usr/bin/env python3

#
# This plugin requires HatSploit: https://hatsploit.netlify.app
# Current source: https://github.com/EntySec/HatSploit
#

from hatsploit.base.plugin import Plugin


class HatSploitPlugin(Plugin):
    details = {
        'Name': "",
        'Authors': [
            ''
        ],
        'Description': "",
        'Comments': [
            ''
        ]
    }

    commands = { # add new command
        '': { # new command category
            '': { # new command name
                'Description': "",
                'Usage': "",
                'MinArgs': 1
            }
        }
    }

    def run(self):
        # do something on loading stage
```

**NOTE:** `hatsploit.base.plugin` is a part of HatSploit Python API - [[HatSploit Python API]]

## Plugin Rules

You can remove the `commands` section if you do not want your plugin to bring new commands to HatSploit main interface.

## About Adding Commands

If you want your plugin to bring any new commands to HatSploit main interface you can add them to the `commands` variable, you can add an unlimited count of commands if you want. Commands have category and name, so you can not add two similar commands to custom categories. Commands being declared like this:

```python
commands = {
    'category1': {
        'command1': {
            'Description': "Command1 from Category1.",
            'Usage': "command1 <something>",
            'MinArgs': 1
        }
    },
    'category2': {
        'command2': {
            'Description': "Command2 from Category2.",
            'Usage': "",
            'MinArgs': 0
        }
    }
}
```

And in the plugin's code, you should create functions:

```python
def command1(self, argc, argv):
    print("Argument given: " + argv[0])

def command1(self, argc, argv):
    print("No args required.")
```

Command requires these values to be set:

* **Description** - Command description.
* **Usage** - Command usage to display in **MinArgs** not full.
* **MinArgs** - Minimum count of arguments needed by commands.