HatSploit Handler is a powerful embedded-in main API interface that is intended to send payloads to target after successful exploitation.

## Handling Sessions

After you wrote your module that should spawn session after successful exploitation with the target, there is one question - How to do it properly? So, the answer is - using HatSploit Handler.

### How handler works in a module?

**About `BLINDER`:**

There is an option in every module with payload support - `BLINDER`, if it is set, then no session will be handled, but the module will send raw commands to the target (blind command injection).

If the payload is set correctly and `BLINDER` contains `no` value, so the handler will send the specified payload to target, execute it and catch connection (or connect to in case of bind tcp payload).

**Handler API:**

There are HatSploit Handler API for handling sessions, you should include it into your module's code:

```python
def module_handle(self, host: str = '', sender, args: dict = {}, concat: str = '',
                  location: str = '', background: str = '', method: str = '',
                  timeout: int = 10, linemax: int = 100, ensure: bool = False,
                  on_session):
```

* `host` - Remote host (leave blank if no host).
* `sender` - Command sender function (function which sends commands to target).
* `args` - Command sender function arguments (leave blank if command sender function takes no arguments).
* `concat` - Shell concat operator (can be `&&`, `;`, etc.) (leave blank to let handler decide).
* `location` - Location to save the payload.
* `background` - Shell background operator (can be `&`, etc.) (leave blank to let handler decide).
* `method` - Post method (can be `echo`, `printf`, `certutil`, etc.) (leave blank to let handler decide).
* `timeout` - Session waiting timeout.
* `linemax` - Max command length.
* `ensure` - Let handler change payload size if it is necessary.
* `on_session` - Function to execute after session has been opened.

Command sender should be a function that sends commands to the target, for example:

```python
def exploit(self, remote_host, remote_port, command):
    pass
```

**NOTE:** command field is necessary and should be named `command`.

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
    args={
        'remote_host': remote_host
    }
)
```