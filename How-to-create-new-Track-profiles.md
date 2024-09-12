When a new track or new track configuration comes out, SRA needs a profile to be created that tells it how to draw the track. iRacing doesn't provide this information automatically. It comprises of the following steps that I will describe in detail. You can refer to https://github.com/SIMRacingApps/SIMRacingAppsServer/tree/master/src/com/SIMRacingApps/Tracks for lots of examples.

# Updated Track name
  1. Sometimes iRacing updates the track and gives it a new name. Usually with the year in the name. When that happens, you can map each of the old configurations to the new name by updating the "Documents\\SIMRacingApps\\settings.ini" using the following format. You can find the names of the tracks in the "\\Program Files (x86)\\iRacing\\tracks" folder.
     1. [newTrackName]\_[layoutName] = [oldTrackName]\_[layoutName]
        1. For Example: daytona_2011\_oval = daytona\_oval
     1. If changes need to be made, then copy the old name to the new name and update it using the following directions
# Create a folder to put the files in. Each file will be outlined in these steps.
  1. Create the folder "Documents\SIMRacingApps\com\SIMRacingApps\Tracks"
# Create a new profile using this pattern, "[trackname]\_[layout].json"
  1. Copy/Paste the contents from https://github.com/SIMRacingApps/SIMRacingAppsServer/blob/master/src/com/SIMRacingApps/Tracks/default.json into Notepad.
  2. Determine how iRacing names the track by looking in the "\\Program Files (x86)\\iRacing\\tracks" folder. The [trackname] should be replaced with the name of the track as found in this folder.
  3. Determine how iRacing names the layout by looking in the "\\Program Files (x86)\\iRacing\\tracks\\[trackname]" folder. The [layout] should be replaced with the name of the layout(s).
  4. For each of the tracks and each of the layouts, do a "Save As" in Notepad Notepad using the pattern given. **Important, change the "Save as type" to "All Files (*.*)" or Notepad will add a .txt on the end of your filename. The file extension should be json. **
# Update the GPX section in the [trackname]_[layout].json file.
  1. Create GPX files describing the layout of the track. You will create 2 files, one for the normal track and one for pit road.
     1. Copy/Paste the contents from https://github.com/SIMRacingApps/SIMRacingAppsServer/blob/master/src/com/SIMRacingApps/Tracks/default-ONTRACK.gpx into a new Notepad file. 
     1. Start SRA and iRacing and load a test session the [trackname] and [layout] you are working on.
     1. Click on these links and update the following section with those values.
        1. http://localhost/SIMRacingApps/Data/iRacing/WeekendInfo/TrackLatitude?output=value
        1. http://localhost/SIMRacingApps/Data/iRacing/WeekendInfo/TrackLongitude?output=value
        1. \<wpt lat="?" lon="?"\>
     1. Now "Save As" the file in the tracks folder using this pattern, "[trackname]\_[layout]-ONTRACK.gpx".
     1. Navigate to http://www.gpxeditor.co.uk and load the gpx file. You will get a warning that certain features will be only available in the paid version, but the paid version is not required to complete the task. Close the warning window and continue as follows.
        1. Right click and "Draw new Route".
        1. Click on the "Start/Finish" line to create the starting point of the route. Continue clicking in the direction the cars will travel with this [layout]. You should end up at the same point you started. Create as many points as needed to smooth out curves and bends in the track. You should use the "OSM" view to be sure SRA draws the route on top of it, because SRA uses OSM to render the map. "Satellite" view is nice to find the Start/Finish or other real objects to get your bearings.
        1. When you're done, save the route with the same filename you opened.
        1. Repeat these steps for the "[trackname]\_[layout]-ONPITROAD.gpx" file, but this time have the route follow pit lane. It may be easier to copy the ONTRACK file as a starting point and just edit the route.
     1. Update the "GPX" section of the file with the names of these files.
# Update the Latitude and Longitude in the [trackname]_[layout].json file.
  1. The Lat/Lon values that iRacing provides is the location at the "Start/Finish" line. SRA requires them to be the center of the track, or what would be the center of the Track Map widget. 
     1. To get these coordinates, right click near the center in the gpxeditor and select copy coordinates.
     2. Paste these coordinates in the Latitude first, then the Longitude second.
# Update the Resolution in the [trackname]\_[layout].json file.
  1. To determine the Resolution it takes a bit of trial and error. It's the number of meters per pixel when drawn in the Track Map Widget's 800x480 window. Smaller tracks will be around 1 to larger tracks around 4.
# Update the North in the [trackname]\_[layout].json file.
  1. This is used to tell the Track Map widget what degrees is "UP" when it draws the map. 270 represents true north based on how the gpxeditor displays it. You can use this value to rotate the track so the "Start/Finish" is at the bottom of the widget, or whatever you would like it to be. The only requirement is the value cannot be zero(0.0), but with decimals you can get very close to it.
# Update the FinishLine in the [trackname]\_[layout].json file.
  1. After you have completed determining the "North" value, you can also use the "FinishLine" value to rotate the Start/Finish line, so that it crosses the track perpendicular.
  1. Install the Protractor Chrome Extension, then load this widget, http://localhost/SIMRacingApps/apps/WidgetLoader?widget=TrackMap&MAPLAYER=OSM&SHOWMAP=Y&SHOWFLAGS=N&SHOWWINDGAUGE=N&SHOWWEATHER=N&SHOWTITLE=N&SHOWINFO=N&TEXTTYPE=percentage&INTERVAL=160&SHOWPATH=N. The protractor's north is 90, but SRA is 270. Use it to get the distance in degree's from 90, then add/subtract that from 270 to put in this setting.
# Update the MergePoint in the [trackname]_[layout].json file.
  1. The MergePoint is the percentage of distance from the Start/Finish to the blue cone or merge point of most tracks.
  1. Drive the car to the blue cone and stop, the click on this link to get the percentage.
     1. http://localhost/SIMRacingApps/Data/Car/ME/Lap/COMPLETEDPERCENT?output=value
# Update the Images section in the [trackname]\_[layout].json file.
  1. Open the Track Map widget using the following link and capture a screen shot of the interior of the window.
     1. http://localhost/SIMRacingApps/apps/WidgetLoader?widget=TrackMap&MAPLAYER=OSM&SHOWMAP=Y&SHOWFLAGS=N&SHOWWINDGAUGE=N&SHOWWEATHER=N&SHOWTITLE=N&SHOWINFO=N&TEXTTYPE=percentage&INTERVAL=160&SHOWPATH=N
     1. Save the image as a PNG file using this pattern, "[trackname]-MAP.png". The size of the image should be 800x480, but the widget may resize it for you. Give it a try. If not, resize the image using the image editing software of your choice.
     1. Update the Images section of the profile with this name.
# Testing
  1. Once all of the files have been created, start SRA.
  1. Launch the "Track Map - Static Image - With Sectors" widget and test drive each of the layouts.
  1. If you need to tweak any of the files, you will have to restart SRA to get it to load the changes. This can be quite time consuming, but it's the only way.
# Sharing
  1. To share the track(s) with others, simply ZIP up the "com" folder under "Documents\\SIMRacingApps" and rename it using the track name that's in it.
  1. Change the extension of the file from .zip to .sra
  1. Share with others by uploading the .sra file to the FaceBook group SIMRacingApps into the files section.
  1. It might be best to isolate the files for each track and create separate files to upload. Just make sure the first folder in the ZIP file is "com".
