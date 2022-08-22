# Scaling

See https://github.com/webview/webview/issues/54

A solution for Kotlin/JVM could be

```kotlin
val scales = GraphicsEnvironment.getLocalGraphicsEnvironment().defaultScreenDevice.defaultConfiguration.defaultTransform
WebviewKo().run {
    size((592 * scales.scaleX).toInt(),(458 * scales.scaleY).toInt())
}
```

# Throw exceptions to JS

`JSRejectException` thrown in `bind` will be caught and thrown to JS (reject the Promise). This is a binding to `webview_return` with `status = 1`

```kotlin
bind("ktExceptionTest") {
    throw NotImplementedError() // Should crash
}

bind("jsRejectTest") {
    throw WebviewKo.JSRejectException("NotImplemented") // Should call `Promise.reject(reason :string)` and Get an Exception in JS
}
```

# About Sharing between threads

In accordance with ["Is it safe to share a webview between threads?"](https://github.com/webview/webview/issues/77) :

> As for the thread-safety - the only safe function is webview_dispatch(w, callback). It safely schedules the callback to be run on the main thread on the next main loop iteration.

You're supposed to use [dispatch](https://winterreisender.github.io/webviewko/kdoc/webviewko/com.github.winterreisender.webviewko/-webview-ko/dispatch.html) when you call webview from another thread.

See [Test.kt](https://github.com/Winterreisender/webviewko/blob/main/src/commonTest/kotlin/Test.kt).

# About JSON Serialization

We have not decided which JSON serialization is going to be used, or maybe we should leave it to the user.   
When you use `WebviewKo.bind(name, callback)`, the `callback` parameter is `(String)->String`, and both of the input and output should be Json.  
An example using kotlinx-serialization-json can be found in [Test.kt](https://github.com/Winterreisender/webviewko/blob/main/src/commonTest/kotlin/Test.kt)

# About Window Icon

It's not able to modify the window icon directly now. This is due to [webview #28](https://github.com/webview/webview/issues/28)

# About AWT/Swing Component

Why it's difficult:

Porting webviewko to an AWT/Swing Component is definitely a great idea. But it's quite difficult to embed a native window to AWT/Swing Component. The most method I searched is either nonsense or outdated. If you know how to do it, please make a pull request or tell us about the way.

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