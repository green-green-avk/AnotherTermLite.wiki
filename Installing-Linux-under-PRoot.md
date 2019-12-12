# Prerequisites
1) Not all phones have `tar` and `gunzip` accessible; you can use pre-built unarchiver from here: https://github.com/green-green-avk/build-libarchive-minitar-android/tree/master/prebuilt
2) Pre-built PRoot: https://github.com/green-green-avk/build-proot-android/tree/master/packages
3) PRoot run script example: https://github.com/green-green-avk/proot/blob/master/doc/usage/android/start-script-example
4) Some Linux rootfs:
* PRoot list: https://proot-me.github.io/#downloads
* https://us.images.linuxcontainers.org/images/
* Alpine: https://www.alpinelinux.org/downloads/
* UserLAnd:
  * Debian: https://github.com/CypherpunkArmory/UserLAnd-Assets-Debian/tree/master/assets
  * And many others: https://github.com/CypherpunkArmory?tab=repositories

# The process
1) Create "local" favorite with default settings, run it and `cd $DATA_DIR`
2) Put unarchiver into the `$DATA_DIR`: `$TERMSH pick . ; chmod 775 minitar`
3) Unpack PRoot: `$TERMSH pick | ./minitar`
4) Make some directory for your PRooted Linux and `cd` into it (hereinafter referred to as `<PROOTED>`)
5) Unpack the rootfs: `mkdir -p root ; cd root ; $TERMSH pick | $DATA_DIR/minitar ; cd ..`
6) `mkdir -p tmp`
7) And put the PRoot run script: `$TERMSH pick > run ; chmod 775 run`
8) Add a root user favorite for this PRooted Linux with `<PROOTED>/run 0:0` (or `<PROOTED>/run` for a regular user) in the "execute" field either using the UI or run: `$TERMSH view -r 'green_green_avk.anotherterm.FavoriteEditorActivity' -u 'local_terminal:/opts?execute=<Encoded_PROOTED>%2Frun%200%3A0'` (see "URL escapes" or use something like https://www.urlencoder.org/ )
9) Now run this favorite and create the `/etc/resolve.conf` with some DNS servers.
10) Some more tuning... (`termsh edit` is the convenient way to use Android editor apps)
11) ???
12) PROFIT

# Notes
Please, take into account that mentioned Alpine Linux rootfses have a problem with its terminfo database that prevents mouse from working in Midnight Commander. Terminfo database from some other Linux distribution could resolve this problem. Another related problem is <kbd>Shift-F*</kbd> keys mapping... Debian seems free of such problems.