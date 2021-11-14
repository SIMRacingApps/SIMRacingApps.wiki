**Note: This is only available in version 1.18 and greater.**

In the "settings.txt" file, the following variables can be added to override/add a new value for a specific car/gauge/track combination. This is very detailed and I will describe it as simple as I possibly can. Feel free to post questions in the Facebook group.
```
{Car}-{Gauge}-{Track}{EngineState}-{Attribute} = {value}
{Car}-{Gauge}-{Track}{EngineState}-States-{StateName}-{Attribute} = {value}
```
In the default settings file, I have given these examples.

```
stockcars2_camaro2019-WaterTemp-default-States-WARNING-Start = 240.0
stockcars2_camaro2019-WaterTemp-default-States-WARNING-End = 276.0
stockcars2_camaro2019-WaterTemp-default-States-CRITICAL-Start = 276.0
stockcars2_camaro2019-WaterTemp-default-States-CRITICAL-End = 9999.0
```

The source code for the default values can be found here. These files are loaded in order and the second one overrides the first one.

https://github.com/SIMRacingApps/SIMRacingAppsServer/blob/master/src/com/SIMRacingApps/Car.json
https://github.com/SIMRacingApps/SIMRacingAppsSIMPluginiRacing/tree/master/src/com/SIMRacingApps/SIMPlugins/iRacing/Cars

# Car:
# Gauge:
# Track:
# EngineState:
# Attribute:
# StateName: