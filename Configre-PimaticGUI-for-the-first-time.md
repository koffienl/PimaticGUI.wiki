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