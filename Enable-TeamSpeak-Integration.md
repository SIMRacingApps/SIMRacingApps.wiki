To enable TeamSpeak integration, you must enable the ClientQuery Plug-in in the TeamSpeak Software under "Settings -> Plugins". 

Currently, your car number is added to your alias and some of the Apps will show you who is talking on TeamSpeak.

# As of TeamSpeak 3.1.3 or later #
TeamSpeak added a security key that all 3rd party software must use to be able to access the client remotely. You can find your key in TeamSpeak -> Options -> Addons -> Plugins -> ClientQuery -> Settings
and either update or add an entry to SIMRacingApps Settings.txt file as follows:

teamspeak-apikey = {your key}

