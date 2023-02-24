# Prerequisites

|Platform|Prerequisites|
|---|---|
|Windows|Developers and end-users must have the [WebView2 runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/) installed on their system for any version of Windows before Windows 11.|
|Linux|The [GTK](https://docs.gtk.org/gtk3/) and [WebKit2GTK](https://webkitgtk.org/) libraries are required for development and distribution.|

See [webview#prerequisites](https://github.com/webview/webview#prerequisites) for more information.

# Using Gradle with Kotlin/JVM and Java

1. Add GitLab Packages for Gradle  
webviewko is published in GitLab Package Registry, so you need to add webviewko's maven repo by using:
```kotlin
repositories {
    maven("https://gitlab.com/api/v4/projects/38224197/packages/maven")
}
```

2. Import webviewko
```kotlin
dependencies {
    implementation("com.github.winterreisender:webviewko:0.2.0")
    implementation("com.github.winterreisender:webviewko-jvm:0.2.0")
}
```

# Using Gradle with Kotlin/Native

These steps is no longer required in 0.6, except Linux.

1. Add GitLab Packages for Gradle  
webviewko is published in GitlLab Package Registry, so you need to add webviewko's maven repo by using:
```kotlin
repositories {
    maven("https://gitlab.com/api/v4/projects/38224197/packages/maven")
}
```

2. Import webviewko
```kotlin
kotlin {
    ...
    sourceSets {
        val nativeMain by getting {
            dependencies {
                implementation("com.github.winterreisender:webviewko-linux:0.2.0-SNAPSHOT")
            }
        }
        val nativeTest by getting
    }
}
```

3. Download dll/so/dylib for your OS  
Like other native dynamic link lib, you need to make sure your program (.exe) can find the dynamic libs (.dll, .so, .dylib).  
You can find these files [in the webviewko's project](https://github.com/Winterreisender/webviewko/tree/main/src/nativeMain/nativeInterop/cinterop/webview)  or in [webview_nativebuild](https://github.com/Winterreisender/webview_nativebuild)

4. Link the dynamic lib (For Linux and macOS)  
Add `linkerOpts` to link the `.so` or `.dylib`. Suppose you save these files at `native/src/nativeMain/resources/linuxx64/`, `native/src/nativeMain/resources/mingwx64/` and `native/src/nativeMain/resources/macosx64/`  
You also need change the rpath for you program to find the `.so` file by adding `-Wl,-rpath=$ORIGIN`  
```kotlin
kotlin{
    ...
    nativeTarget.apply {
        binaries {
            executable {
                entryPoint = "main"
                if(hostOs == "Linux") 
                    linkerOpts("native/src/nativeMain/resources/linuxx64/libwebview.so","-Wl,-rpath=${'$'}ORIGIN")
                if(hostOs == "Mac OS X") 
                    linkerOpts("native/src/nativeMain/resources/macosx64/libwebview.dylib","-Wl,-rpath=${'$'}ORIGIN")
            }
        }
    }
}
```

5. Copy `.so/.dll/.dylib` to output folder.  
You can either do it manually or using Gradle:
```kotlin
kotlin{
    nativeTarget.apply {
        binaries {
            executable {
                copy {
                    from(rootDir.resolve("native/src/nativeMain/resources/linux"))
                    into(outputDirectory)
                    include("*.dll", "*.dylib", "*.so")
                    duplicatesStrategy= DuplicatesStrategy.WARN
}}}}}
```

A full example can be found at [Winterreisender/webviewkoCLI](https://github.com/Winterreisender/webviewkoCLI)

# Use .jar manually

1. Download `.jar` from [GitHub Releases](https://github.com/Winterreisender/webviewko/releases)
2. Copy `webviewko-0.0.1.jar` to your project, suppose it in `src/main/libs/webviewjar-0.0.1.jar`
3. If you are using a build system like Gradle, Maven, you need to manually add webviewko as local dependency for your project. In Gradle, you need:
    ```kotlin
    dependencies {
        implementation(fileTree(mapOf(
            "dir" to "src/main/libs",
            "include" to listOf("*.jar")
        )))
    }
    ```

# Use GitHub Packages

Please notice that GitHub Maven service doesn’t allow for unauthorized access (see [How to allow unauthorised read access to GitHub packages maven repository?](https://github.community/t/how-to-allow-unauthorised-read-access-to-github-packages-maven-repository/115517) )
You can read GitHub docs to [Learn more about Maven](https://docs.github.com/articles/configuring-apache-maven-for-use-with-github-package-registry/) or [Gradle](https://docs.github.com/articles/configuring-gradle-for-use-with-github-package-registry/)

```kotlin
repositories {
    maven {
        url = uri("https://maven.pkg.github.com/Winterreisender/webviewko")
        credentials {
            username = "YOUR-USERNAME"
            password = "YOUR-GITHUB-TOKEN"
        }
    }
}
```


