There's an INI option to log unknown sensor lines to a logfile:

```ini
unknown = $HOME/ism-unknown.json
```

This is a perfect way to discover new sensors from neighbors or to detect new `id` values for existing sensors.

## Example for new sensors
Let's assume this is an unknown line logged to `ism-unknown.json`:

```json
{"model" : "Oregon-v1", "id" : 11, "channel" : 2, "battery_ok" : 1, "temperature_C" : 20.600}
```

Woohoo! A new sensor, time to update the INI file:

```ini
[NewSensorName]
model    = Oregon-v1
channel  = 2
id       = 11
```

Now restart the parser: `rtl_433 […] | ism-catcher --live`.
