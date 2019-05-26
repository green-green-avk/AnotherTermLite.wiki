# Another Term Lite
## What it is
Initially it was decided to fill the gap in USB serial dongle terminals
that provide features allow comfortable work without a hardware keyboard.
However as time passed, it has grown into something closer to Termux
as it has a command line utility to:
* pass content between shell and Android application;
* access USB serial dongle right from the shell.
But it has no:
* `am' command yet;
* shell utility is not fully compatible with Proot at the moment: file name resolution should be corrected but it's possible to use IO redirection instead.
* shell commands to access phone features like battery stats, location etc.;
* own software repository.
