When you want to display a Pimatic device you need to know the ID used in Pimatic.
There are different approaches for different type of devices.
To find the ID simply locate the device on your Pimatic website. Click on the name/text of the device. A black popup will be displayed. Click on ```Edit Device```. In the new window the first input field contains the name, second contains the ID.
A other method to find the device: Click on the upperleft hamburger in Pimatic and click on ```devices```. Find the device in the list and click on it.

Some devices have more than 1 attributes. Let's take the ```SystemSensor``` plugin for example. You can have from 1 to 9 attributes configured in the device (CPU, memory, temperature, etc.). If you want to display the values of these kind of devices, you not only need the ID of the device, but also the extra attributes.
If the ID of your ```SystemSensor``` device is ```systeminfo``` and you want to display the CPU and memory values, write down the ID ```systeminfo``` and attributes ```cpu``` and ```memory``` 