# Prerequisites

## Windows

Developers and end-users must have the [WebView2 runtime](https://developer.microsoft.com/en-us/microsoft-edge/webview2/) installed on their system for any version of Windows before Windows 11.

## Linux

The [GTK](https://docs.gtk.org/gtk3/) and [WebKit2GTK](https://webkitgtk.org/) libraries are required for development and distribution. You need to check your package repositories regarding how to install those those.

### Debian-based systems:

Development: `apt install libgtk-3-dev libwebkit2gtk-4.0-dev`  
Production: `apt install libgtk-3-0 libwebkit2gtk-4.0-37`  

You may see [webview#prerequisites](https://github.com/webview/webview#prerequisites) for more information.

# Use .jar manually

You can also use webviewko manually by using jar file:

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
4. Import module and use it. See [API Reference](API-Reference)

# Use GitHub Packages for Kotlin/JVM and Java

## 1. Add GitHub Packages for Gradle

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

## 2. Import webviewko

```kotlin
dependencies {
    implementation("com.github.winterreisender:webviewko:0.2.0")
    implementation("com.github.winterreisender:webviewko-jvm:0.2.0")

}
```

# Use GitHub Packages for Kotlin/Native

## 1. Add GitHub Packages for Gradle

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

## 2. Import webviewko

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

## 3. Download dll/so/dylib for your OS

Like C/C++ and other native dynamic link, you need to make sure your program (.exe) can find the dynamic libs (.dll, .so, .dylib).

You can find these files [in the webviewko's project](https://github.com/Winterreisender/webviewko/tree/main/src/nativeMain/nativeInterop/cinterop/webview)  or in [webview_nativebuild](https://github.com/Winterreisender/webview_nativebuild)


## 4. Linker the dynamic lib (For Linux and macOS)

Add `linkerOpts` to link the `.so` or `.dylib`. Suppose you save these files at `native/src/nativeMain/resources/linuxx64/`, `native/src/nativeMain/resources/mingwx64/` and `native/src/nativeMain/resources/macosx64/`:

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


## 5. Copy `.so/.dll/.dylib` to output folder.

You can either do it manually or use Gradle:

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
                }
            }
        }
    }
}
```

A full example can be found at [Winterreisender/webviewkoCLI](https://github.com/Winterreisender/webviewkoCLI)

# About Sharing between threads

In accordance with ["Is it safe to share a webview between threads?"](https://github.com/webview/webview/issues/77) :

> As for the thread-safety - the only safe function is webview_dispatch(w, callback). It safely schedules the callback to be run on the main thread on the next main loop iteration.

You're supposed to use [dispatch](https://winterreisender.github.io/webviewko/kdoc/webviewko/com.github.winterreisender.webviewko/-webview-ko/dispatch.html) when you call webview from another thread.

See [TestKt.kt](https://github.com/Winterreisender/webviewko/blob/main/src/test/kotlin/TestKt.kt)'s `apiLayer thread simple` test for an example.

# About JSON Serialization

We have not decided which JSON serialization is going to be used, or maybe we should leave it to the user.   
When you use `WebviewKo.bind(name, callback)`, the `callback` parameter is `(String)->String`, and both of the input and output should be Json.  
An example using kotlinx-serialization-json can be found in [TestKt](https://github.com/Winterreisender/webviewko/blob/main/src/test/kotlin/TestKt.kt)

# About Window Icon

It's not able to modify the window icon directly now. This is due to [webview #28](https://github.com/webview/webview/issues/28)

# About AWT/Swing Component

Why it's difficult:

Porting webviewko to an AWT/Swing Component is definitely a great idea. But it's quite difficult to embed a native window to AWT/Swing Component. The most method I searched is either nonsense or outdated. If you know how to do it, please make a pull request or tell us about the way.

For now, you can follow 

These resources may be helpful:

- [Embed HWND (Window Handle) in a JPanel](https://stackoverflow.com/questions/4809713/embed-hwnd-window-handle-in-a-jpanel)
- [the webviewjar's document about AWT/Swing Component](https://github.com/shannah/webviewjar#using-java-api-from-swing-javafx-or-other-ui-toolkit)

**Update**: We're trying to embed it using JNA Platform:

```kotlin
val c = Canvas().apply {
    size = Dimension(200,200)
}

val f = Frame("Hello").apply {
    layout = FlowLayout()
    size = Dimension(800,200)
    add(c)
    Button("Hello").also(::add)
}

var pWin :Pointer? = Pointer.NULL

with(WebviewJNA.getLib()) {
    val pWebview = webview_create(1, null)
    pWin = webview_get_window(pWebview)

    f.isVisible = true
    val r = User32.INSTANCE.SetParent(HWND(pWin),HWND(getComponentPointer(c)))

    webview_set_title(pWebview, "Hello")
    webview_set_size(pWebview, 800, 600, WebviewJNA.WEBVIEW_HINT_MAX)
    webview_navigate(pWebview, "https://example.com")
    webview_run(pWebview)
    webview_destroy(pWebview)
}
```

We need a `Frameless Window` before the next step of development, see [webview #450](https://github.com/webview/webview/issues/450) [webview #97](https://github.com/webview/webview/issues/97)

# About borderless/frameless/undecorated window

There's not an API, see [webview #450](https://github.com/webview/webview/issues/450) [webview #97](https://github.com/webview/webview/issues/97).

You can try to create a undecorated native window and pass the handle to `webview_create`
