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