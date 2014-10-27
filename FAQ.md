# FAQ #2 - Missing Required Tables

You will get this error if the BFAdminCP could not find the tables for AdKats and XpKillers Stats logger.

# FAQ #3 - Could not set encryption key

You will get this error if the BFAdminCP could not write to the file `app.php` located in` ~/app/config`. This can be fixed by setting that file to 0777 and then refreshing the page or you can set it manually by generating a random 32 character alphanumeric string. You may use [this page] (http://api.gamerethos.net/random_key) I created to generate one for you. This is done by laravels `str_random()` function.