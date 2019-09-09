# #2 Missing Required Tables

You will get this error if the BFAdminCP could not find the tables for AdKats and XpKillers Stats logger.

# #3 Could not set the encryption key

You may use [this site] (https://passwordsgenerator.net) to generate one. Set the password length to 32 and uncheck the include symbols box.

# #4 Setting up UptimeRobot

To use UptimeRobot to monitor your servers you will need to create an account on their website. Go [here] (http://uptimerobot.com/) and click on the sign-up button. Once you finish the registration process login to your account. Now click on "[My Settings] (https://uptimerobot.com/dashboard.php#mySettings)" at the top. In the lower right you should see a block labeled "API Settings". Click on the Show/hide under the Main API Key. Copy your API key and paste it in the Uptime Robot Key field under the BFAdminCP Site Settings and then click Update Settings.

Now to add your server(s) click on Game Settings under Site Management and click on the server you want to add/edit. Check the box **Add this server to Uptime Robot** and click Save Changes. Your server should have been added to Uptime Robot if it was successful. 

Now Uptime Robot will probe your servers every 5 minutes and report when it goes down or comes back online. 

# #5 Error: Connection could not be established to the game server

This will happen when the application can not connect to your game server from your web server. You will need to open the RCON port on your web server on the TCP outgoing connection.

You can find your RCON port under Site Management > Game Settings