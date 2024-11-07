## Installation

Enchanted is incredibly easy to include in your project-- you just need to insert a couple lines into your build.gradle file.

First, add the maven repository to your `build.gradle` file.

```groovy
// This is the repositories block in your build.gradle. NOT the one in publishing, or in buildscript. If it does not exist already, create it.
repositories {
	maven {
		name = 'Favouriteless Maven'
		url 'https://maven.favouriteless.net/releases'
	}
}
```
---
Then, add Enchanted to the dependencies block in your `build.gradle`. This will be different depending on platform

<details>
<summary>NeoForge</summary>

```groovy
dependencies {
	implementation "net.favouriteless.enchanted:enchanted-neoforge-${minecraft_version}:${enchanted_version}"
}
```
</details>
<details>
<summary>Fabric</summary>

```groovy
dependencies {
	modImplementation "net.favouriteless.enchanted:enchanted-fabric-${minecraft_version}:${enchanted_version}"
}
```
</details>
<details>
<summary>Multiloader</summary>

Enchanted provides a `common` jar for multiloader projects. Follow the invidual steps for NeoForge and Fabric in their respective subprojects and add the common jar to your common subproject.
```groovy
dependencies {
	implementation "net.favouriteless.enchanted:enchanted-common-${minecraft_version}:${enchanted_version}"
}
```
</details>

---
Lastly, add an `enchanted_version` property to your `gradle.properties` file. The latest release versions for Modopedia can be found on [CurseForge](https://www.curseforge.com/minecraft/mc-mods/enchanted-witchcraft) and [Modrinth](https://modrinth.com/mod/enchanted-witchcraft).
```groovy
enchanted_version=4.0.0
```