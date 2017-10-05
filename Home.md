Welcome to the PimaticGUI wiki!

# Introduction
With the PimaticGUI you can easily create a graphic frontend for a pimatic environment. It does not replace Pimatic, it's not a plugin .. it simply is a seperate website to represent a friendly interface.
PimaticGUI is designed as a interface to be displayed on a tablet mounted to a wall. Off course you could use this interface anywhere you like.

PimaticGUI is designed to give the end user a graphic interface with 1 or more pages. You could make a page for every room you have. It is possible to let a page have 2 subpages based on the state of a Pimatic switch. 
For example : In the config you define the page 'Home' and in Pimatic you create ```DummySwitch``` with the name 'season'. In the config you define the 2 subpages based on the state of that device; ON = summer , OFF = winter.
When you go to the page 'Home' you will see the subpage 'Winter' when the switch if OFF and 'Summer' when the switch is 'ON'.
Just like the normal pages, subpages can have total different buttons and variables even other wallpaper or color. A other use for a subpage device could be for day and night or weekend dan normall days (and let Pimatic control the state of the switch based on rules). The possibility's are endless ;)

# Requirements
- Pimatic
- Credentials for a a Pimatic connection
- Webserver
- Little technical knowledge of HTML and Pimatic
- A few extra devices and rules in Pimatic

# Features
- Multiple pages
- Parent pages with 2 child pages, based on state of a switch
- Control and display heating and setpoint values
- Build in Nest clone
- Build in Log console
- Basic ICS calendar file support
- Custom CSS per page
- Custom background or color per page
- Configurable default page