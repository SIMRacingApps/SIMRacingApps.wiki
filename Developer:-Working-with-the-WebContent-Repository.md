If you are a HTML/Javascript/CSS developer and wish to help out, you are in the right place. You do not have to be a GitHub expert, but you will have to have a GitHub account to submit a pull request. So follow these steps.

1. Install Git on your computer.
1. On the https://github.com/SIMRacingApps/SIMRacingAppsWebContent page, click the "fork" button.
1. From your forked repository, select "clone or download" button and select clone or copy the url if you are using Git.
1. To test, you will bypass the launcher and run java directly. In the parameters, you will be passing in the path to where your clone is.
   ```
   java.exe -Xms256m -Xmx512m -Djna.nosys=true -classpath "{PathToDocumentsSRA};{PathToClone};{PathToServer.exe}" com.SIMRacingApps.Server

   Example:
   java.exe -Xms256m -Xmx512m -Djna.nosys=true -classpath "c:\Users\jfgil\Documents\SIMRacingApps;C:\Users\jfgil\Documents\GitHub\SIMRacingAppsWebContent;C:\Users\jfgil\OneDrive\SIMRacingApps\SIMRacingAppsServer_1.6_Build_BETA-2018.02.13.exe" com.SIMRacingApps.Server
   ```
1. Commit your changes to your fork and push the changes to GitHub in your fork.
1. Create a pull request.