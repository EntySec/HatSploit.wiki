What is a HatSploit plugin? - [[HatSploit Plugins]]

## Writing Plugin

So, it's pretty easy to start writing the HatSploit plugin. First, you need to know that the base plugins are placed in `hatsploit/plugins`, but if you do not want to make it base, you can write your own plugin database and connect it in HatSploit. (Learn about databases - [[Databases Management]])

## Plugin Template

```python
#!/usr/bin/env python3

#
# This plugin requires HatSploit: https://hatsploit.netlify.app
# Current source: https://github.com/EntySec/HatSploit
#

from hatsploit.lib.plugin import Plugin


class HatSploitPlugin(Plugin):
    def __init__(self):
        super().__init__()

        self.details = {
            'Name': "",
            'Plugin': "",
            'Authors': [
                ''
            ],
            'Description': ""
        }

        self.commands = { # add new command
            '': { # new command category
                '': { # new command name
                    'Description': "",
                    'Usage': "",
                    'MinArgs': 1
                }
            }
        }

    def load(self):
        pass
```

**NOTE:** `hatsploit.lib.plugin` is a part of HatSploit Python API - [[HatSploit Python API]]

## Plugin Rules

You can remove the `commands` section if you do not want your plugin to bring new commands to HatSploit main interface.

## About Adding Commands

If you want your plugin to bring any new commands to HatSploit main interface you can add them to the `commands` variable, you can add an unlimited count of commands if you want. Commands have category and name, so you can not add two similar commands to custom categories. Commands being declared like this:

```python
commands = {
    'command1': {
        'Description': "Module command1.",
        'Usage': "command1 <option>",
        'MinArgs': 1,
        'Options': {
            '-o': ['<argument>', "Just option."]
        }
    },
    'command2': {
        'Description': "Module command2.",
        'Usage': "",
        'MinArgs': 0
    }
}
```

And in the module's code, you should create functions:

```python
def command1(self, argc, argv):
    if argv[1] == '-o':
        print("Option argument given: " + argv[2])

def command2(self, argc, argv):
    print("No args required.")
```

Command requires these values to be set:

* **Description** - Command description.
* **Usage** - Command usage to display.
* **MinArgs** - Minimum count of arguments needed by commands.
* **Options** - (**optional**) Command options configuration.