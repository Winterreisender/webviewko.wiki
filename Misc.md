# About CLI

If you're looking for a commandline interface like what webviewjar have, you may see [Winterreisender/webviewkoCLI](https://github.com/Winterreisender/webviewkoCLI)

# About Kotlin/Android

We're waiting for webview's Android support in [webview#426](https://github.com/webview/webview/pull/426) and [webview#103](https://github.com/webview/webview/issues/103). It not a good idea for a "binding" libary to support Android using `Webview` component in Android.

# About Kotlin/Native

There's an experimental WIP Kotlin/Native binding  in [experimental/kotlin-native](https://github.com/Winterreisender/webviewko/tree/main/experimental/kotlin-native)
 that works on Windows 10 x64, single thread, without `dispath` now. There's also a experimental native webviewkoCLI in [webviewkoCLI v0.1.1](https://github.com/Winterreisender/webviewkoCLI/releases/tag/0.1.1)

We're trying bind webview with Kotlin/Native statically but find it quite difficult with litte of references, examples. Our program won't link with `undefined symbol: std::__throw_bad_array_new_length()` and we think it is related to `mingw 9.0.0`. We'll wait for Kotlin/Native to upgrade their Mingw to a newer version.

# About webviewko and webviewJar

Initially I just want a webviewJar with a newer webview version. But eventually I rewrite the bindings in pure Kotlin with a little different API. I think it should be an alternative rather than a modified version of webviewjar.

Kotlin is a JVM language that could interop with Java. Comparing to webviewJar, which can also be used by both Java and Kotlin, there are some difference:

- webviewko is written in pure Kotlin and webviewJar is written in Java
- webviewko use a newer version of webview and support Java/Kotlin build systems like Gradle and Maven using JitPack.io
- webviewko provide a DSL style API and a native API 
- webviewJar have a better CLI expeience and support JSON serialization using NanoJSON, webviewko decide to leave it to the users to decide which libary thet want to use, we provide a kotlinx-serialization-json example.
- webviewJar is smaller (0.5 MB) than webviewko (3.5 MB in CLI, 0.5~3.5MB in build systems) and compatible to older Java (1.8). webviewko use newer Java version (11, 17) 

# About JNA API

You can use JNA Layer API directly,  see the `jnaFull` or `jnaLayer` in [TestKt](https://github.com/Winterreisender/webviewko/blob/main/src/test/kotlin/TestKt.kt) and [TestJava](https://github.com/Winterreisender/webviewko/blob/main/src/test/java/TestJava.java) for examples. 

In some cases you do not need JNA layer API or you plan to add JNA independently, you may exclude jna inside webviewko:

```kotlin
// build.gradle.kts

implementation("com.github.Winterreisender:webviewko:v0.0.1-experimental.15") {
    exclude("net.java.dev.jna","jna")
}

// Then you can add JNA independently
implementation("net.java.dev.jna:jna:5.11.0")
```

  ~~(for version < v0.0.1-experimental.15)To use JNA Layer API, you must import JNA first.~~

# About x86-32 and ARM Support

It's possible to support x86-32 and ARM and should be easy to do. What we need is just x86-32 and ARM native libaries and maybe a x86-32 and ARM Java environment. If you do have an use case, let us know and we'll start trying to do it. If you have these native libaries, make a pull request and we'll be appreciated.

# About Java 8

It's possible to support Java 8 and should be easy to do. If you do have an use case, let us know and we'll start doing it, or just make a pull request.

# About Binary Libs

We used to use x64 binary libs (dll, so, dylib) from [webview_csharp](https://github.com/webview/webview_csharp/tree/master/libs) [f9e0550](https://github.com/webview/webview_csharp/commit/f9e0550c4bfc9f1620baf517094aa5308824def8).
Since `v0.0.1-experimental.10`, we use libs in [webview_nativebuild](https://github.com/Winterreisender/webview_nativebuild)

See the [the changelog of releases](https://github.com/Winterreisender/webviewko/releases/) for the version of x64 binary libs we used.

# About Stability

[webviewko](https://github.com/Winterreisender/webviewko) is in very early developing period.

# About Language

All languages, including English, 中文, are accepted.



# About the Version Number

I always forget to change the `version` in build.gradle.kts, so you may see older version number that are not consistent with the release version, that's quite normal.

# About Kotlin Multiplatform Bindings

That would be a great idea and should not be difficult since there's a good [example](https://kotlinlang.org/docs/native-app-with-c-and-libcurl.html#create-a-definition-file) here. Tell us via [GitHub Discussions](https://github.com/Winterreisender/webviewko/discussions) if you have use cases.
