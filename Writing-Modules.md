What is a HatSploit module? - [[HatSploit Modules]]

## Writing Module

So, it's pretty easy to start writing the HatSploit module. First, you need to know that the base modules are placed in `hatsploit/modules`, but if you do not want to make its base, you can write your own module database and connect it in HatSploit. (Learn about databases - [[Databases Management]])

## Module Template

```python
#!/usr/bin/env python3

#
# This module requires HatSploit: https://hatsploit.netlify.app
# Current source: https://github.com/EntySec/HatSploit
#

from hatsploit.lib.module import Module


class HatSploitModule(Module):
    details = {
        'Name': "",
        'Module': "",
        'Authors': [
            ''
        ],
        'Description': "",
        'Platform': "",
        'Rank': ""
    }

    payload = {
        'Value': "",
        'Categories': None,
        'Architectures': None,
        'Platforms': None,
        'Types': None
    }

    options = {
        '': {
            'Description': "",
            'Value': None,
            'Type': None,
            'Required': True
        }
    }

    commands = {
        '': {
            'Description': "",
            'Usage': "",
            'MinArgs': 1
        }
    }

    def check(self):
        pass

    def run(self):
        pass
```

**NOTE:** `hatsploit.lib.module` is a part of HatSploit Python API - [[HatSploit Python API]]

## Module Rules

* You can remove the `payload` section if you do not want your module to contain the payload (for example for the RCE module).
* You can remove the `options` section if you do not want your module to require any options.
* You can remove the `commands` section if you do not want your module to bring new commands to HatSploit main interface.
* You can remove `check` method if there is nothing to check in module.

## About Adding Payload

If you want your module to have payload (or give the user the ability to set its own payload), then you should add the `payload` section:

```python
payload = {
    'Value': "unix/generic/netcat_reverse_tcp",
    'Categories': None,
    'Architectures': None,
    'Platforms': None,
    'Types': None
}
```

**NOTE:** Module user will be able to set payload by setting `PAYLOAD` option, so section **Value** is not required if the module does not have default payload. Read about payloads here - [[HatSploit Payloads]].

Payload requires these values to be set:

* **Value** - Default payload used by module (**optional**).
* **Categories** - Supported payload categories (in array, or if all supported - `None`).
* **Architectures** - Supported payload architectures (in array, or if all supported - `None`).
* **Platforms** - Supported payload platforms (in array, or if all supported - `None`).
* **Types** - Supported payload types (in array, or if all supported - `None`).

**NOTE:** Payload option will be available in options section like this:

```
    Option     Value                              Required    Description                 
    ------     -----                              --------    -----------  
    PAYLOAD    unix/generic/netcat_reverse_tcp    yes         Payload to use.
```

In case of having `PAYLOAD`, to make module send it to the target system, you should add [[HatSploit Handler]] to your module.

## About Adding Options

If you want your module to require any options you can add them to `options` variable, you can add unlimited count of options if you want. Options being parsed by `self.parse_options(self.options)`. For example, if you want to add two options:

```python
options = {
    'OPT1': {
        'Description': "Option 1.",
        'Value': None,
        'Type': None,
        'Required': True
    },
    'OPT2': {
        'Description': "Option 2.",
        'Value': None,
        'Type': None,
        'Required': True
    }
}
```

And if you want to parse them both:

```python
opt1, opt2 = self.parse_options(self.options)
```

Options requires these values to be set:

* **Description** - Option description.
* **Value** - Default value (if exist).
* **Type** - Value type, options supports these types:
    * `None` - Any type.
    * `mac` - MAC address.
    * `ip` - Both IPv4 and IPv6 IP addresses. (Use `ip->file` to allow file with IP addresses)
    * `ipv4` - IPv4 address.
    * `ipv6` - IPv6 address.
    * `ipv4_range` - IPv4 addresses range.
    * `ipv6_range` - IPv6 addresses range.
    * `port` - Port.
    * `port_range` - Ports range.
    * `number` - Both float and integer numbers.
    * `integer` - Integer number.
    * `float` - Float number.
    * `boolean` - Bool value.
    * `session` - Session.
* **Required** - Option required or not (`True` or `False`).

**NOTE**: `PAYLOAD`, `ENCODER`, `LHOST`, `LPORT`, `RBPORT`, `RBHOST`, `RHOST`, `RPORT`, `BPORT` and `BLINDER` options are reserved by HatSploit to set listener and handler, so they will be overwritten if you'll add them to your module (you can read more about these reserved options here - [[HatSploit Handler]]).

## About Adding Commands

If you want your module to bring any new commands to the HatSploit module interface you can add them to the `commands` variable, you can add an unlimited count of commands if you want. Commands have category and name, so you can not add two similar commands to custom categories. Commands being declared like this:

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

**NOTE:** Commands added from the module will be available only if the module is used.