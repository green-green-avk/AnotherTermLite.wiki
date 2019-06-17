# Another Term Lite
## What it is

See [README.md](https://github.com/green-green-avk/AnotherTermLite/blob/master/README.md).

Initially it was decided to fill the gap in USB serial dongle terminals
that provide features allow comfortable work without a hardware keyboard.
However as time passed, it has grown into something closer to [Termux](https://termux.com/)
as it has a command line utility to:

* pass content between shell and Android applications (implemented a bit better than in Termux, see [[description|shell utility]];
* access USB serial dongle right from the shell:

        ... | $TERMSH serial 9600 | ...

* ability to set fixed terminal screen size.

But it has no:

* \`am' command yet;
* shell commands to access phone features like battery stats, location etc.;
* own Termux-like software repository, but see [related PRoot clone](https://github.com/green-green-avk/proot) and [its build scripts for use with Android](https://github.com/green-green-avk/build-proot-android) (more to come).
