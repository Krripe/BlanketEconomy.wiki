# Getting Started

To get started with **BlanketEconomy**, you need to install the mod and add it as a dependency to your project.

## Installation

1. Download the latest release from the [Releases](https://github.com/yourusername/BlanketEconomy/releases) page.
2. Place the `.jar` file in your Minecraft server's `mods` folder.
3. Start your server to generate the configuration file (`config/blanketeconomy/config.json`).

## Adding BlanketEconomy as a Dependency

To use the API in your own project, add the following to your `build.gradle`:

```groovy
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    implementation 'com.github.yourusername:BlanketEconomy:latest-release'
}
