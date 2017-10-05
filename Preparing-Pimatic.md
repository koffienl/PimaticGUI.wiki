Before you can use PimaticGUI you will have to make some (onetime) adjustments to Pimatic, and gather some information.
Write down all the needed information on a note so you can use them in the next chapter (..).
Note: Names of new rules, devices and variables are not mandatory, just keep in mind to use your own name everywhere in this guide.

# Find information inf Pimatic
- Find the ID of your thermostat device
- Find the ID of you heating device
- Optional: create a admin user for the PimaticGUI

# Create new device for controlling the setpoint of thermostat
* Name: ```Change Setpoint```
    * Class: ButtonsDevice
    * Buttons:
        * Name: ```setpoint-plus```
        * Name: ```setpoint-min```

# Create new variable for getting new setpoint from PimaticGUI
* Name: setpoint

# Create new rules for changing setpoint from PimaticGUI
* Name: ```setpoint plus```
    * When: ```setpoint-plus is pressed```
    * Then: ```set temp of [ID of your thermostat] to ($thermostaat.temperatureSetpoint + 0.5)```

* Name: ```setpoint min```
    * When: ```setpoint-min is pressed```
    * Then: ```set temp of [ID of your thermostat] to ($thermostaat.temperatureSetpoint - 0.5)```

* Name: ```var setpoint to thermostaat.setpoint```
    * When: ```$setpoint changes```
    * Then: ```set temp of [ID of your thermostat] to $setpoint```

# Optional: Create new device for subpages
* Name: ```GUI mode```
    * Class: DummySwitch
