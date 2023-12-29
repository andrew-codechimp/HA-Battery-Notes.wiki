Welcome to the HA-Battery-Notes wiki!

- [Configuration Options](#configuration-options)



## Configuration Options
You can add these options to change the default behaviour of Battery Notes by adding them to the configuration.yaml under the battery_notes: property, like so:

```
battery_notes:
  enable_autodiscovery: true
  show_all_devices: false
  enable_replaced: true
```

A restart of Home Assistant is required for the changed to take effect.

Name | Type | Requirement | Default | Description
-- | -- | -- | -- | --
enable_autodiscovery | Boolean | Optional | True | If set to true Will automatically match devices against the library and create a setup flow within the integrations page.
show_all_devices | Boolean | Optional | False | If set to true will show all devices in the manual add dropdown, rather than just those with batteries.
enable_replaced | Boolean | Optional | True | If set to false new devices added to battery notes will have the battery replaced sensor and button disabled.  Any devices you have previously added to Battery Notes you will have to disable these sensors manually, which also means you can enable specific sensors of important ones you want to track.
