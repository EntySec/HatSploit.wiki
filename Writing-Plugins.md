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

You can remove `commands` section if you do not want your plugin to bring new commands to HatSploit main interface.

`hatsploit.base.plugin` is a part of HatSploit Python API - [[HatSploit Python API]]

## About Adding Commands

If you want your plugin to add the new command(s) then you should name your command like the function that will be executed after the command entered.

```python
commands = {
    'First Commands': {
        'hello': {
            'Description': "Print Hello, world!",
            'Usage': "Usage: hello",
            'MinArgs': 1
        }
    }
}

def hello(self):
    self.output_success("Hello, world!")
```