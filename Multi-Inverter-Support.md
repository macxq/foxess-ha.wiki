Good news! This plugin now supports multi-inverter households that have more than one FoxESS inverter.

Simply namespace your inverters within your main Home Assistant config.

Example of a two inverter household, but technically supports an unlimited number of inverters:
```
sensor:
  - platform: foxess
    name: FoxESS1 #Inverter 1
    username: foxesscloud_username
    password: foxesscloud_password
    deviceID: foxesscloud_inverter_id1
  - platform: foxess #Inverter 2
    name: FoxESS2
    username: foxesscloud_username
    password: foxesscloud_password
    deviceID: foxesscloud_inverter_id2
```

