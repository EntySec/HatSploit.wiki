HatSploit Handler is a powerful embedded-in main API interface that is intended to send payloads to target after successful exploitation.

## Handling Sessions

After you wrote your module that should spawn session after successful exploitation with the target, there is one question - How to do it properly? So, the answer is - using HatSploit Handler.

### How handler works in a module?

There is an option in every module with payload support - `BLINDER`, if it is set, then no session will be handled, but the module will send raw commands to the target (blind command injection).

If the payload is set correctly and `BLINDER` contains `no` value, so the handler will send the specified payload to target, execute it and catch connection (or connect to in case of bind tcp payload).

There are HatSploit Handler API for handling sessions, you should include it into your module's code:

```python
def module_handler(self, host=None, sender=None, args=[], concat=None, location=None,
                   background=None, method=None, timeout=None, linemax=100, ensure=False):
```

* `host` - Remote host (target's host if exist).
* `sender` - Command sender (function which sends commands to target).

Command sender should be a function that sends commands to the target, for example:

```python
def exploit(self, remote_host, remote_port, command):
    pass
```

**NOTE:** `command` should be the last argument.

* `args` - Command sender arguments.

For the sample function below:

```python
args=[remote_host, remote_port]
```

* `concat` - Concatenate operator.
* `location` - Location where the handler can drop executables.
* `background` - Background operator.
* `method` - Post method (leave `auto` to make handler detect method automatically).
* `timeout` - Timeout waiting for the session to open.
* `linemax` - Length of command.
* `ensure` - Maximize the size of the payload stage if needed.

For example, if the module has payload:

```python
payload = {
    'Value': "linux/mipsbe/shell_reverse_tcp",
    'Categories': None,
    'Architectures': [
        'mipsle',
        'mipsbe',
        'generic'
    ],
    'Platforms': [
        'linux',
        'unix'
    ],
    'Types': None
}
```

So the handler can be:

```python
self.module_handler(
    host=remote_host,

    method="echo",
    concat="&&",

    sender=self.exploit,
    args=[remote_host]
)
```