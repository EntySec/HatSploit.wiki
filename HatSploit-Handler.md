HatSploit Handler is a powerful embedded in main API interface that is intended to send payloads to target after successful exploitation.

## Handling Sessions

After you wrote your module that should spawn session after successful exploitation with the target, there is one question - How to do it properly? So, the answer is - using HatSploit Handler.

There are HatSploit Handler API for handling sessions:

```python3
handle_session(self, host, port, payload, sender=None, args=[],
                     delim=';', remote_host=None, location='/tmp', timeout=10,
                     method=None, manual=False, post="printf", linemax=100):
```

* **host** - Local host to listen for session on.
* **port** - Local port to listen for session on.
* **payload** - Payload structure to send, in module is `payload`, read about writing modules with payloads - [[Writing Modules]].
* **sender** - Function that supposed to execute commands on target system.
* **args** - Arguments for **sender** function.
* **delim** - Delimiter in target's shell (Can be `;`, `&&` or other shell delimiter).
* **remote_host** - (**optional**) Remote host if you module knows it.
* **location** - Location to drop `stager` payloads.
* **timeout** - Timeout for waiting target to connect.
* **method** - Method can be `reverse_tcp` or `bind_tcp`.
* **manual** - Works if no sender and method available (for manual session handling).
* **post** - Post method to send `stager` payload (Can be `printf`, `echo`, `wget` or `raw`). (`raw` - method that sends raw payload if available)
* **linemax** - Command that being executed maximum size.

All you need in your module is to write **sender** function, that will execute commands on target through, for example RCE vulnerability and set handler to work from `run()` function:

```python3
self.handle_session(
    host=local_host,
    port=local_port,
    remote_host=remote_host,

    payload=self.payload,

    sender=self.exploit,
    args=[remote_host, remote_port]
)
```

The **sender** function should has `command` argument **at the end** of list of arguments. For example:

```python3
def exploit(remote_host, remote_port, command):
    # ...
```

## Using Blinder

HatSploit Handler has the ability to bypass spawning sessions and just send raw commands to target through implemented Blinder.

There are HatSploit Handler API for Blinder:

```python3
def blinder(self, sender, args=[]):
```

* **sender** - Function that supposed to execute commands on target system.
* **args** - Arguments for **sender** function.

All you need to do is just set **sender** function and Blinder in your module's `run()` function:

```python3
self.blinder(
    sender=self.exploit,
    args=[remote_host, remote_port]
)
```

The **sender** function should has `command` argument **at the end** of the list of arguments. For example:

```python3
def exploit(remote_host, remote_port, command):
    # ...
```