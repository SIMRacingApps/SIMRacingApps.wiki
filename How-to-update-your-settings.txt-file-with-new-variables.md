Each new release may have new commented entries added to the default settings.txt file. The problem is, that file is only written to your "Documents/SIMRacingApps" folder if it doesn't already exist. The new entries cannot be seen in your file, because I don't want to overwrite your custom settings.

There are 2 ways to get the new stuff in your file.

### Easiest: Get newest file and reapply your customizations.

1. Close down the server.
1. In the "Documents/SIMRacingApps" folder, rename your settings.txt file to something else, like "settings.2016-02-17.txt".
1. Restart the server. It will create a new settings.txt file with all the updated comments, but with the default values.
1. Manually copy/paste your custom settings from your backup file to the new settings.txt file.
1. Restart the server.

### Expert: Copy new variables from the default.settings.txt file.

You can also do this the other way around and copy new variables and comments from the default.settings.txt file into yours. Open the source file [settings.txt](https://github.com/SIMRacingApps/SIMRacingAppsServer/blob/master/src/com/SIMRacingApps/default.settings.txt) with Notepad.

1. Close down the server.
1. Copy/Paste the new stuff to your "Documents/SIMRacingApps/settings.txt" file. Save the file.
1. Restart the server.