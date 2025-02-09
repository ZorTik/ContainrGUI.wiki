Select one of build systems you want to use with this library. We recommend using Gradle, but Maven is supported too.<br>
Then you can continue to next page.
<details><summary>Gradle</summary>

Add this project to your build path using Gradle with JitPack as represented below.
```gradle
repositories {
    maven { url = 'https://jitpack.io' }
    maven { url = 'https://repo.codemc.org/repository/maven-public/' }
}
```
```gradle
dependencies {
    implementation 'com.github.ZorTik:ContainrGUI:0.7-pre3'
}
```
</details>

<details><summary>Maven</summary>

You can also use Maven with JitPack as seen below.
```xml
<repositories>
    <repository>
	<id>jitpack.io</id>
	<url>https://jitpack.io</url>
    </repository>
    <repository>
	<id>CodeMC</id>
        <url>https://repo.codemc.org/repository/maven-public/</url>
    </repository>
</repositories>
```
```xml
<dependency>
    <groupId>com.github.ZorTik</groupId>
	<artifactId>ContainrGUI</artifactId>
    <version>0.7-pre2</version>
</dependency>
```
</details>

>⚠️ If build does not work, try using lowercase ID like "com.github.zortik:containrgui:0.7-pre2"! ⚠️

[Next Page: Basic Fundamentals](https://github.com/ZorTik/ContainrGUI/wiki/Basic-Fundamentals)