Install MySQL 5.7 on Mac OSX

The instructions and the videos found on the web are either out of date, or disjointed.
Here is a very quick and dirty instruction that I wrote. Hope it works for you:

Download Mysql form:
https://dev.mysql.com/downloads/mysql/

- Select "No thanks, just start my download" , unless you have an account or wish to have one now.
- When the download is finished, you can move the dmg file to a different folder or leave it in download.
- Either way, double click the file and then
- Double click on the resulting folder and PKG 
- Installation starts.
- When it's finished, it will give you a temporary password. It's very important to record this password in order to login for the first time and change it. Taking a screenshot is advised.
- You can now close the windows and proceed.


- From your mac's System Preferences, ensure MySql is up and running, by Going to MySQL icon at the bottom
make sure "Automatically Start MySQL server on Startup" is NOT ticked, then:
Click on Start MySQL Server and watch the status go Green "Running"

- Open a Terminal windows
and you do the following:

**sudo .**

when the key sign comes asking for a password, type your Mac's password here
then

**cd /usr/local/mysql/bin**

and then

** ./mysql -u root -p**

type the installation temporary password to login 
Once in, you need to change the password to a password that makes sense to you by:

**ALTER USER 'root'@'localhost' IDENTIFIED BY 'MyNewPass';**

of course replace the MyNerPass, with a password to wish to give it.
You're set. 

If you want a simple open source Graphics interface for your newly installed MySQL, you could download and use:
https://www.sequelpro.com


Enjoy!

Salar