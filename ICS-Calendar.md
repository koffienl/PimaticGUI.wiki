PimaticGUI supports some basic ICS calendar support.
When enabled, it looks for a file called ```basic.isc``` in the webroot of the PimaticGUI site. Every 5 minutes the ICS file is reloaded and parsed again.
Appointments found for the current date or next date are put on the GUI, together with information about duration. It's not perfect, but works good enough for simple family appointments.

By default the calendar is disabled. To enable it change the option ```calendar``` to ```true``` in the ```config.js``` file (see https://github.com/koffienl/PimaticGUI/wiki/Configure-PimaticGUI-for-the-first-time---Basic-configuration#calendar)

Appointments parsed by the code from the ICS file are put in HTML element with ID ```calendar-today``` and ```calendar-tommorow```. More information chapter (..)