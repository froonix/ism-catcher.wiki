## Munin graphs
![](https://raw.githubusercontent.com/killerbees19/github-playground/master/examples/munin/graphs/ism/day/liv.png)

![](https://raw.githubusercontent.com/killerbees19/github-playground/master/examples/munin/graphs/ism/day/test.png)

![](https://raw.githubusercontent.com/killerbees19/github-playground/master/examples/munin/graphs/ism/day/fri.png)

![](https://raw.githubusercontent.com/killerbees19/github-playground/master/examples/munin/graphs/ism/week/fri.png)

![](https://raw.githubusercontent.com/killerbees19/github-playground/master/examples/munin/graphs/ism/month/out.png)

## `ism-catcher` output
### Munin plugin mode
```
$ ism-catcher
indoor.value 26.8
fridge.value 7.1
outdoor.value 29.8
acurite.value 30.7
nexus_temperature.value 28.2
nexus_temperature.extinfo LOW BATTERY
nexus_humidity.value 19
nexus_humidity.extinfo LOW BATTERY
```

### Watch mode
```
$ ism-catcher --watch=nexus_temperature,nexus_humidity,fridge
           NEXUS_TE~   NEXUS_HU~      FRIDGE
--------------------------------------------
03:30            5.3        45.0         3.0
03:31            -           -           3.0
03:32            -           -           2.9
03:33            -           -           2.9
03:34            5.3        45.0         2.9
03:35            -           -           2.8
03:36            -           -           2.8
03:37            -           -           2.8
03:38            -           -           2.8
03:39            -           -           2.8
03:40            5.3        45.0         2.8
```

### Dump mode
```
$ ism-catcher --dump=outdoor | tail -n 10
[2017-06-02T16:42:02+02:00]      30.100 (0x0000)
[2017-06-02T16:42:03+02:00]      30.100 (0x0000)
[2017-06-02T16:42:31+02:00]      29.900 (0x0000)
[2017-06-02T16:42:31+02:00]      29.900 (0x0000)
[2017-06-02T16:43:00+02:00]      29.800 (0x0000)
[2017-06-02T16:43:00+02:00]      29.800 (0x0000)
[2017-06-02T16:43:29+02:00]      29.800 (0x0000)
[2017-06-02T16:43:30+02:00]      29.800 (0x0000)
[2017-06-02T16:43:58+02:00]      29.800 (0x0000)
[2017-06-02T16:43:58+02:00]      29.800 (0x0000)

$ ism-catcher --dump acurite | tail -n 10
[2017-06-02T16:09:02+02:00]      32.100 (0x0001)
[2017-06-02T16:13:10+02:00]      32.200 (0x0001)
[2017-06-02T16:13:41+02:00]      32.100 (0x0001)
[2017-06-02T16:18:21+02:00]      32.000 (0x0001)
[2017-06-02T16:21:26+02:00]      31.800 (0x0001)
[2017-06-02T16:21:57+02:00]      31.700 (0x0001)
[2017-06-02T16:26:06+02:00]      31.600 (0x0001)
[2017-06-02T16:26:37+02:00]      31.500 (0x0001)
[2017-06-02T16:40:03+02:00]      30.700 (0x0001)
[2017-06-02T16:41:04+02:00]      30.700 (0x0001)
```

## Input from `rtl_433`
```json
{"time" : "2017-06-02 16:40:24", "model" : "OSv1 Temperature Sensor", "sid" : 10, "channel" : 3, "battery" : "OK", "temperature_C" : 7.200}
{"time" : "2017-06-02 16:40:35", "model" : "OSv1 Temperature Sensor", "sid" : 6, "channel" : 2, "battery" : "OK", "temperature_C" : 30.100}
{"time" : "2017-06-02 16:40:35", "model" : "OSv1 Temperature Sensor", "sid" : 6, "channel" : 2, "battery" : "OK", "temperature_C" : 30.100}
{"time" : "2017-06-02 16:40:46", "model" : "Nexus Temperature/Humidity", "id" : 195, "battery" : "LOW", "channel" : 1, "temperature_C" : 28.300, "humidity" : 19}
{"time" : "2017-06-02 16:40:50", "model" : "OSv1 Temperature Sensor", "sid" : 0, "channel" : 1, "battery" : "OK", "temperature_C" : 26.800}
{"time" : "2017-06-02 16:40:50", "model" : "OSv1 Temperature Sensor", "sid" : 0, "channel" : 1, "battery" : "OK", "temperature_C" : 26.800}
{"time" : "2017-06-02 16:40:55", "model" : "OSv1 Temperature Sensor", "sid" : 10, "channel" : 3, "battery" : "OK", "temperature_C" : 7.200}
{"time" : "2017-06-02 16:40:55", "model" : "OSv1 Temperature Sensor", "sid" : 10, "channel" : 3, "battery" : "OK", "temperature_C" : 7.200}
{"time" : "2017-06-02 16:41:04", "model" : "Acurite 606TX Sensor", "id" : 111, "battery" : "LOW", "temperature_C" : 30.700}
{"time" : "2017-06-02 16:41:20", "model" : "OSv1 Temperature Sensor", "sid" : 0, "channel" : 1, "battery" : "OK", "temperature_C" : 26.800}
{"time" : "2017-06-02 16:41:20", "model" : "OSv1 Temperature Sensor", "sid" : 0, "channel" : 1, "battery" : "OK", "temperature_C" : 26.800}
{"time" : "2017-06-02 16:41:26", "model" : "OSv1 Temperature Sensor", "sid" : 10, "channel" : 3, "battery" : "OK", "temperature_C" : 7.200}
{"time" : "2017-06-02 16:41:26", "model" : "OSv1 Temperature Sensor", "sid" : 10, "channel" : 3, "battery" : "OK", "temperature_C" : 7.200}
{"time" : "2017-06-02 16:41:33", "model" : "OSv1 Temperature Sensor", "sid" : 6, "channel" : 2, "battery" : "OK", "temperature_C" : 30.100}
{"time" : "2017-06-02 16:41:33", "model" : "OSv1 Temperature Sensor", "sid" : 6, "channel" : 2, "battery" : "OK", "temperature_C" : 30.100}
{"time" : "2017-06-02 16:41:44", "model" : "Nexus Temperature/Humidity", "id" : 195, "battery" : "LOW", "channel" : 1, "temperature_C" : 28.200, "humidity" : 19}
{"time" : "2017-06-02 16:41:49", "model" : "OSv1 Temperature Sensor", "sid" : 0, "channel" : 1, "battery" : "OK", "temperature_C" : 26.800}
{"time" : "2017-06-02 16:41:50", "model" : "OSv1 Temperature Sensor", "sid" : 0, "channel" : 1, "battery" : "OK", "temperature_C" : 26.800}
{"time" : "2017-06-02 16:41:57", "model" : "OSv1 Temperature Sensor", "sid" : 10, "channel" : 3, "battery" : "OK", "temperature_C" : 7.200}
{"time" : "2017-06-02 16:41:57", "model" : "OSv1 Temperature Sensor", "sid" : 10, "channel" : 3, "battery" : "OK", "temperature_C" : 7.200}
{"time" : "2017-06-02 16:42:02", "model" : "OSv1 Temperature Sensor", "sid" : 6, "channel" : 2, "battery" : "OK", "temperature_C" : 30.100}
{"time" : "2017-06-02 16:42:03", "model" : "OSv1 Temperature Sensor", "sid" : 6, "channel" : 2, "battery" : "OK", "temperature_C" : 30.100}
{"time" : "2017-06-02 16:42:28", "model" : "OSv1 Temperature Sensor", "sid" : 10, "channel" : 3, "battery" : "OK", "temperature_C" : 7.100}
{"time" : "2017-06-02 16:42:28", "model" : "OSv1 Temperature Sensor", "sid" : 10, "channel" : 3, "battery" : "OK", "temperature_C" : 7.100}
{"time" : "2017-06-02 16:42:31", "model" : "OSv1 Temperature Sensor", "sid" : 6, "channel" : 2, "battery" : "OK", "temperature_C" : 29.900}
{"time" : "2017-06-02 16:42:31", "model" : "OSv1 Temperature Sensor", "sid" : 6, "channel" : 2, "battery" : "OK", "temperature_C" : 29.900}
{"time" : "2017-06-02 16:42:50", "model" : "OSv1 Temperature Sensor", "sid" : 0, "channel" : 1, "battery" : "OK", "temperature_C" : 26.800}
{"time" : "2017-06-02 16:42:50", "model" : "OSv1 Temperature Sensor", "sid" : 0, "channel" : 1, "battery" : "OK", "temperature_C" : 26.800}
{"time" : "2017-06-02 16:42:59", "model" : "OSv1 Temperature Sensor", "sid" : 10, "channel" : 3, "battery" : "OK", "temperature_C" : 7.100}
{"time" : "2017-06-02 16:42:59", "model" : "OSv1 Temperature Sensor", "sid" : 10, "channel" : 3, "battery" : "OK", "temperature_C" : 7.100}
{"time" : "2017-06-02 16:43:00", "model" : "OSv1 Temperature Sensor", "sid" : 6, "channel" : 2, "battery" : "OK", "temperature_C" : 29.800}
{"time" : "2017-06-02 16:43:00", "model" : "OSv1 Temperature Sensor", "sid" : 6, "channel" : 2, "battery" : "OK", "temperature_C" : 29.800}
{"time" : "2017-06-02 16:43:29", "model" : "OSv1 Temperature Sensor", "sid" : 6, "channel" : 2, "battery" : "OK", "temperature_C" : 29.800}
{"time" : "2017-06-02 16:43:30", "model" : "OSv1 Temperature Sensor", "sid" : 6, "channel" : 2, "battery" : "OK", "temperature_C" : 29.800}
{"time" : "2017-06-02 16:43:30", "model" : "OSv1 Temperature Sensor", "sid" : 10, "channel" : 3, "battery" : "OK", "temperature_C" : 7.100}
{"time" : "2017-06-02 16:43:30", "model" : "OSv1 Temperature Sensor", "sid" : 10, "channel" : 3, "battery" : "OK", "temperature_C" : 7.100}
{"time" : "2017-06-02 16:43:49", "model" : "OSv1 Temperature Sensor", "sid" : 0, "channel" : 1, "battery" : "OK", "temperature_C" : 26.800}
{"time" : "2017-06-02 16:43:50", "model" : "OSv1 Temperature Sensor", "sid" : 0, "channel" : 1, "battery" : "OK", "temperature_C" : 26.800}
{"time" : "2017-06-02 16:43:58", "model" : "OSv1 Temperature Sensor", "sid" : 6, "channel" : 2, "battery" : "OK", "temperature_C" : 29.800}
{"time" : "2017-06-02 16:43:58", "model" : "OSv1 Temperature Sensor", "sid" : 6, "channel" : 2, "battery" : "OK", "temperature_C" : 29.800}
{"time" : "2017-06-02 16:44:00", "model" : "OSv1 Temperature Sensor", "sid" : 10, "channel" : 3, "battery" : "OK", "temperature_C" : 7.100}
{"time" : "2017-06-02 16:44:01", "model" : "OSv1 Temperature Sensor", "sid" : 10, "channel" : 3, "battery" : "OK", "temperature_C" : 7.100}
{"time" : "2017-06-02 16:44:20", "model" : "OSv1 Temperature Sensor", "sid" : 0, "channel" : 1, "battery" : "OK", "temperature_C" : 26.800}
{"time" : "2017-06-02 16:44:20", "model" : "OSv1 Temperature Sensor", "sid" : 0, "channel" : 1, "battery" : "OK", "temperature_C" : 26.800}
{"time" : "2017-06-02 16:44:27", "model" : "OSv1 Temperature Sensor", "sid" : 6, "channel" : 2, "battery" : "OK", "temperature_C" : 29.900}
{"time" : "2017-06-02 16:44:27", "model" : "OSv1 Temperature Sensor", "sid" : 6, "channel" : 2, "battery" : "OK", "temperature_C" : 29.900}
{"time" : "2017-06-02 16:44:31", "model" : "OSv1 Temperature Sensor", "sid" : 10, "channel" : 3, "battery" : "OK", "temperature_C" : 7.100}
{"time" : "2017-06-02 16:44:32", "model" : "OSv1 Temperature Sensor", "sid" : 10, "channel" : 3, "battery" : "OK", "temperature_C" : 7.100}
{"time" : "2017-06-02 16:44:50", "model" : "OSv1 Temperature Sensor", "sid" : 0, "channel" : 1, "battery" : "OK", "temperature_C" : 26.800}
{"time" : "2017-06-02 16:44:50", "model" : "OSv1 Temperature Sensor", "sid" : 0, "channel" : 1, "battery" : "OK", "temperature_C" : 26.800}
{"time" : "2017-06-02 16:44:56", "model" : "OSv1 Temperature Sensor", "sid" : 6, "channel" : 2, "battery" : "OK", "temperature_C" : 30.000}
{"time" : "2017-06-02 16:44:57", "model" : "OSv1 Temperature Sensor", "sid" : 6, "channel" : 2, "battery" : "OK", "temperature_C" : 30.000}
{"time" : "2017-06-02 16:45:03", "model" : "OSv1 Temperature Sensor", "sid" : 10, "channel" : 3, "battery" : "OK", "temperature_C" : 7.000}
{"time" : "2017-06-02 16:45:03", "model" : "OSv1 Temperature Sensor", "sid" : 10, "channel" : 3, "battery" : "OK", "temperature_C" : 7.000}
{"time" : "2017-06-02 16:45:20", "model" : "OSv1 Temperature Sensor", "sid" : 0, "channel" : 1, "battery" : "OK", "temperature_C" : 26.800}
{"time" : "2017-06-02 16:45:20", "model" : "OSv1 Temperature Sensor", "sid" : 0, "channel" : 1, "battery" : "OK", "temperature_C" : 26.800}
{"time" : "2017-06-02 16:45:25", "model" : "OSv1 Temperature Sensor", "sid" : 6, "channel" : 2, "battery" : "OK", "temperature_C" : 30.200}
{"time" : "2017-06-02 16:45:25", "model" : "OSv1 Temperature Sensor", "sid" : 6, "channel" : 2, "battery" : "OK", "temperature_C" : 30.200}
{"time" : "2017-06-02 16:45:34", "model" : "OSv1 Temperature Sensor", "sid" : 10, "channel" : 3, "battery" : "OK", "temperature_C" : 7.000}
{"time" : "2017-06-02 16:45:34", "model" : "OSv1 Temperature Sensor", "sid" : 10, "channel" : 3, "battery" : "OK", "temperature_C" : 7.000}
{"time" : "2017-06-02 16:45:50", "model" : "OSv1 Temperature Sensor", "sid" : 0, "channel" : 1, "battery" : "OK", "temperature_C" : 26.800}
{"time" : "2017-06-02 16:45:50", "model" : "OSv1 Temperature Sensor", "sid" : 0, "channel" : 1, "battery" : "OK", "temperature_C" : 26.800}
{"time" : "2017-06-02 16:46:05", "model" : "OSv1 Temperature Sensor", "sid" : 10, "channel" : 3, "battery" : "OK", "temperature_C" : 7.000}
{"time" : "2017-06-02 16:46:05", "model" : "OSv1 Temperature Sensor", "sid" : 10, "channel" : 3, "battery" : "OK", "temperature_C" : 7.000}
{"time" : "2017-06-02 16:46:19", "model" : "OSv1 Temperature Sensor", "sid" : 0, "channel" : 1, "battery" : "OK", "temperature_C" : 26.900}
{"time" : "2017-06-02 16:46:20", "model" : "OSv1 Temperature Sensor", "sid" : 0, "channel" : 1, "battery" : "OK", "temperature_C" : 26.900}
{"time" : "2017-06-02 16:46:23", "model" : "OSv1 Temperature Sensor", "sid" : 6, "channel" : 2, "battery" : "OK", "temperature_C" : 30.600}
{"time" : "2017-06-02 16:46:23", "model" : "OSv1 Temperature Sensor", "sid" : 6, "channel" : 2, "battery" : "OK", "temperature_C" : 30.600}
{"time" : "2017-06-02 16:46:28", "model" : "Nexus Temperature/Humidity", "id" : 195, "battery" : "LOW", "channel" : 1, "temperature_C" : 28.000, "humidity" : 19}
{"time" : "2017-06-02 16:46:36", "model" : "OSv1 Temperature Sensor", "sid" : 10, "channel" : 3, "battery" : "OK", "temperature_C" : 7.000}
{"time" : "2017-06-02 16:46:36", "model" : "OSv1 Temperature Sensor", "sid" : 10, "channel" : 3, "battery" : "OK", "temperature_C" : 7.000}
{"time" : "2017-06-02 16:46:52", "model" : "OSv1 Temperature Sensor", "sid" : 6, "channel" : 2, "battery" : "OK", "temperature_C" : 30.800}
{"time" : "2017-06-02 16:46:52", "model" : "OSv1 Temperature Sensor", "sid" : 6, "channel" : 2, "battery" : "OK", "temperature_C" : 30.800}
{"time" : "2017-06-02 16:47:07", "model" : "OSv1 Temperature Sensor", "sid" : 10, "channel" : 3, "battery" : "OK", "temperature_C" : 7.000}
{"time" : "2017-06-02 16:47:07", "model" : "OSv1 Temperature Sensor", "sid" : 10, "channel" : 3, "battery" : "OK", "temperature_C" : 7.000}
{"time" : "2017-06-02 16:47:20", "model" : "OSv1 Temperature Sensor", "sid" : 0, "channel" : 1, "battery" : "OK", "temperature_C" : 26.900}
{"time" : "2017-06-02 16:47:20", "model" : "OSv1 Temperature Sensor", "sid" : 0, "channel" : 1, "battery" : "OK", "temperature_C" : 26.900}
{"time" : "2017-06-02 16:47:21", "model" : "OSv1 Temperature Sensor", "sid" : 6, "channel" : 2, "battery" : "OK", "temperature_C" : 31.000}
{"time" : "2017-06-02 16:47:21", "model" : "OSv1 Temperature Sensor", "sid" : 6, "channel" : 2, "battery" : "OK", "temperature_C" : 31.000}
{"time" : "2017-06-02 16:47:38", "model" : "OSv1 Temperature Sensor", "sid" : 10, "channel" : 3, "battery" : "OK", "temperature_C" : 7.000}
{"time" : "2017-06-02 16:47:38", "model" : "OSv1 Temperature Sensor", "sid" : 10, "channel" : 3, "battery" : "OK", "temperature_C" : 7.000}
{"time" : "2017-06-02 16:47:50", "model" : "OSv1 Temperature Sensor", "sid" : 0, "channel" : 1, "battery" : "OK", "temperature_C" : 26.900}
{"time" : "2017-06-02 16:47:50", "model" : "OSv1 Temperature Sensor", "sid" : 0, "channel" : 1, "battery" : "OK", "temperature_C" : 26.900}
{"time" : "2017-06-02 16:47:50", "model" : "OSv1 Temperature Sensor", "sid" : 6, "channel" : 2, "battery" : "OK", "temperature_C" : 31.100}
{"time" : "2017-06-02 16:48:19", "model" : "OSv1 Temperature Sensor", "sid" : 6, "channel" : 2, "battery" : "OK", "temperature_C" : 31.100}
{"time" : "2017-06-02 16:48:19", "model" : "OSv1 Temperature Sensor", "sid" : 6, "channel" : 2, "battery" : "OK", "temperature_C" : 31.100}
{"time" : "2017-06-02 16:48:19", "model" : "OSv1 Temperature Sensor", "sid" : 0, "channel" : 1, "battery" : "OK", "temperature_C" : 26.900}
{"time" : "2017-06-02 16:48:20", "model" : "OSv1 Temperature Sensor", "sid" : 0, "channel" : 1, "battery" : "OK", "temperature_C" : 26.900}
{"time" : "2017-06-02 16:48:23", "model" : "Nexus Temperature/Humidity", "id" : 195, "battery" : "LOW", "channel" : 1, "temperature_C" : 28.100, "humidity" : 19}
{"time" : "2017-06-02 16:48:40", "model" : "OSv1 Temperature Sensor", "sid" : 10, "channel" : 3, "battery" : "OK", "temperature_C" : 7.000}
{"time" : "2017-06-02 16:48:40", "model" : "OSv1 Temperature Sensor", "sid" : 10, "channel" : 3, "battery" : "OK", "temperature_C" : 7.000}
{"time" : "2017-06-02 16:48:48", "model" : "OSv1 Temperature Sensor", "sid" : 6, "channel" : 2, "battery" : "OK", "temperature_C" : 31.000}
{"time" : "2017-06-02 16:48:48", "model" : "OSv1 Temperature Sensor", "sid" : 6, "channel" : 2, "battery" : "OK", "temperature_C" : 31.000}
{"time" : "2017-06-02 16:48:50", "model" : "OSv1 Temperature Sensor", "sid" : 0, "channel" : 1, "battery" : "OK", "temperature_C" : 26.900}
{"time" : "2017-06-02 16:48:50", "model" : "OSv1 Temperature Sensor", "sid" : 0, "channel" : 1, "battery" : "OK", "temperature_C" : 26.900}
{"time" : "2017-06-02 16:49:11", "model" : "OSv1 Temperature Sensor", "sid" : 10, "channel" : 3, "battery" : "OK", "temperature_C" : 6.900}
{"time" : "2017-06-02 16:49:11", "model" : "OSv1 Temperature Sensor", "sid" : 10, "channel" : 3, "battery" : "OK", "temperature_C" : 6.900}
{"time" : "2017-06-02 16:49:17", "model" : "OSv1 Temperature Sensor", "sid" : 6, "channel" : 2, "battery" : "OK", "temperature_C" : 30.900}
{"time" : "2017-06-02 16:49:17", "model" : "OSv1 Temperature Sensor", "sid" : 6, "channel" : 2, "battery" : "OK", "temperature_C" : 30.900}
{"time" : "2017-06-02 16:49:20", "model" : "Nexus Temperature/Humidity", "id" : 195, "battery" : "LOW", "channel" : 1, "temperature_C" : 28.200, "humidity" : 19}
```
