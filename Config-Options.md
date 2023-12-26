Below is list of all configuration options located in `config/time-and-wind/config.json`

`"patchSkyAngle" <true/false>` - by default false. If true will patch vanilla sky angle method so that day and night duration are even since in vanilla day are a bit longer than night. May mess with shaderpacks, so if you are using shaders set this option to false

`"syncWithSystemTime" <true/false>` - by default false. If enabled will instead synchronize ingame time with your PC time. Setting for this are located in `config/time-and-wind/system-time-data-global.json`

`"systemTimePerDimensions" <true/false>` - by default false. If enabled and "syncWithSystemTime" is also enabled then settings for PC time synchronization are going to be per minecraft dimension. Those are located in `config/time-and-wind/system-time-data.json`
