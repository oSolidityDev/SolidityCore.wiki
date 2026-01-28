# Storages

0.0.8 and older used to have a schema-based database system, which had issues following the database type where you had to check and create tables using the TableBuilder hence created problems and if statements.

Well not anymore, we've replaced the idea with a storage provider based system where you create providers based on the type the developer selects (through the config, you'd have to check for the type of the storage in the config because StorageManager accepts an enum of storage type) and launch the selected provider.

## What are the providers provided by SolidityCore?

Currently the providers provided by us are:
- YAMLStorageProvider
- JSONStorageProvider

Those are the only two storage providers we'll provide, the other providers you'll have to create them yourself by using the [Guide below](#how-to-create-a-provider).

The provider types are:
- H2
- MySQL
- SQLITE
- MariaDB
- PostgreSQL
- YAML
- JSON
- Custom (type field incoming later for custom providers like redis, rabbitmq, etc)

## Why isn't the other providers made?

For other providers, you'd need to create them yourself because the tables you want are not made by us. For YAML and JSON, you'd need to get the provider to add stuff to a certain yaml or json file.

## How to register a provider.

Creating a provider is simple, but there are requirements to this:
- You need to use the SolidityPlugin system.
- You need to check the storage field yourself.

Doing both of the required above will let you create a storage provider which will be shown below:

1. First, have your storage type ready:
```yaml
# This is your config file

storage:
  type: YAML # can vary
```

2. Get and check the storage type:
```java
public final class ExamplePlugin extends SolidityCore {
   
    @Override
    public void load() {
        String type = getConfig().getString("storage.type", "YAML");
        StorageType storageType;

        switch (type.toLowerCase()) {
            case "yaml": {
                storageType = StorageType.YAML;
                break;
            }

            default: throw new Exception("You need to select the YAML storage provider.");
        }

        // Setup the provider.
        initializeStorageManager(storageType);

        // Register the yaml provider
        getStorageManager().registerProvider(new YAMLStorageProvider());

        // storage loading operations will be done automatically
    }

    @Override
    public void enable() {
        // storage enabling operations will be done automatically
    }

    @Override
    public void disable() {
        // storage closing operations will be done automatically
    }

}
```

## How to create a provider

Well creating a provider is simple, you could create it by extending the `AbstractStorageProvider` class to your provider class:
```java
public class MySQLStorageProvider extends AbstractStorageProvider {

    public MySQLStorageProvider() {
        super("MySQLStorageProvider", StorageType.MYSQL, LogManager.getLogManager().getLogger("MySQLStorage")) // use java.util.logging
    }

    @Override
    public void doInitialize(FileConfiguration pluginConfiguration) {
        // load essential details from your configuration using the pluginConfiguration parameter (refers to your plugin configuration)
    }

    @Override
    public void doStart() {
        // load and start your provider service here
    }

    @Override
    public void doClose() {
        // shutdown your provider here
    }

}
```

Then register your provider using the registerProvider method in the StorageManager

## Congratulations!

There you have it, you've created your provider and managed your database better now.