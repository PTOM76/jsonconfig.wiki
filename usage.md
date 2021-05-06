# Example usage
```java
import java.io.File;
import java.io.FileNotFoundException;
import java.io.IOException;

import org.bukkit.configuration.InvalidConfigurationException;
import org.bukkit.configuration.file.FileConfiguration;
import org.bukkit.configuration.file.YamlConfiguration;
import org.bukkit.plugin.java.JavaPlugin;
import ml.pkom.jsonconfig.api.JsonConfiguration;

public class Plugin extends JavaPlugin {

    FileConfiguration config;

    // get plugins/(〇〇〇)/
    File pluginFolder = getDataFolder();
    JsonConfiguration jsonConfig;

    @Override
    public void onEnable()
    {
        jsonConfig = new JsonConfiguration(new File(pluginFolder, "config.json"));
        if (!pluginFolder.exists())
            pluginFolder.mkdir();

        config = new YamlConfiguration();
        if(new File(pluginFolder, "config.json").exists()){
            // load config.json & get config
            config = jsonConfig.getJsonConfig();
        }else{
            config.set("abc", "123");
            config.set("efg", "456");
            config.set("hoges.hoge1", false);
            config.set("hoges.hoge2", true);
            config.set("hoges.hoge3", true);
        }

        jsonConfig.setJsonConfig(config);

	// Save to config.yml
        try {
            config.save(new File(pluginFolder, "config.yml"));
        } catch (IOException e) {
            e.printStackTrace();
        }

        // Save to config.json
        jsonConfig.saveJsonConfig();
    }

    @Override
    public void onDisable()
    {

    }
}
```