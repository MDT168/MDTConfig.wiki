After you have added the gradle/maven dependency from [README.md](https://github.com/MDT168/MDTConfig/blob/master/README.md), and depended on the API in your plugin yml file. Now, getting started with MDTConfig is pretty easy and straightforward. 

# Creating Config Manager
- Start with creating a [ConfigManager](https://github.com/MDT168/MDTConfig/wiki/Core-Classes#configmanager) by passing it your plugin instance, and then registering it.
```java
public class TestPlugin extends JavaPlugin {
    private static ConfigManager MANAGER;
    
    @Override
    public void onLoad() {
        MANAGER = ConfigManager.register(new ConfigManager(this));
    }

    public static ConfigManager getConfigManager() {
        return MANAGER;
    }
}
```
You can create the ConfigManager whatever way you like, but I usually prefer the way above.

# Config Types
Now you have to create a [ConfigType](https://github.com/MDT168/MDTConfig/wiki/Core-Classes#configtype). This is the file where your Config Settings created with this Config Type will live, it's like a simple file pointer for Config Settings
```java
public static final ConfigType MAIN_CONFIG = new ConfigType("main_config.yml");
```
You pass the extra path. Passing this ConfigType to config settings will make them live in `configs/main_config.yml` in your plugin data folder

# Creating and Registering Config Settings
Now you will start getting the actual config settings. The class for that is [ConfigSetting<T>](https://github.com/MDT168/MDTConfig/wiki/Core-Classes#configsetting).
**NOTE: ConfigSettings must be registered within a ConfigManager**
```java
public static final ConfigSetting<Integer> EXTRA_XP_PER_ORB = MANAGER.register(
        new ConfigSetting<>(
                "Extra XP Per Orb", // The name of the Config Setting
                "The extra xp gotten when picking xp orbs", // The description, will be shown in a comment
                ConfigDataTypes.INTEGER, // Data Type
                5, // Default Value,
                MAIN_CONFIG // Config Type, the file that the setting will live in
        )
);
```
The name of the config setting will be normalized to an appropriate yml key.

The Config Setting above will generate this in `configs/main_config.yml`
```yml
# The extra xp gotten when picking xp orbs
# Default Value: 5 | Type: Whole Number
extra-xp-per-orb: 5
```

There are bunch of Data Types and Config Settings you can use, they will be found in the next pages.