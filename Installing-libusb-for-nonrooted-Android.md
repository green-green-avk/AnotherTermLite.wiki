This approach could give you a way to, for example, mess with flashing and debugging MCUs right from your regular stock phone without rooting it. OpenOCD seems working pretty well with Olimex ARM-USB-TINY at least.

In contrast with Termux, there is no special command line utility for it: the helper service is already running inside Another Term Lite (since version MkIs).

It's supposed to use a PRooted environment to install this libusb version (see https://github.com/green-green-avk/AnotherTermLite/wiki/Installing-Linux-under-PRoot first).

Steps to build it right on your phone:
1) Install `git` / `binutils` / `gcc` / `g++` / `make` / `m4` / `autoconf` / `automake` / `libtool` / `gettext` under your target environment.
2) `git clone https://github.com/green-green-avk/libusb-1.0.23-android-helper-service-patch`.
3) `cd` into it and run `./bootstrap.sh`.
4) `./configure --prefix=/opt/libusb --enable-android-helper=$APP_ID.libusb` (`APP_ID` is defined by Another Term Lite).
5) `make && make install`.
6) Add `/opt/libusb/lib` into `LD_LIBRARY_PATH`.
7) Try `lsusb` to test. (Don't forget that busybox version of libusb is statically linked, so install usbutils package first (in case of Alpine Linux at least))
