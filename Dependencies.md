All dependencies are found in the `build.gradle` file found in `common`.

Here, you'll find [Gooeylibs](https://github.com/NickImpact/GooeyLibs), [Cobblemon](https://cobblemon.com/), [Impactor](https://github.com/NickImpact/Impactor) and [Kyori](https://kyori.net/).

Gooeylibs is an API used for creating UIs. If you do not want to use this, just remove the dependency from the `dependencies` section of this file.

Impactor is here as an API for economy functions, such as changing balances, adding and removing. If you do not want to use Impactor, remove both the economy and core dependencies as well as the kyori dependency. 

Kyori is only here as a class is used in our ImpactorService class to create and use the keys for the currencies. If you're not using Impactor, you don't need this.