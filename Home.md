# Another Term Lite
## What it is

Superseded by [Another Term](https://github.com/green-green-avk/AnotherTerm).

See [README.md](https://github.com/green-green-avk/AnotherTermLite/blob/master/README.md).

Initially it was decided to fill the gap in USB serial dongle terminals
that provide features allow comfortable work without a hardware keyboard.
However as time passed, it has grown into something closer to [Termux](https://termux.com/).

## Shell features

* passing content between shell and Android applications (implemented a bit better than in Termux as long as it passes opened descriptors via the SCM_RIGHTS message instead of copying data), see [[description|shell utility]];
* access USB serial dongle right from the shell:

        ... | $TERMSH serial 9600 | ...

* no \`am' command analog yet;
* no commands to access phone features like battery stats, location etc.;
* it's supposed to use PRoot with existing Linux repositories, see [related PRoot clone](https://github.com/green-green-avk/proot) and [its build scripts and prebuilt binaries for Android](https://github.com/green-green-avk/build-proot-android).
* [libusb support on nonrooted Android](https://github.com/green-green-avk/AnotherTermLite/wiki/Installing-libusb-for-nonrooted-Android).
