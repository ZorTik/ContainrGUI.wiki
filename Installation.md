### Gradle:
Add this project to your build path using Gradle with JitPack as represented below.
```
repositories {
	maven { url = 'https://jitpack.io' }
}
```
```
dependencies {
	implementation 'com.github.ZorTik:ContainrGUI:Tag'
}
```

### Maven:
You can also use Maven with JitPack as seen below.
```
<repositories>
	<repository>
		<id>jitpack.io</id>
		<url>https://jitpack.io</url>
	</repository>
</repositories>
```
```
<dependency>
	<groupId>com.github.ZorTik</groupId>
		<artifactId>ContainrGUI</artifactId>
	<version>Version</version>
</dependency>
```