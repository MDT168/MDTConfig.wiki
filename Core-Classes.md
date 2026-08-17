This page covers the core classes that the API is built around.

# ConfigManager
> The class responsible for registering, storing, and loading ConfigSettings. Each plugin should have its own ConfigManager.
### Constructors
> ConfigManager got two constructors
```java
public ConfigManager(@NotNull Path dataFolder, @NotNull Logger logger)
```
`dataFolder`: The path pointing to the data directory of your plugin

`logger`: The logger of your plugin


```java
public ConfigManager(Plugin plugin)
```
`plugin`: Your plugin's instance

### Methods
#### register(T setting)
- Registers the provided ConfigSetting

`setting` - The ConfigSetting to register
`returns` The same ConfigSetting that was passed as a parameter

**NOTE: ConfigSettings must be registered to work as intended**

---

```java
 public void reloadFromConfig()
```
- Reloads all registered ConfigSettings values from the configuration files

---

```java
public boolean unregisterConfigSetting(ConfigSetting<?> setting)
```
- Unregisters a specific config setting, removing it from the set and config file

`returns` **true** if the ConfigSetting was successfully unregistered, **false** if it didn't exist

---

```java


# ConfigType

# ConfigSetting