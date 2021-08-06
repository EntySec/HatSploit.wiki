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