**NOTE: This will not be available until version 1.7 of the SIMRacingApps Server**.

LIFX Lights can be purchased from http://lifx.com or on http://amazon.com. I have no affiliation with them and these links do not provide me with any revenue.

# Cloud Setup
Each light must be configured using their app to connect it to your WiFi. Once you have the light controllable from their app, then go into the settings for the light(s) you want to use in SIMRacingApps and if they are not already in the cloud, select "add them to the cloud". 

Once doing that, change the group assigned to them depending on the SRA plugin you are going to use them with. This way a plugin can control more than one light.

1. For the LIFX-Flags plugin use the group "SRA-flags".
1. TBD

NOTE: These group names are case sensitive. So type them in exactly like you see here.

# SRA Setup
The following entries must be setup in your settings.
```
LIFX-Flags = Y
LIFX-token = YourToken
LIFX-flags-brightness = 1.0
```
To obtain a token:
1. Go to https://cloud.lifx.com and login to your account.
1. Then click on your name in the upper right corner of the screen and select "settings".
1. Click on "Generate a new Token" and give it the name "SIMRacingApps" and click "Generate".
1. Copy the token it generates and paste it in the SIMRacingApps settings where is says YourToken
1. Save your settings and restart the SRA Server.

