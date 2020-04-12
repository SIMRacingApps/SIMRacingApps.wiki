This is how I would record part of a session to play back while I was developing. It simply records the iRacing data as it reads it to a file. Then you can instruct SIMRacingApps to read that file for the telemetry, instead of iRacing directly.

1. Start SIMRacingApps Server
2. From a browser on the same computer, go to the following URL
   1. http://localhost/SIMRacingApps/record
   2. or from a tablet or phone use your IP address instead of "localhost"
      1. http://{IP}/SIMRacingApps/record
3. You will see the following screen.
```
# Record # 
After clicking the link to start recording, click BACK BUTTON to get to this screen to stop it.
START recording to "recordedfile_{DATE}"
STOP recording "recordedfile_{DATE}"
```
4. Start iRacing Session.
5. At some point while you're racing, Click on "START recording" and you will see something like the following to telling you the complete path name of the file.
```
{
"Type": "STRING",
"UOM": "filepath",
"Format": "",
"StatePercent": "0.0",
"State": "NORMAL",
"Value": "C:\\Users\\jfgil\\Documents\\SIMRacingApps\\recordings\\recordedfile_2020-04-12_12-41-44.iRacing",
"UOMAbbr": "filepath",
"UOMDesc": "filepath",
"Lang": "en",
"ValueFormatted": "C:\\Users\\jfgil\\Documents\\SIMRacingApps\\recordings\\recordedfile_2020-04-12_12-41-44.iRacing",
"Name": "/setRecord/recordedfile"
}
```
6. Click "Back" to get back to the recording screen.
7. Click "STOP recording" to stop the recording.
8. To play the recording back, use the following URL and the filename from the recording.
   1. http://localhost/SIMRacingApps/Data/setPlay/recordedfile_2020-04-12_12-41-44.iRacing
9. It will play over and over again until you stop it with the following URL and no filename.
   1. http://localhost/SIMRacingApps/Data/setPlay
