# #2 Missing Required Tables

You will get this error if the BFAdminCP could not find the tables for AdKats and XpKillers Stats logger.

# #3 Could not set encryption key

You will get this error if the BFAdminCP could not write to the file `app.php` located in` ~/app/config`. This can be fixed by setting that file to 0777 and then refreshing the page or you can set it manually by generating a random 32 character alphanumeric string. You may use [this page] (http://api.gamerethos.net/random_key) I created to generate one for you. This is done by laravels `str_random()` function.

# #4 Setting up UptimeRobot

To use UptimeRobot to monitor your servers you will need to create an account on there website. Go [here] (http://uptimerobot.com/) and click on the sign-up button. Once you finish the registration process login to your account. Now click on "[My Settings] (https://uptimerobot.com/dashboard.php#mySettings)" at the top. In the lower right you should see a block labeled "API Settings". Click on the Show/hide under the Main API Key. Copy your API key and paste it in the Uptime Robot Key field under the BFAdminCP Site Settings and then click Update Settings.

Now to add your server(s) click on Game Settings under Site Management and click on the server you want to add/edit. Check the box **Add this server to Uptime Robot** and click Save Changes. Your server should have been added to Uptime Robot if it was successful. 

Now Uptime Robot will probe your servers every 5 minutes and report when it goes down or comes back online. 

# #5 Error: Connection could not be established on live scoreboard

This will happen when the application can not connect to your game server from your web server. You will need to open the RCON port on your web server on the TCP outgoing connection.

You can find your RCON port under Site Management > Game Settings