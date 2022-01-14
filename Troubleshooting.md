Often systemd is a big source of trouble with default paths…

```bash
systemctl edit munin-node.service
```

```ini
[Service]
PrivateTmp=false
ProtectHome=read-only
```

```bash
systemctl restart --no-block munin-node
```

## Alternative paths
* Change `datadir` at your INI file to another directory to avoid the `PrivateTmp=false` workaround.
* Place `ism-catcher` and the INI file outside of user home directories to avoid changes to `ProtectHome`.
