This page describes how to setup SIMRacingAppsServer to use a different port. 

When port 80, the SIMRacingAppsServer's default port, is being used by another process, you have to either shutdown the offending process or change one of the processes to use a different port. The following message can be seen in the server window when another process is using the port.

**SEVERE : Address already in use: bind Port: 80: com.SIMRacingApps.Server.main(Server.java:580)[main]**

1. Look for a file in your "Documents/SIMRacingApps" folder called "settings.txt". If it does not exist, run the SIMRacingAppsServer.exe and it will create it. Click on this file to open it in Notepad. Scroll down the port variable and update it to a port that is not in use, like 8080. Save the file.
1. Close the server window and restart it. 
1. Take note of the new address in the title of the server window. You will need to use it to connect to the server from your browser. This will typically come in the form of "http://IP_ADDRESS:PORT".