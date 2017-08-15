Welcome to the vscode-ev3dev-browser wiki!

# Troubleshooting

## Linux

### My device does not appear in the list when using USB or Bluetooth

If your Linux host system is running `avahi` (it probably is). You need to edit `/etc/avahi/avahi-daemon.conf`.
In the `[reflector]` section, make sure `enable-reflector` is not commented out and it is set to `yes`.

    [reflector]
    enable-reflector=yes
