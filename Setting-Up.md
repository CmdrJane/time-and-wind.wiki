This is quick configuration guide. It will explain how to setup custom time length in your minecraft dimensions

**Seizure warning: Setting values less than 6000 ticks may cause epilepsy or other unwanted side effects!**

## Option 1:
After installing mod launch your game and go into any world

Open chat and type command `/taw set-cycle-length minecraft:overworld <desired day length> <desired night length>`

Day length and night length are specified in ticks. The formula for this is _minutes * 1200_

So if you want day a hour long and night 20 minutes long then we multiply 60 by 1200. The result is 72000

Same for night: 20 multiply by 1200 = 24000

So the resulting command will be: `/taw set-cycle-length minecraft:overworld 72000 24000`

After that type in chat `/taw reload` for changes to take effect

## Option 2:
After installing mod launch minecraft at least once. Configuration files will generate in your mc folder/config/time-and-wind folder

Open time-data.json with any text editor. Contents of this file will look like this:

_{\
  "minecraft:overworld": {\
    "dayDuration": 12000,\
    "nightDuration": 12000\
  }_

The key being "minecraft:overworld" specifies the world id for which setting should be applied

"dayDuration" and "nightDuration" controls the length of day and night respectively the values being specified in ticks

Changing this values will change duration of day in night. The formula for this is _minutes * 1200_

So if you want day a hour long and night 20 minutes long then we multiply 60 by 1200. The result is 72000

Same for night: 20 multiply by 1200 = 24000

Resulting config:

_{\
  "minecraft:overworld": {\
    "dayDuration": 72000,\
    "nightDuration": 24000\
  }_

If you are in game you can simply reload configuration by typing `/taw reload` for changes to take effect