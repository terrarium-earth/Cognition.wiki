
### Experience Obelisk

The **Experience Obelisk** is a device that lets you easily store and retrieve large amounts of XP. Every point of experience is converted into 20mB of Cognitium, which is then stored as a fluid in the obelisk's internal buffer. This fluid can be transferred to external tanks or elsewhere using fluid pipes from most mods.

By default, each obelisk can store 10^8 mB of Cognitium — which translates to just over 1072 levels. The storage space of the obelisk can be adjusted in the config file, which can be found in your instance folder at `config\experienceobelisk-common.toml` 

The obelisk also has a passive XP-vacuum function which is active by default. The obelisk will vacuum up all experience orbs in a 2.5-block radius, adding them to its internal buffer. This behavior can be adjusted in the settings page.

[picture of obelisk block]

Upon right-clicking the block, you are presented with the following 6 options to store or retrieve XP. Since minecraft XP does not work in a linear fashion, with each level being worth more the higher they get, all XP values are from the _players' perspective_. That is to say, if you had 30 levels and chose to store 10 in the obelisk, you would be left with 20 levels, but the obelisk GUI would read 24 levels. 

[picture of obelisk main GUI]

The settings page contains options to change the radius of the XP vacuum functionality, as well as an option for redstone control. If redstone is set to **Enabled**, the vacuum function will only activate when the obelisk has a neighboring redstone signal. 

[picture of obelisk settings GUI]

### Experience Fountain

### Precision Dispeller


