# Getting Started

To get started with **BlanketEconomy**, you need to install the mod and add it as a dependency to your project.

## Installation

1. Download the latest release from the [Releases](https://github.com/krripe/BlanketEconomy/releases) page.
2. Place the `.jar` file in your Minecraft server's `mods` folder.
3. Start your server to generate the configuration file (`config/blanketeconomy/config.json`).

## Adding BlanketEconomy as a Dependency

**Gradle:**
```groovy
repositories {
   mavenCentral()
   maven { url 'https://jitpack.io' }
}

dependencies {
    implementation 'com.github.Krripe:BlanketEconomy:Tag'
}
```

**Maven:**
```
<repositories>
    <repository>
	<id>jitpack.io</id>
	<url>https://jitpack.io</url>
    </repository>
</repositories>

<dependency>
    <groupId>com.github.Krripe</groupId>
    <artifactId>BlanketEconomy</artifactId>
    <version>Tag</version>
</dependency>
```