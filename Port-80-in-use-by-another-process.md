This page describes how to setup SIMRacingAppsServer to use a different port.

When port 80, the SIMRacingAppsServer's default port, is being used by another process, you have to either shutdown the offending process or change one of the processes to use a different port. 

Solution: Get SIMRacingAppsServer to create the settings.txt file so you can change the port number.

1. Run the server with the -port option, "SIMRacingAppsServer...exe -port {newPortNumber}". You will have to do this from a CMD window. I like port 8080, but it really doesn't matter as long as it is not used.
  1. Not familiar with using a CMD window? Then you can create a shortcut instead. Right click on the .exe and select "Create shortcut". Right Click on the shortcut and modify the shortcut properties and add the "-port {newPortNumber}" to the "Target" field. Now run the shortcut.
1. This should have created a new folder and file in your "Documents" folder called "SIMRacingApps/settings.txt". Click on this file to open it in Notepad. Scroll down the port setting and update it. Save the file.
1. Delete the shortcut if you created one.
1. Close the server window and restart it. You can run the server without the -port option and it will use the one in the settings.txt file. This way, as you update SIMRacingAppsServer...exe, you will not have to keep recreating shortcuts to the newest version.
1. Take note of the new address in the title of the server window. You will need to use it to connect to the server from your browser. This will typically come in the form of "http://IP.ADDRESS:PORT".