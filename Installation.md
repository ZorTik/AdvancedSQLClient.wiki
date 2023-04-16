This guide requires you to have at least basic knowledge about what <a href="https://www.baeldung.com/ant-maven-gradle">Build Tools</a> are.
Please read either <a href="https://www.tutorialspoint.com/gradle/index.htm">Gradle</a> or <a href="https://www.tutorialspoint.com/maven/index.htm">Maven</a> guide first.

After you have the library installed, please visit [Quick Start](https://github.com/ZorTik/AdvancedSQLClient/wiki/Quick-Start).

## Gradle
Add this project to your build path using Gradle with JitPack as represented below. Download the sources from jitpack.
<details open>
<summary>Code</summary>
<br>

```gradle
repositories {
	maven { url = 'https://jitpack.io' }
}
```
```gradle
dependencies {
	implementation 'com.github.ZorTik:AdvancedSQLClient:Tag'
}
```
</details>

## Maven
You can also use Maven with JitPack as seen below. Download the sources from jitpack.
<details open>
<summary>Code</summary>
<br>

```xml
<repositories>
	<repository>
		<id>jitpack.io</id>
		<url>https://jitpack.io</url>
	</repository>
</repositories>
```
```xml
<dependency>
	<groupId>com.github.ZorTik</groupId>
		<artifactId>AdvancedSQLClient</artifactId>
	<version>Version</version>
</dependency>
```
</details>

## Let's learn the basics
Now, please head to [Quick Start](https://github.com/ZorTik/AdvancedSQLClient/wiki/Quick-Start).