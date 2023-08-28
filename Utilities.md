This repository has a few utility classes that you can choose to use, or just delete if you don't want to use them. They are all found in `common/src/main/java/org.pokesplash.cobblemontemplate/util`.

# Commands

We have two abstract classes for commands, a `BaseCommand` class and a `Subcommand` class.

### BaseCommand

The `BaseCommand` class is extended onto your own class to create a command simply. You will need to enter the command, a list of aliases, a permission and an array of subcommands into the super constructor for this and override the `run` method on this class.  

You can find an implementation of this class in `common/src/main/java/org.pokesplash.cobblemontemplate/command/basecommand/ExampleCommand`.

### Subcommand

The `Subcommand` class is used to create a subcommand onto a `BaseCommand`. This class requires you to override two methods, the `build` method and the `run` method. This is a little more complex than the base command, as you have to build the subcommand yourself, because I couldn't be bothered to find out a better way to implement it. 

To add this to the `BaseCommand`, you simple add it to the alias list in the super contructor.

An example of this command implementation is found in `common/src/main/java/org.pokesplash.cobblemontemplate/command/subcommand/ExampleSubcommand`.

### Registering Commands

To register a command, you run the method `CommandsRegistry.addCommand` in your entry file, Giving it an instance of your created class. 

You can find an example of this in the entry point file `common/src/main/java/org.pokesplash.cobblemontemplate/CobblemonTemplate`.

# Permissions

Permissions are created using Cobblemons permission implementation. To create a new permission, you enter a reference, node and permission level into the constructor of the `Permissions` class found at `common/src/main/java/org.pokesplash.cobblemontemplate/util`.

An instance of this class is created in the entry point of the mod. You can then get a permission by running the method `getPermission` on the created object, with the reference you used earlier as the key. 

# Impactor
There is a class named `ImpactorService` found in the `util` package. This class has simple methods for interacting with the economy part of the Impactor mod. These include:

- getAccount - Get's a users account for the used currency.
- add - Adds a given value to the account given.
- remove - Removes a given value from the account given.
- transfer - Transfers balance from one account to another (payments).

To use this class, you must create an instance of it, using the constructor. You pass in a key of the currency you would like to use, or pass in `null` if you want to use the default currency. 

# Utils

The abstract `Utils` class found in the `util` folder is mainly IO methods. These methods are async and you call them through the `writeFileAsync` and `readFileAsync` methods.

### writeFileAsync

This method returns true if the write was successful and false if it failed, takes three parameters:

- filePath - The absolute path of where you want to write to, as a String.
- filename - The name of the file, as a String.
- data - The data to write, as a String.

I've often used Gson to convert an object to a string and written to file.

### readFileAsync

This method returns true if the read was successful and false if it failed, takes three parameters:

- filePath - The absolute path of where you want to write to, as a String.
- filename - The name of the file, as a String.
- callback - A callback function to process the data (String) read.

I've often just passed in a callback to convert the string to an object using Gson and stored it to memory.

### formatMessage

This method is used to format a method for a console or player. You can pass a String into this method with minecraft colour codes with a boolean `isPlayer` (true if sending to a player and false if sending to console) that will either remove the formatting codes, or keep them depending on the boolean. Returns the amended String.

### isStringInt 

This method just attempts to parse a String to an int and returns true if it could or false if it couldn't. Good for parsing input from commands that need to be integers.

# Extra

If you don't want to use any of these, just delete the classes and use your own implementation. You may also remove the dependencies for the ones that have them (Impactor, Permissions).