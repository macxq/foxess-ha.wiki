With the v0.2 there is an not backward compatible configuration change:

```yaml
foxess:
  foxesscloud_username:
   password: foxesscloud_password
   devices: 
      device_name: foxesscloud_inverter_id
```

so most basic config with one device will look like:
```yaml
foxess:
        joe@gmail.com:
         password: $ecret4
         devices: 
            FoxESS: aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeee5
```
where Foxess `username` is `joe@gmail.com`, `password` is `$ecret4` and `device_id` is  `aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeee5` will be configured in HA with prefix `FoxESS`