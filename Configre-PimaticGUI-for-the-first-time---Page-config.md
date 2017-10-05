When you have done the basic configuration, you can edit the pages ans subpages. Edit the file js/config.js with your favorite text editor.
A default installation will have the following values:
```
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