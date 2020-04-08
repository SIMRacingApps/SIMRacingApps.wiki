https://support.avast.com/en-ww/article/Antivirus-Firewall-Application-Rules

The executable you want to add to the rule is

C:\ProgramData\Oracle\Java\javapath\java.exe

It should be added for all ports.

Or, you might need something like this based on what version you are running. Which means it needs to be changed every time you update java.

C:\Program Files\Java\jre1.8.0_241\bin\java.exe