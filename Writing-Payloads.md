What is a HatSploit payload? - [[HatSploit Payloads]]

## Writing Payload

So, it's pretty easy to start writing the HatSploit payload. First, you need to know that the base payloads are placed in `hatsploit/payloads`, but if you do not want to make it base, you can write your own payload database and connect it in HatSploit. (Learn about databases - [[Databases Management]])

## Payload Template

```python
#!/usr/bin/env python3

#
# This payload requires HatSploit: https://hatsploit.netlify.app
# Current source: https://github.com/EntySec/HatSploit
#

from hatsploit.lib.payload import Payload


class HatSploitPayload(Payload):
    details = {
        'Category': "",
        'Name': "",
        'Payload': "",
        'Authors': [
            ''
        ],
        'Description': "",
        'Architecture': "",
        'Platform': "",
        'Session': None,
        'Rank': "",
        'Type': ""
    }

    options = {
        '': {
            'Description': "",
            'Value': "",
            'Type': None,
            'Required': True
        }
    }

    def run(self):
        option = self.parse_options(self.options)

        payload = ""
        return payload
```

**NOTE:** `hatsploit.lib.payload` is a part of HatSploit Python API - [[HatSploit Python API]]

## Payload Rules

You can remove the `options` section if you do not want your payload to require any options.

Payload requires these parameters set for [[HatSploit Handler]] to know how to send it to target:

* **Category** - Can be `stager` or `single` [About Payloads](https://github.com/EntySec/HatSploit/wiki/HatSploit-Payloads#about-payloads).
* **Type** - Can be `one_side`, `reverse_tcp` or `bind_tcp` [About Payloads](https://github.com/EntySec/HatSploit/wiki/HatSploit-Payloads#about-payloads).

## About Adding Options

If you want your payload to require any options you can add them to `options` variable, you can add unlimited count of options if you want. Options being parsed by `self.parse_options(self.options)`. For example, if you want to add two options:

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
    * `ip` - Both IPv4 and IPv6 IP addresses.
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
* **Required** - Option required or not `True` or `False`.

**NOTE**: `PAYLOAD`, `LHOST`, `LPORT`, `RBPORT`, `RBHOST`, `RHOST`, `RPORT`, `BPORT` and `BLINDER` options are reserved by HatSploit to set listener and handler, so they will be overwritten if you'll add them to your payload (you can read more about these reserved options here - [[HatSploit Handler]]).

## Payload Return Parameters

The payload can return just payload single value:

```python3
return payload
```

If you want to specify custom variables in your payload you can use:

```python3
return payload, {'var1': 1, 'var2': 2}
```