Welcome to the vscode-ev3dev-browser wiki!

# Troubleshooting

## Linux

### My device does not appear in the list when using USB or Bluetooth

If your Linux host system is running `avahi` (it probably is). You need to edit `/etc/avahi/avahi-daemon.conf`.
In the `[reflector]` section, make sure `enable-reflector` is not commented out and it is set to `yes`.

    [reflector]
    enable-reflector=yes

**Warning**: This *could* cause network problems if you set this on more than one computer and these computers are connected to multiple networks (read the [man page](https://manpages.debian.org/stretch/avahi-daemon/avahi-daemon.conf.5.en.html#SECTION_%5BREFLECTOR%5D) for more info).