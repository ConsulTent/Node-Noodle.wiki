## Changing Block Time Checks

Noodle allows you fine-tine checks to avoid being spammed, or if there are block time issues.

The specific options for this are:
```
-T, --time-diff VALUE     [optional]: Block time or time differential.  Default is coin's configured block time (varies).
-f, --failures VALUE      Number of consecutive failures before we care. [default: 5]
-o, --offset VALUE        Time multiplier offset for alert. [default: 3]
```

**-T** is the configured block time for a specific coin.  It's not recommended to change this unless there's been a hardfork and block time has indeed changed.  This can allow you to fine-tune the check of the block generation time.

**-f** After this many consecutive drift failure (via the spread specified by *-o*) we send an alert.

**-o** This is the number of *-f* failures that are permitted before an alert is generated and sent.

**-n** Prevents external checks, such as the Insight API from being used (legacy behaviour).
To view Insight block lag, use **-v**
