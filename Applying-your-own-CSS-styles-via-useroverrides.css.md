To be able to add your own CSS statements to customize SRA just for you, every App includes the "useroverrides.css" file when it renders the page. This file should be created in your "Documents/SIMRacingApps" folder (As of 1.6 you can get to this from the main menu and it will create it for you). All Apps and Widgets are assigned unique class names to all of their elements. This makes it easy to address a specific widget living in another App or Widget. 

There are two ways to discover the class names and what elements they control. One is through your browser's debugger and the other is looking at the source at http://github.com/SIMRacingApps/SIMRacingAppsWebContent under the apps or widgets folders. Most browsers activate the debugger by pressing F12 (some use Ctrl-Shift-I). Most debuggers will let you change the CSS values and see the results in real-time, but you cannot save them. Once you like what you see, put the same values in the useroverrides.css file manually, then refresh the page, Ctrl-R in most debuggers, to confirm it works. **_(NOTE: I have a break point set so you can grab control before anything runs and set your own break points. For this exercise, you simply need to click the green arrow to continue execution)_**

Here is an example of how to address the LapTiming widget only when it is running from the WidgetLoader App. The background color is set to black with a 30% opacity. The corners are rounded using percentages so they scale to any size. **_(NOTE: In Overwolf and Electron, you have to click the "Transparent" option to enable the ability to use opacity in the CSS background-color. Standard browsers do not have this as an option)_**
```
.SIMRacingApps-App-WidgetLoader
.SIMRacingApps-Widget-LapTiming {
    background-color: rgba(0,0,0,.3);
    border-radius: 3% / 4%;
}
```
There is a lot of information on CSS on the web. I cannot even pretend to address what you can do with it here. For more information on background colors, see http://www.w3schools.com/cssref/css_colors_legal.asp, and for border radius, see http://www.w3schools.com/cssref/css3_pr_border-radius.asp.