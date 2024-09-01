# Getting Started

To get started with **BlanketEconomy**, you need to install the mod and add it as a dependency to your project.

## Installation

1. Download the latest release from the [Releases](https://github.com/krripe/BlanketEconomy/releases) page.
2. Place the `.jar` file in your Minecraft server's `mods` folder.
3. Start your server to generate the configuration file (`config/blanketeconomy/config.json`).

## Adding BlanketEconomy as a Dependency

* **How to add the jar to the project:**
* download the latest version of the mod from [Modrinth](https://modrinth.com/mod/blanketeconomy)
* then create a folder called "libs" in your project.
* then add the file to the "libs" folder.
* and then you can add dependencies and start your project.

**Dependencies:**
```groovy
dependencies {
    ex:
    modImplementation(files("libs/name jar file .jar"))
}
```

**Imports**
```
import org.blanketeconomy.api.BlanketEconomyAPI
import org.blanketeconomy.api.EconomyAPI
import org.blanketeconomy.utils.CustomColorParser
```