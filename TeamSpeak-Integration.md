To enable TeamSpeak integration, you must enable the ClientQuery Plug-in in the TeamSpeak Software under "Settings -> Plugins". 

Currently, your car number is added to your alias and some of the Apps will show you who is talking on TeamSpeak.

# SIMRacingApps Settings #
```
teamspeak = Y or N - To enable or disable the TeamSpeak integration. Default is Y.
teamspeak-client = The host where TeamSpeak is running. Default is localhost.
teamspeak-carnumber = Does SRA prepend you car number to your alias. Default is Yes.
```

# As of TeamSpeak 3.1.3 or later #
TeamSpeak added a security key that all 3rd party software must use to be able to access the client remotely. You will need to be using SIMRacingAppsServer version 1.2 or greater. You can find your key in TeamSpeak -> Options -> Addons -> Plugins -> ClientQuery -> Settings. Then, either update or add an entry to SIMRacingApps Settings.txt file as follows:

teamspeak-apikey = {your key}

