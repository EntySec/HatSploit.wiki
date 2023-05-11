What is a HatSploit module? - [[HatSploit Modules]]

## Writing Module

So, it's pretty easy to start writing the HatSploit module. First, you need to know that the base modules are placed in `hatsploit/modules`, but if you do not want to make its base, you can write your own module database and connect it in HatSploit. (Learn about databases - [[Databases Management]])

## Module Template

```python
"""
This module requires HatSploit: https://hatsploit.com
Current source: https://github.com/EntySec/HatSploit
"""

from hatsploit.lib.module.basic import *


class HatSploitModule(Module):
    def __init__(self):
        super().__init__()

        self.details = {
            'Category': "",
            'Name': "",
            'Module': "",
            'Authors': [
                '',
            ],
            'Description': "",
            'Platform': "",
            'Rank': "",
        }

    def run(self):
        pass
```