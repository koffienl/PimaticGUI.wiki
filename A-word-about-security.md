To get and talk with Pimatic, the PimaticGUI has to make a connection with a username and password. This password can be stored in the ```config.js```, but will be save plaintext and accessible for everyone.
It is advisable to only publish the site over a SSL connection, and have the connection to Pimatic over SSL as well.
For passing the credentials to Pimatic, you have 3 options:

# Storing the credentials in the config (insecure, user friendly)
You store the username and password in the ```config.js``` and everything works without any user interaction. Anyone who knows the URL can control your pimatic through PimaticGUI. When using a public computer the ```config.js``` (with the credentials and Pimatic address in it) will be retrievable from the local cache.

# No credentials in the config, with cookies (more secure, not very user friendly)
You leave the ```pimatic_username``` and ```pimatic_password``` fields empty in the ```config.js``` but set the value ```pimatic_cookies``` to true.
When you login, you will be asked for credentials. These credentials will be save (plaintext!) in session cookies. As long as your browser is open you will not have to login again.

# No credentials in the config, no cookies (most secure, not user friendly)
You leave the ```pimatic_username``` and ```pimatic_password``` fields empty in the ```config.js``` and set the value ```pimatic_cookies``` to false.
When you login, you will be asked for credentials. Everytime you refresh the page, you have to login again

# Add extra security with your webserver
Depending om the webserver you use, you could add an extra layer of security to PimaticGU. Store the credentials in the ```config.js``` and configure the webserver to ask for a username and password when a client from outside your local network aks for the website:

```
<VirtualHost *:80>
        ServerName pimaticgui.com

    <Location />
        AuthType Basic
        AuthName "Restricted Files"
        AuthUserFile /usr/local/apache/passwd/passwords
        Require user pimaticgui
  Order allow,deny
  Allow from 192.168.1
  Satisfy any
    </Location>
</VirtualHost>
```