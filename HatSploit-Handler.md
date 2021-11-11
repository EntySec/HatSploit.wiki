HatSploit Handler is a powerful embedded-in main API interface that is intended to send payloads to target after successful exploitation.

## Handling Sessions

After you wrote your module that should spawn session after successful exploitation with the target, there is one question - How to do it properly? So, the answer is - using HatSploit Handler.

### How handler works in a module?

There is an option in every module with payload support - `BLINDER`, if it is set, then no session will be handled, but the module will send raw commands to the target (blind command injection).

If the payload is set correctly and `BLINDER` contains `no` value, so the handler will send the specified payload to target, execute it and catch connection (or connect to in case of bind tcp payload).

There are HatSploit Handler API for handling sessions, you should include it into your module's code:

```python3
def handle_session(self, host=None, port=None, sender=None, args=[],
                   delim=';', location='/tmp', timeout=10, method=None,
                   manual=False, post="printf", linemax=100, ensure=False):

```

For example if module has payload:

```python3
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

```python3
self.handle_session(
    host=remote_host,    # Target remote host

    post="echo",         # Post method (can be `echo`, `printf`, `wget` and `raw`)
    delim="&&",          # Delimiter between commands (can be `||`, `&&` or `;`)

    sender=self.exploit, # Function that sends commands to target
    args=[remote_host]   # Function arguments
)
```