Install MySQL 5.7 on Mac OSX

The instruction and videos found on the web are either out of date, or disjointed.
Here is very quick and dirty instruction that wrote. Hope it works for you:

Download Mysql form:
https://dev.mysql.com/downloads/mysql/

Select "No thanks, just start my download" , unless you have an account or wish to have one now
When the download is finished, you can move the dmg file to a different folder or leave it in download.
Either way, double click file and then
double click on the resulting folder and PKG, 
Installation starts.
when finished, it will give you a temporary password. It's very important to record this password in order to login for
the first time and change it. Taking a screenshot is advised.
you can now close the windows and proceed.


From the System Preferences, ensure MySql is up and running
Go to MySQL icon at the bottom
make sure "Automatically Start MySQL server on Startup" is NOT ticked
Click on Start MySQL Server and watch the status go Green "Running"


sudo .
cd /usr/local/mysql/bin
 ./mysql -u root -p
type the temporary password to login 
Once in, you need to change the password to a password that makes sense to you by:
ALTER USER 'root'@'localhost' IDENTIFIED BY 'MyNewPass';
of course replace the MyNerPass, with a password to wish to give it.
You're set. 

If you want a simple open source Graphics interface for your newly installed MySQL, you could download and use:
https://www.sequelpro.com


Enjoy!

Salar