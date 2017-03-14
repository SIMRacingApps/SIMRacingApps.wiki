Voice Attack is speech recognition software that can respond to voice commands. It can be found at http://www.voiceattack.com. There is a trial version that is limited to 20 commmands, but the paid version (USD$10 at the time of this post) is well worth it to get unlimited commands. You also have to use the registered version to be able to import the profile I have provided in the releases.

You can use VA to control other applications by sending key strokes to them. But that can be problematic if the SIM is not in the right mode to receive those key strokes. So, when SIMRacingApps Server is running, you can use URLs to send/receive values to the SIM that will always work. A complete list of the URLs can be found in the API documentation at http://simracingapps.com/docs/JavaScriptDoc/index.html.

Also, VA's volume is a little low and hard to hear. So, I use Voice Meeter Banana found at http://vb-audio.pagesperso-orange.fr/Voicemeeter/banana.htm to mix the sound coming from VA and the SIM and then output it to my speakers. It works by creating 2 virtual sound devices that you can make your default and map your SIM sound to the other. Unfortunately, VA will only use the default Windows device, so you have to make one of the virtual ones the default.

I have posted my VA profile with every release at http://download.SIMRacingApps.com for you to download and modify for yourself.

In this example, I will use the URL to get the number of laps to go and say them to me.

1. From the VA main screen, click the pencil to edit the commands for the selected profile. You can also create a new profile.
1. Click on the "New Command" button.
1. In the "When I say:" box enter "Laps To Go".
  1. Note: you can also bind this to a button as well.
1. In the "When this command executes" box, click the "Other" button and select "Advanced -> Set a Text Value".
1. In the "Variable Name" box, give it a name like "LapsToGo".
1. Now select the "Value from file/URI" radio button and enter "http://localhost/SIMRacingApps/Data/Session/LapsToGo?output=value" in the box.
  1. Note: The URI is prefixed with the address of your server and ends with the API call to make. I used localhost here instead of your IP. Either will work. The parameter "output" is set to the value "value" to indicate we only want the value returned and not the entire JSON result.
1. Now click "OK" to get back to the "Edit Command" window.
1. Add another command in the sequence to say the result by clicking the "Other" button and selecting "Sounds -> Say something with Text-To-Speech".
1. In the box enter "There are {TXT:LapsToGo} laps to go.". Note the syntax here to get to say the value of the variable, not the variable itself. Remember to use the same variable name in both places. I also believe the case must match.

And that's it. If you have VA setup correctly you should be able to say "Laps To Go" and it will tell you. Hope this is enough to get you started. You can also call the "set*" API to change tires, add fuel, etc.

Hope you have a lot of fun with this one.