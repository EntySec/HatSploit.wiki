This page is about HatSploit Python API, API intended for development of modules, payloads and plugins.

## Basic API

So, HatSploit has three basic API configurations: for modules, for payloads and for plugins.

* `hatsploit.lib.module` - API for modules.

```python
from hatsploit.lib.module import Module

class HatSploitModule(Module):
    # ...
```

* `hatsploit.lib.payload` - API for payloads.

```python
from hatsploit.lib.payload import Payload

class HatSploitPayload(Payload):
    # ...
```

* `hatsploit.lib.plugin` - API for plugins.

```python
from hatsploit.lib.plugin import Plugin

class HatSploitPlugin(Plugin):
    # ...
```

### CLI usage

For CLI printing every one of these APIs has a set of libraries.

* Printing Messages

```python
self.print_empty("Test.")
self.print_process("Test...")
self.print_error("Test!")
self.print_warning("Test.")
self.print_success("Test!")
self.print_information("Test.")
```

**output:**

```
Test.
[*] Test...
[-] Test!
[!] Test.
[+] Test!
[i] Test.
```

* Printing Tables

```python
headers = ('Username', 'Password')
data = [('admin', '1234')]

self.print_table('Credentials', headers, *data)
```

**output:**

```
Credentials:

  Username    Password
  --------    --------
  admin       1234
```