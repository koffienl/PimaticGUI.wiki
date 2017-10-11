To add a new page you have to edit 2 files. First the ```config.js``` and second the ```index.html```.

# ```config.js```
Look for the variable called ```tabs``` in this file. Take a close look on how this variable is build.
For this example we will build a new page called 'Home' with a orange background color, no addiotional CSS, no subpages and set it as default:

```
	{	
		"name": "Home",
		"default": true,
		"disabled": false,
		"bgcolor": "orange",
		"hasSubPages": false
	}
```

# ```index.html```
Look for the section ```<!-- START ADDING PAGES HERE -->``` and add the following HTML code below that line:
```
		<div class="container body-content slideRight" id="Home"  style="display: none;">
			<div class="frontti">
				<div class="row">
					<div class="col-md-4">
						<div class="panel panel-default">
							<div class="panel-body">
							Row1, column 1
							</div>
						</div>
					</div>
					<div class="col-md-4">
						<div class="panel panel-default">
							<div class="panel-body">
							Row 1, column 2
							</div>
						</div>
					</div>
					<div class="col-md-4">
						<div class="panel panel-default">
							<div class="panel-body">
							Row 1, column 3
							</div>
						</div>
					</div>
				</div>
				<div class="row">
					<div class="col-md-4">
						<div class="panel panel-default">
							<div class="panel-body">
							Row 2, column 1
							</div>
						</div>
					</div>
					<div class="col-md-4">
						<div class="panel panel-default">
							<div class="panel-body">
							Row 2, column 2
							</div>
						</div>
					</div>
					<div class="col-md-4">
						<div class="panel panel-default">
							<div class="panel-body">
							Row 2, column 3
							</div>
						</div>
					</div>
				</div>
			</div>
		</div>
```

Save the changes and refresh your PimaticGUI.
You should see something like this:
![](https://github.com/koffienl/PimaticGUI/raw/master/screenshots/pimatic-gui-home.PNG "")

Now you can start adding buttons, timers, device information, contact/presence information or a calendar.