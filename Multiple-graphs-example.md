## ~/.ism.ini
The main configuration file will be used with `--live` to store all sensor data.

```ini
lowbatt = $USER
;dbcleanup = 100

[ROOM1_TEMP]
model    = Oregon-THGR122N
channel  = 1

FINAL    = false

[ROOM1_HUM]
model    = Oregon-THGR122N
channel  = 1

LOWBATT  = 0
SOURCE   = humidity

[ROOM2_TEMP]
model    = Oregon-THGR122N
channel  = 2

FINAL    = false

[ROOM2_HUM]
model    = Oregon-THGR122N
channel  = 2

LOWBATT  = 0
SOURCE   = humidity

[ROOM3_TEMP]
model    = Oregon-THGR122N
channel  = 3

FINAL    = false

[ROOM3_HUM]
model    = Oregon-THGR122N
channel  = 3

LOWBATT  = 0
SOURCE   = humidity
```

## ~/.ism_indoor_temp.ini
One INI file only for temperature graph.

```ini
title    = Indoor Temperature
vlabel   = C
category = indoor

[ROOM1_TEMP]
LABEL    = Room 1

[ROOM2_TEMP]
LABEL    = Room 2

[ROOM3_TEMP]
LABEL    = Room 2
```

## ~/.ism_indoor_hum.ini
One INI file only for humidity graph.

```ini
title    = Indoor Humidity
vlabel   = %
category = indoor

highest  = 100
lowest   = 0

[ROOM1_HUM]
LABEL    = Room 1

[ROOM2_HUM]
LABEL    = Room 2

[ROOM3_HUM]
LABEL    = Room 2
```

## /etc/munin/plugin-conf.d/ism
Define a separate INI file for each virtual plugin.

```ini
[ism_indoor_temp]
user maxmustermann
env.ini_file /full/path/to/.ism_indoor_temp.ini

[ism_indoor_hum]
user maxmustermann
env.ini_file /full/path/to/.ism_indoor_hum.ini
```

## Enable virtual plugin symlinks
Now create the virtual plugin symlinks.

```bash
ln -s /full/path/to/ism-catcher /etc/munin/plugins/ism_indoor_temp
ln -s /full/path/to/ism-catcher /etc/munin/plugins/ism_indoor_hum
```

## Test and verify output
```bash
munin-run ism_indoor_temp config
munin-run ism_indoor_temp

munin-run ism_indoor_hum config
munin-run ism_indoor_hum
```

### Troubleshooting
Often systemd is a big source of trouble with default paths…

```bash
systemctl edit munin-node.service
```

```ini
[Service]
PrivateTmp=false
ProtectHome=read-only
```

### Final step
```bash
systemctl restart --no-block munin-node
```