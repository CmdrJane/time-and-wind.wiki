Below is list of all configuration options located in `config/time-and-wind/config.json`

`"patchSkyAngle" <true/false>` - by default false. If true will patch vanilla sky angle method so that day and night duration are even since in vanilla day are a bit longer than night. May mess with shaderpacks, so if you are using shaders set this option to false

`"syncWithSystemTime" <true/false>` - by default false. If enabled will instead synchronize ingame time with your PC time. Setting for this are located in `config/time-and-wind/system-time-data-global.json`

`"systemTimePerDimensions" <true/false>` - by default false. If enabled and "syncWithSystemTime" is also enabled then settings for PC time synchronization are going to be per minecraft dimension. Those are located in `config/time-and-wind/system-time-data.json`

`"enableNightSkipAcceleration" <true/false>` - by default false. If enabled then when sleeping night would not pass instantly. Instead time flow would be accelerated until dawn

`"accelerationSpeed" <int>` - Integer value of how much time in ticks will be skipped per tick while sleeping. Default 30.

In older versions:

`"thresholdPercentage" <int>` - Integer percentage value of how much people needs to be sleeping for night skip to work.


