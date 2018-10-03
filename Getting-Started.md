### Modern framework

Teanity is currently in a ***beta*** state, however it is stable to use in production apps. In order to ensure the latest libraries and mechanics to be used it will probably never leave this state as there will always be breaking changes in new versions.

However you will *never be forced to update* unless we find mission critical bug that needs to be fixed. [Standard software stuff huh x)]

### CLI

1. Download one of these: 

  i. [MAC](https://gist.githubusercontent.com/diareuse/d4ff8283b8cbc07b498a56af47d75ca7/raw/467c56c4de88dc2261f9d059a0105dfe99d8329a/quickstart.sh)

  ii. [Linux]()
    * PR are welcomed
    
  iii. [Windows]()
    * PR are welcomed

2. Add them to your PATH

3. `cd` to folder of you choosing

4. run `quickstart`

5. And it will walk you through the basic setup

### Dependency

This framework works as a simple aar dependency. You don't even need to set it to transitive or other shenanigans, *it just works*.

Latest version: [![](https://jitpack.io/v/skoumalcz/teanity.svg)](https://jitpack.io/#skoumalcz/teanity)

In **groovy** [build.gradle] you'll set it up like this:
```groovy
//project-level build.gradle
allprojects {
    repositories {
        maven { url 'https://jitpack.io' }
    }
}

//module-level build.gradle
dependencies {
  implementation 'com.github.skoumalcz:teanity:latest.version'
}
```

In **kotlin-dsl** [build.gradle.kts] like that:
```kotlin
//project-level build.gradle.kts
allprojects {
    repositories {
        maven(url = "https://jitpack.io")
    }
}

//module-level build.gradle.kts
dependencies {
  implementation("com.github.skoumalcz:teanity:latest.version")
}
```

`Don't forget to replace latest.version with current version mentioned above and you're all set up.`