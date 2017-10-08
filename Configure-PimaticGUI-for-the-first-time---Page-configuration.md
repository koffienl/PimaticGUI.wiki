When you have done the basic configuration, you can edit the pages ans subpages. Edit the file js/config.js with your favorite text editor.
A default installation will have the following values:

```
var tabs = 
[
	{
		"name": "Metro",
		"default": true,
		"disabled": false,
		"bgcolor": "#091A46",
		"css": "css/metro-bootstrap.css",
		"hasSubPages": false
	},
	{
		"name": "Child1", 
		"default": false,
		"disabled": false,
		"hasSubPages": false,
		"bgimage": "images/42.jpg"
	},
	{
		"name": "Child2", 
		"default": false,
		"disabled": false,
		"hasSubPages": false,
		"bgimage": "images/46.jpg"
	},
	{
		"name": "Nest",
		"default": false,
		"disabled": false,
		"bgcolor": "#000000",
		"hasSubPages": false,
		"onShow": "nestbgcolor"
	},
	{
		"name": "Log",
		"default": false,
		"disabled": false,
		"bgcolor": "black",
		"hasSubPages": false
	}
];

```

As you can see, there are 5 pages defined: ```Metro```, ```Child1```, ```Child2```, ```Nest``` and ```Log```. You can edit these names and settings to your own situation, this is just something to get you started with.

# Child1
A sample page with different type of devices to the possibility's of PimaticGUI

# Child2
Slightly changed version of ```Child2```, again to show that is possible.

# Metro
This page is a demo to show you can use a optional CSS file to get a total other look. When displaying the ```Metro```page it will load the CSS. The CSS file is based on project http://talkslab.github.io/metro-bootstrap/components.html

# Nest
This is a buildin page. When your configuration is setup correct, you can see the current room temperature and setpoint in a 'nest clone' like page. The ring slider is used to change the current setpoint.
When heating is on, a flame is displayed in the ring.

# Log
This is a buildin page. It simmply show all the information the websocket receives from pimatic. Just a gimmick.

```

In the ```js``` folder is a second config file called ```config-with-parent.js``` this file contains a sample on how to use Parent and Child pages. If you want to use this, please copy the contents into ```config.js```.
Caution : you *must* configure a working device in the ```SubPagesConfig````!
var tabs = 
[
	{
		"name": "Parent", 
		"default": true,
		"disabled": false,
		"hasSubPages": true,
		"SubPagesConfig":
		[
			{
				"device": "gui-mode",
				"true": "Child1",
				"false": "Child2",
				"currentSubPage": ""
			}
		],
		"SubPages":
		[
			{
				"Child1":
				[
					{
						"bgcolor": "green"
					}
				],
				"Child2":
				[
					{
						"bgcolor": "orange",
					}
				]
			}
		]
	},
	{
		"name": "Metro",
		"default": false,
		"disabled": false,
		"bgcolor": "#091A46",
		"css": "css/metro-bootstrap.css",
		"hasSubPages": false
	},
	{
		"name": "Nest",
		"default": false,
		"disabled": false,
		"bgcolor": "#000000",
		"hasSubPages": false,
		"onShow": "nestbgcolor"
	},
	{
		"name": "Log",
		"default": false,
		"disabled": false,
		"bgcolor": "black",
		"hasSubPages": false
	}
];
```

As you can see, there are 4 pages defined: ```Parent```, ```Metro```, ```Nest``` and ```Log```. You can edit these names and settings to your own situation, this is just something to get you started with.

# Parent
This page is a somewhat virtual page, it doesn't exist in the index.html. It is a placeholder for 2 child pages. These child pages will be displayed based upon the state of a device (in this sample config a switch with the ID ```gui-mode```. On the GUI you will see the page named as ```Parent```, but depending on the state of the switch it will show ```Child`````or ```Child2```.

# Metro
This page is a demo to show you can use a optional CSS file to get a total other look. When displaying the ```Metro```page it will load the CSS. The CSS file is based on project http://talkslab.github.io/metro-bootstrap/components.html

# Nest
This is a buildin page. When your configuration is setup correct, you can see the current room temperature and setpoint in a 'nest clone' like page. The ring slider is used to change the current setpoint.
When heating is on, a flame is displayed in the ring.

# Log
This is a buildin page. It simmply show all the information the websocket receives from pimatic. Just a gimmick.

---
Apart from some specific Parent/Child settings, you can use the following paramters for creating pages:

# name
Name of the page. This is case sensitive. The HTML part has to have the same name to work.

# default
Can be ```true``` or ```false```. Configure if this page has to be the default page to switch to when loading the PimaticGUI.

# disabled
Can be ```true``` or ```false```. When set to ```false``` the page is not showed on the navbar

# hasSubPages
Can be ```true``` or ```false```. When set to ```true``` you have to add additional configuration for the child pages. More can be found later in this chapter.

# bgcolor
Set the color for the background. You can use any value valid in HTML or CSS. Can't be used together with ```bgimage```.

# bgimage
Set a wallpaper for the background. Can't be used together with ```bgcolor```.

# css
Load addiotional CSS file when displaying this page.

# onShow
Advanced use only! You can define a JS function to run when the user selects this page.

# Creating a Parent with Child pages
When you want to have a parent with child's you need a device (switch) to control which child to display (see https://github.com/koffienl/PimaticGUI/wiki/Preparing-Pimatic). For each child you can configure the ```bgcolor``` or ```bgimage```
Childnames are case sensitive. The HTML part has to have the same name to work.