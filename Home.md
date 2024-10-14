# Welcome to the DeviceAPI wiki!

This API allows you to create devices such as phones, computers, and other custom interfaces within Minecraft. The devices feature a dynamic GUI, custom operating systems, and apps. The API offers:

* Dynamic GUI generation with custom screen sizes and filler items.
* Custom operating systems to manage and run apps.
* App configuration management to store and retrieve app-specific data.

# Setup
pom.xml
```xml
<dependencies>
    <dependency>
	<groupId>me.wild</groupId>
	<artifactId>DeviceAPI</artifactId>
	<version>0.0.1</version>
	<scope>system</scope> 
	<systemPath>path/to/DeviceAPI.jar</systemPath>
    </dependency>
</dependencies>
```

# Usage
```java
DeviceAPI api = DeviceMain.getApi();

// Create the OS for the device
OperatingSystem os = api.createOS("MyOS");

// Create a simple calculator app
App calculator = api.createApp("Calculator", 0, "1.0", new itemStack(Material.CLOCK), player -> {
    player.sendMessage("Calculator app launched!");
});

// Install the app in the OS
os.installApp(calculator);

// Create a phone device with a 5x9 GUI
// ScreenSize: ScreenSize.PHONE, ScreenSize.PC
Device phone = api.createDevice("Phone", os, ScreenSize.PHONE, new ItemStack(Material.GRAY_STAINED_GLASS_PANE));

// Open the device for a player
phone.open(player);
```

# AppConfigManager | DeviceConfigManager
Apps and Devices have a built-in config for storing data.

App names are sanitized to prevent illegal characters in the config filenames. For example, an app name like "My/Invalid:App*Name" would be sanitized to "My_Invalid_App_Name".

```java
// Access the app(s)/device(s) configuration manager
AppConfigManager configManager = myApp.getConfigManager();
DeviceConfigManager configManager = myDevice.getConfigManager();

// Set configuration values
configManager.set("launchCount", 1);

// Get configuration values
int launchCount = (int) configManager.get("launchCount");

// Remove configuration values
configManager.remove("launchCount");
```

# Examples
```java
public class CalculatorApp implements App {
	private final AppConfigManager configManager;
	
	public CalculatorApp() {
        // Each app can have its own config manager
        this.configManager = new AppConfigManager(getAppName());
    }
	
    @Override
    public String getAppName() {
        return "Calculator";
    }

    @Override
    public String getAppSlot() {
        return 0; // Sets the app slot in the GUI
    }

    @Override
    public String getVersion() {
        return "1.0.0"; // Example version
    }

    @Override
    public ItemStack getIcon() {
    	ItemStack icon = new ItemStack(Material.PAPER);
    	ItemMeta meta = icon.getItemMeta();
    	meta.setDisplayName(getAppName() + " v" + getVersion());
    	icon.setItemMeta(meta);
        return icon; // Example material for the app icon
    }

    @Override
    public void launch(Player player) {
        player.sendMessage("Launching Calculator App...");
        // GUI and app logic can be implemented here
        // You would define a function to call that constructs the app GUI
    }
    
    // Optional
    @Override
    public AppConfigManager getConfigManager() {
        return configManager; // Return the config manager for this app
    }

    //Optional
    @Override
    public DeviceConfigManager getConfigManager() {
        return configManager; // Return the config manager for this device
    }
}
```

This example uses the CalculatorApp class and not "player -> {}"
```java
App calculatorApp = api.createApp(
    "Calculator",
    0,
    "2.0.1", 
    Material.CLOCK, 
    CalculatorClass::CalculatorApp // Using method reference
);
```
or
```java
App calculatorApp = new CalculatorApp();
```