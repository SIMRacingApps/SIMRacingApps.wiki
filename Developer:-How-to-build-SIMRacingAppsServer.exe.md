** Work in Process. I will remove this message when I've completed this page. **

** So far this will get Eclipse up and working. You can also create an unsigned exe file**

** Left to document is now to create your own self signed certificates and build a signed version **
# Skill Sets
If you are thinking about working on the SIMRacingApps project, there are 2 distinct skill sets needed. For working on the server, it's 100% written in Java 8. For working on Apps and Widgets, they are written in HTML/CSS/JavaScript using then Angular 1.5 JavaScript library. 

The server API was loosely based on my understanding of the REST API standard (https://restfulapi.net) as much as possible. I say loosely because you will see I implemented it all with the "GET" protocol. This allowed me to be able to create new API functions in Java and map them to the Servlet interface dynamically just by using a naming convention of starting the methods with (get and set).
## HTML5/JavaScript/CSS using AngularJS library
The client side Apps and Widgets were designed to be called from a standard HTML5 compliant browser. I chose to use Electron (https://www.electronjs.org) as the client for Windows due to the ability to control the size and positioning of the apps (which you cannot do in a browser). A key feature of Electron is the ability to set the window to stay on top of other windows. This was critical to be able to overlay them on the simulator's window.

JavaScript is heavily used with the aid of the Angular 1.x JavaScript library. Each widget is configured as an extension to the HTML document as an element to allow multiple widgets to be added on the same app.
## Java
Although you can use any standard Java implementation, I have chosen to use Corretto from Amazon (https://docs.aws.amazon.com/corretto/latest/corretto-8-ug/downloads-list.html). Download and install The JDK for version 8.
### Embedded WebServer and Servlet Containers using the Jetty 9 implementation (https://jetty.org)
### Optional, Windows API Using JNI (Java Native Interface)
# Git and GitHub
## Clone or not to Clone
Cloning is the process of making a copy of a repository. If you do this on the GitHub website, it will make a copy of the repository under your name. You will need to do this if you intend on committing any of your changes to GitHub and sharing your repositories. If you do not intend on committing your changes, then you can issue the clone commands from Eclipse (see below) and it will simply copy them to your hard drive. You can still commit your changes; it will just be saved locally on your computer. It's up to you to backup these repositories yourself.
## Repositories
### SIMRacingApps
Git URI = https://github.com/SIMRacingApps/SIMRacingApps.git
### SIMRacingApps.github.io
Git URI = https://github.com/SIMRacingApps/SIMRacingApps.github.io.git
### SIMRacingAppsServer
Git URI = https://github.com/SIMRacingApps/SIMRacingAppsServer.git
### SIMRacingAppsSIMPluginiRacing
Git URI = https://github.com/SIMRacingApps/SIMRacingAppsSIMPluginiRacing.git
### SIMRacingAppsElectron
Git URI = https://github.com/SIMRacingApps/SIMRacingAppsElectron.git
### SIMRacingAppsWebContent
Git URI = https://github.com/SIMRacingApps/SIMRacingAppsWebContent.git
# Eclipse
Although you can you use your favorite IDE, I have chosen Eclipse (https://www.eclipse.org/downloads/download.php?file=/technology/epp/downloads/release/oxygen/R/eclipse-committers-oxygen-R-win32-x86_64.zip). This is an older version that will work with Java 8. The setup should be similar with other IDEs. Eclipse is delivered as a ZIP file. You will need to extract the folder called "eclipse" to the location of your choice. After extracting, navigate to the "eclipse" folder and right click on the "eclipse.exe" and create a short-cut. You will use this to launch Eclipse.

First thing to do is to navigate to Help->Check for Updates and install all the updates.
## Eclipse Setup
### Eclipse Preferences
1. In the repositories are key Eclipse configuration files that you will need to look at to use with other IDEs, .project and .classpath.
1. When launching Eclipse the first time, it will ask for the workspace folder. This can be anything you want. All the settings that follow will be saved in that workspace.
1. Navigate to Window->Preferences->Java->Installed JREs. Verify that Eclipse detected the Corretto JDK. It is installed (i.e. C:\Program Files\Amazon Corretto\jdk1.8.0_432). It will auto populate the JRE System Libraries. Change the JRE Name to "jdk1.8" as you can just come back here whenever you update the JDK and just change version and the all the other settings will reference it by this name. After adding click the check box to make it the default.
1. Change to the Git Perspective by following this path, Window->Perspective->Open Perspective->Other->Git. You should now see a link to "Clone a Git Repository". After clicking that link choose "Clone URI" and then "Next". Paste one of the URI's above. If you cloned the respitories on GitHib, then give the URI to your cloned copy, click "Next". We only want the "master" branch, unselect any other branches shown here and click "Next". Now you can select where to put the cloned repository on your system. As you clone the other repositories, put them all in the same folder. Repeat cloning all of the repositories listed above using the button on the toolbar since the link will no longer be displayed.
1. Right Click on each of the repositories and select "Import Projects". Do not include nested projects, just the main one from each repository.
1. Change to the Java Perspective following the same path as before. I like to open the "Project Explorer" view.
1. Right click on "SIMRacingAppsServer" project and select "Java Build Path". Open the "Libraries" tab where you will select the "Jetty Distribution...". Then click the "Edit" button on the right. In the next dialog box, click "User Libraries". In the next dialog click "Import". Navigate to the Jetty Distribution folder in the SIMRacingAppsServer folder on your hard drive and select the "jetty.userlibraries" file. This should list all the .jar files from the library. This should force the project to rebuild and get rid of most errors.
## Eclipse Running and Debugging
1. Navigate to Run->Run Configurations.
1. Double click Java Application and give it a name.
1. Under the "Main" tab, select SIMRacingAppsServer as the project and com.SIMRacingApps.Server (Server - com.SIMRacingApps) as the Main class.
1. Under the "Classpath" tab, select the User Entries. Over on the left click "Add Projects" and select SIMRacingAppsSIMPluginiRacing.
1. Now you can click "Run" and a Console window will open showing the output of the server process. At the end of the messages you will see an error that Electron cannot be found, but that's ok we haven't configured that yet. Instead click this http://localhost and the SRA menu should load.
1. To debug, Navigate to Run->Debug Configurations, select the same Java Application you just created and click "Debug". 
1. Debugging is a very advanced subject, and I cannot even begin to teach it here. There's plenty of resources on the web.

This process should be used while working on your changes. The next section will go into how to create the SRA Server executable using Launch4j.
### Electron
To enable Electron to be launched when running or debugging from Eclipse, go to the Run Configuration->Arguments tab add the following line.

`-electron-apps "${workspace_loc:/SIMRacingAppsElectron}"`
## Build Processes
There are several steps to building the executable and certain 3rd party tools are used. The following steps will guide you on how to obtain and install these tools, if you don't already have them.
### Ant Setup
I use Ant build files to automate the process of building the server executable. This involves making the jar files, creating the java doc files, and signing the executable. Ant should have been already installed with your Eclipse installation. Follow these steps to setup Ant in Eclipse.
1. Open the Ant view by navigating to Window->View->Ant.
1. Click the icon on the Ant tab that says "Add Buildfiles".
1. Add the SIMRacingAppsSIMPluginiRacing/build.xml file.
1. Also add the SIMRacingApps/build.xml file.
### Build exe
At this point everything should be setup to build the exe file. In the "Ant View" under "SIMRacingApps-exe", double click on "exe". This will start the build process. If all works well, the last line in the console log will be the exe has been created and it will show you the path to where it is.

There may be errors or warnings in the build log. For example, we haven't installed "node". Node is used to create the help files from the JavaScript files in the SIMRacingAppsWebContent Project. It is totally optional. You just want get any help when you click on the App or Widget descriptions in the menu.

If you want to distribute the exe to others, it is recommended to "sign" it with a certificate. You don't have to, but Windows may complain when you try to run it that it is not safe. The following instructions document how to create your own self signed certificate. If you want to get it signed by a third party, you'll have to research how to do that. What I've found it's quite costly to the tune of $400 a year that you pay to a Certificate Authority. That's why I chose to distribute SRA using a self signed certificate. There are pros and cons, but the main reason is it prevents a virus from attaching itself to the exe file.
### Build Plugin(s)
Each SIMRacingAppsPlugin will have it's own build.xml file. Before running the build you can edit the build.xml and update the version properties to the desired values. Please do not remove my name from the copyrights, but you can add your name. I give you the right to use this software, not own it. There are several targets in the build file, sra, version, and build are the main ones.
1. sra = builds an SRA file of the plugin that can be posted for downloading and installing on SRA instances in the field. Plugins do not have to be built into the executable, but they can.
1. version = generates the version file for the plugin by writing the properties to a version.properties file. If the version hasn't changed, it will change the date to the current date. I recommend running this "version" target anytime you have updated the plugin. The main build process will not automatically change the versions of the plugins.
1. build = compiles all the java files to prepare them for distribution.
### Build Signed Server
#### Creating the Certificate file
### Installing Node (optional)
