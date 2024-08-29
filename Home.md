Welcome to the Documentation of the MaterialAlertDialog library.

## Installation

#### Gradle

- Step 1. Add the JitPack repository to your build file. Add it in your root build.gradle at the end of repositories:

```gradle
allprojects {
  repositories {
      maven { url 'https://jitpack.io' }
      }
  }
```

- Step 2. Add the dependency

```gradle
dependencies {
    implementation 'com.github.leodan11:MaterialAlertDialog:{latest_version}'
}
```

#### Kotlin

- Step 1. Add the JitPack repository to your build file. Add it in your root build.gradle at the end of repositories:

```kotlin
repositories {
  maven(url = "https://jitpack.io")
}
```

- Step 2. Add the dependency

```kotlin
dependencies {
  implementation("com.github.leodan11:MaterialAlertDialog:${latest_version}")
}
```

#### Moven

- Step 1. Add the JitPack repository

```xml
  <repositories>
    <repository>
      <id>jitpack.io</id>
      <url>https://jitpack.io</url>
    </repository>
  </repositories>
```

- Step 2. Add the dependency

```xml
  <dependency>
    <groupId>com.github.leodan11</groupId>
      <artifactId>MaterialAlertDialog</artifactId>
      <version>latest_version</version>
   </dependency>
```