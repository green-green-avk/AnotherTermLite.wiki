# Another Term Lite
## What it is

Initially it was decided to fill the gap in USB serial dongle terminals
that provide features allow comfortable work without a hardware keyboard.
However as time passed, it has grown into something closer to [Termux](https://termux.com/)
as it has a command line utility to:

* pass content between shell and Android application (implemented a bit better than in Termux, see [[description|shell utility]];
* access USB serial dongle right from the shell:

        ... | $TERMSH serial 9600 | ...

* ability to fix terminal screen size.

But it has no:

* \`am' command yet;
* shell utility is not fully compatible with [PRoot](https://github.com/proot-me/proot) at the moment: file name resolution should be corrected but it's possible to use IO redirection instead:

        uri="`$TERMSH pick -u`" ; $TERMSH cat "$uri" > "`$TERMSH name \"$uri\"`.new" # for # $TERMSH pick .

* shell commands to access phone features like battery stats, location etc.;
* own software repository.
