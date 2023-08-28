# Getting Started

Firstly, you should clone this repository to your own project. 

## Packages

This repository works very similar to most, all you have to do is refactor the packages and class names to match your own group and artifact.

To do this in [IntelliJ](https://www.jetbrains.com/idea), you just need to right click the package in `common/src/main/java` and click "refactor", then "rename". 

![Refactor Image](https://i.imgur.com/4fz83nL.png)

This should refactor all of your packages in the project.

## Files
You should change the name of the entry point files to the name of your mod. These files are located in the following locations:

`common/src/main/java/org.pokesplash.cobblemontemplate`  
`fabric/src/main/java/org.pokesplash.cobblemontemplate.fabric`  
`forge/src/main/java/org.pokesplash.cobblemontemplate.forge`

For the entry point in `common`, you'll want to change the `MOD_ID` field to match your id.

## Gradle Properties

Change the values in the `gradle.properties` file to match your requirements, mainly the `maven_group` and `archives_base_name` properties. The others should be the correct values for the current Cobblemon version.

## Fabric Resources

You need to edit the file `fabric.mod.json` in `fabric/src/main/resources` to use your `id`, `name` and make sure the entrypoint in `entrypoints.main` matches your class.

## Forge Resources

For Forge, you'll need to edit the file `mods.toml` in `forge/src/main/resources/META-INF`. In this file, change the `modId`, `displayName` and the two `dependencies.cobblemontemplate` to use your package.

Finally, you'll want to change the file `pack.mcmeta` to use a description for your mod. 