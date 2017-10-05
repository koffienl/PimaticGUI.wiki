After installing PimaticGUI, you have to make some configruations to let it work and communicate with Pimatic. Edit the file js/config.js with your favorite text editor.

# Basic configuration
First you have to edit some values in the ```var config=``` section. A default installation will have the following values:
```
var config =
{
	"Device_RoomTemp": "",
	"Device_Thermostat": "",
	"Device_Heat": "",
	"calendar": false,
	"Nest_Setpoint_var": "",
	"SetpointPlus_button": ",
	"SetpointMin_button": "",
	"showNavbar": true,
	"decimals": 2,
	"bgimage": "images/home-slider-back01.jpg",
	"pimatic_protocol": "http://",
	"pimatic_address": "",
	"pimatic_port": "",
	"pimatic_user": "",
	"pimatic_password": "",
	"pimatic_cookies": false
}
```

# Device_RoomTemp
Put in the Pimatic device ID of the device that is having the temperature of the room you are monitoring

# Device_Thermostat
Put in the Pimatic device ID of your thermostat

# Device_Heat
Put in the Pimatic device ID of the device that is used for turning the heat on or off

# calendar
Can be ```true``` or ```false``` more information in chapter ()

# Nest_Setpoint_var
Name of the variable you created in chapter [Preparing Pimatic](https://github.com/koffienl/PimaticGUI/wiki/Preparing-Pimatic).

# SetpointPlus_button
ID of the 'plus' button in ButtonsDevice used for controlling the setpoint. You created this device in chapter [Preparing Pimatic](https://github.com/koffienl/PimaticGUI/wiki/Preparing-Pimatic).

# SetpointMin_button
ID of the 'min' button in ButtonsDevice used for controlling the setpoint. You created this device in chapter [Preparing Pimatic](https://github.com/koffienl/PimaticGUI/wiki/Preparing-Pimatic).

# showNavbar
Can be ```true``` or ```false```. When this parameter is ```false``` there will be no navbar with tabs and you can only see the page that is set as default.

# decimals
Enter a number to round values with this number of decimals. Recommended value: ```2```

# bgimage
Define a background image for the loading page (do not use together with parameter ```bgcolor```

# bgcolor
Define a background color for the loading page (do not use together with parameter ```bgimage```

# pimatic_protocol
Define the protocol for the Pimatic connection. Use ```http://``` or ```https://```

# pimatic_address
Define the FQDN of IP address where Pimatic is running

# pimatic_port
Define the port Pimatic is listening to

# pimatic_user
Define the Pimatic username for the connection. Leave blank for login with password prompt.

# pimatic_password
Define the Pimatic password for the connection. Leave blank for login with password prompt.

# pimatic_cookies
Can be ```true``` or ```false```. When cookies is to ```true``` and paramters ```pimatic_user```and ```pimatic_password``` are left blank, the username and password is stored (plaintext!) in a session cookie.