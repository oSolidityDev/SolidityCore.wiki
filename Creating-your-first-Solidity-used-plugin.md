# Creating your first Solidity used plugin

Welcome to this page, we'll start off by saying thank you for using this project as it lets us continue maintaining this project with love.

## Getting started

Let's get started by adding the repository to your project, we recommend using Paper as the plugin is built on PaperMC's server software.

Add the two main repositories to your POM file:
```xml
<repository>
    <id>papermc-repo</id>
    <url>https://repo.papermc.io/repository/maven-public/</url>
</repository>
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>
```

Then add the dependencies:

```xml
<dependency>
    <groupId>io.papermc.paper</groupId>
    <artifactId>paper-api</artifactId>
    <version>{PAPER_VERSION}</version>
    <scope>provided</scope>
</dependency>
<dependency>
    <groupId>com.github.oSolidityDev</groupId>
    <artifactId>SolidityCore</artifactId>
    <version>{VERSION}</version>
    <scope>provided</scope>
</dependency>
```

We recommend using latest versions of both because SolidityCore supports 1.21+ versions of Minecraft.

### Great! I've added the repositories and dependencies, what's next?

Alright! Since you've added everything, set up a [plugin.yml](https://www.spigotmc.org/wiki/plugin-yml/) by following the Spigot Plugin yaml documentation like any normal plugin.

Create a new java class at the specified path in the plugin.yml, which is at the field: `main`. Use this below as an example for your main class:
```java
import io.github.abdullahcxd.soliditycore.SolidityMetadata;
import io.github.abdullahcxd.soliditycore.SolidityPlugin;
import io.github.abdullahcxd.soliditycore.utils.ChainedList;
import io.github.abdullahcxd.soliditycore.utils.SenderUtils;

public final class ExamplePlugin extends SolidityPlugin {

    @Override
    public SolidityMetadata getSolidityMetadata() {
        return SolidityMetadata.builder()
                .pluginName("ExamplePlugin")
                .pluginVersion("1.0.0")
                .description("This is an example plugin found in the docs of SolidityCore")
                .authors(ChainedList.startChain("ExampleDeveloper"))
                .build();
    }

    @Override
    public void load() {

    }

    @Override
    public void enable() {


    }

    @Override
    public void disable() {

    }

}
```

This is the main implementation of your plugin, we recommend using SolidityPlugin instead of JavaPlugin as it has some enhancements and better access through other plugins. Still, using JavaPlugin works with SolidityCore utilities and builders.

Remember, make sure SolidityCore is added into depend in your `plugin.yml` file. That so paper loads SolidityCore first then loads your plugins:
```yml
depend:
  # ... other depends here ..
  - SolidityCore
```

### Created the main class and plugin.yml, what next?

You can add some messages to ensure your plugin loaded successfully, or write your plugin. After that build it to a jar file and upload it with the SolidityCore plugin included in the plugins directory of your servers.

Restart your server to load the plugins, we don't recommend using PlugManX. You may run into random issues with SolidityCore, sometimes it'll load perfectly fine.

After restarting, SolidityCore will load first then your plugin will follow after.

### Yay! Made my first plugin with SolidityCore

Congratulations! You've made your first plugin with Solidity, you can use our library of utilities and builders and create your plugins with ease!