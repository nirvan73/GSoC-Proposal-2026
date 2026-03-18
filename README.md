# GSOC 2026: Compose Multiplatform Migration 
# Introduction

### Contact Information

* **Name:** Nirvan Jain
* **IRC nick:** nirvan_jain
* **Email:** [nirvanj73@gmail.com](mailto:nirvanj73@gmail.com)
* **GitHub:** [nirvan73](https://github.com/nirvan73)
* **LinkedIn:** [Nirvan Jain](https://www.linkedin.com/in/nirvan-jain/)

I am a sophomore at the Indian Institute of Information Technology Jabalpur (IIITDMJ), pursuing **B.Tech in Computer Science and Engineering**. Music has always been an integral part of my daily life, whether while coding or simply relaxing, which makes the ListenBrainz project particularly meaningful to me. I began my **Android Development journey** in my second semester where I started building small-scale applications to explore the Android ecosystem. I have also actively participated in **community level intra-college Android development events** and contributed to collaborative Android projects. Alongside app development, I enjoy solving algorithmic challenges through **Competitive Programming**, which helps me strengthen my problem-solving and analytical thinking skills. I am also part of the Programming Club of the Institute, we together **guide the juniors** who are eager and passionate to start their coding journey.

I am highly familiar with the entire tech stack, having worked extensively with **Kotlin, Jetpack Compose, and MVVM across multiple projects**. More importantly, I am genuinely passionate about this project because it focuses on extending ListenBrainz to an important group of users that currently lacks a dedicated application, iOS users. By leveraging **Kotlin Multiplatform and Compose Multiplatform**, this project aims to build an iOS application while sharing a large portion of the existing Android codebase. ListenBrainz, with its community-driven nature, has the potential to grow into a social, interactive platform for people who love music and want deeper insights into their listening habits. Contributing to this evolution by **enabling a unified codebase that supports both Android and iOS platforms** makes this opportunity incredibly exciting for me.

# Project Overview

The current **ListenBrainz mobile application** primarily exists as an Android app built using **Kotlin, Jetpack Compose, and the MVVM architecture**. While it provides a comprehensive interface for interacting with listening data, a fully functional iOS version is not yet available. An earlier attempt to build an **iOS application** using Swift and SwiftUI resulted in duplicated development effort since both platforms required maintaining separate codebases. Maintaining independent Android and iOS applications increases development overhead, as features, bug fixes, and architectural changes must be implemented separately for each platform. This slows down development and makes long-term maintenance more complex.

**Kotlin Multiplatform (KMP)**, along with **Compose Multiplatform**, provides an effective solution by enabling a shared codebase across platforms. With KMP, core layers such as business logic, networking, and data management can be shared, while **platform-specific implementations** can be handled using the `expect/actual` mechanism. Compose Multiplatform further enables sharing a large portion of the **UI across Android and iOS**.

In this project, I aim to progressively migrate the existing Android application toward a **Compose Multiplatform architecture**. This will involve identifying Android-specific components, moving shared logic into common modules, and replacing platform-specific **libraries with multiplatform-compatible alternatives**. Where platform-specific functionality is required, I plan to use platform-specific implementations using **`expect/actual`** mechanisms to maintain compatibility across platforms.

Instead of rewriting the application from scratch, my approach will focus on **gradual modularization and migration**, ensuring that the current Android application remains functional while the new multiplatform architecture is introduced step by step.

Through this migration, I will:

* Move shared business logic to **`commonMain`**
* Replace Android-specific libraries with **multiplatform alternatives**
* Refactor networking, serialization, dependency injection, and storage systems
* Ensure platform-specific features continue to work through **`expect/actual`** abstractions

This will ultimately transform the application into a **shared cross-platform codebase**, significantly improving maintainability and enabling future expansion to other platforms.

# My Contributions

I have been a contributor to ListenBrainz since December 2025 and have worked on implementing **Shimmer Effect** over all the Tabs of Feed and Profile screens. I have also worked on **extending the search functionality** for playlists, artists, albums and tracks, along with some major bug fixes.

* **My PRs till date:** [Click here](https://github.com/metabrainz/listenbrainz-android/pulls?q=is%3Apr+is%3Aclosed+author%3Anirvan73)
* **My commits till date:** [Click here](https://github.com/metabrainz/listenbrainz-android/commits?author=nirvan73)

# Deliverables Overview

The goal of this project is to migrate the current Android-only codebase to a Kotlin Multiplatform architecture, allowing shared logic to reside in **`commonMain`** while platform-specific implementations remain in **`androidMain`** and **`iosMain`**.

Wherever possible, I will replace Android-only dependencies with multiplatform-compatible libraries to ensure the application can run across Android and iOS.

## *Compose Multiplatform UI Migration*

The current application UI is built using **Android Jetpack Compose**, which is tied to the Android runtime. To enable cross-platform UI sharing, I will migrate the UI layer to **Compose Multiplatform (CMP)**.

Compose Multiplatform allows most UI code to be shared across platforms while keeping platform entry points separate.

### Migration Goals

* Move reusable UI components to **`commonMain`**
* Replace Android-specific Compose setup with CMP entry points
* Enable shared UI logic across Android and iOS

### Implementation Plan

I will migrate UI composables to the shared module:

<p align="center">
  <img src="https://github.com/user-attachments/assets/c9905129-577c-445e-bea7-c340d735266c" style="width: 50%;  display: inline-block;">
</p>


#### Android Entry Point

Android will continue to use an **Activity-based entry point**.

```java
class MainActivity : ComponentActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        setContent {
            App()
        }
    }
}
```

#### iOS Entry Point

The iOS entry point will use **`ComposeUIViewController`**.



```java
fun MainViewController() = ComposeUIViewController {
    App()
}
```


This function resides in `iosMain` and allows Swift to launch the shared Compose UI.

<p align="center">
<img src="https://github.com/user-attachments/assets/9f4c85d2-5cbf-43cf-b888-98f5efb70761" style="width: 75%; display: inline-block;"/>
</p>

---

## *Navigation System Migration*

The current ListenBrainz app uses **Navigation 2.0**, which relies on “string routes” and a hidden backstack that only works on **Android**. This makes it difficult to maintain a consistent experience for iOS users.

I will migrate the app to **Navigation 3**. Instead of a hidden system, I will manage a **user-owned backstack** using a standard Kotlin collection. By treating navigation as shared data, I can ensure the user’s path is 100% identical on both platforms and make state restoration much easier.

### Why Navigation 3?

* **KMP Native:** Built specifically for Multiplatform, removing Android-specific lifecycle dependencies.
* **Shared Graph:** Define the app structure once in **`commonMain`** for both Android and iOS.
* **Consistent Behavior:** Managing the backstack in shared code ensures identical flow across platforms.
* **Type-Safety:** Replaces fragile strings with **`@Serializable`** objects to catch errors at compile-time.

### Implementation Plan

Navigation logic will be moved to `commonMain`.

#### a) Update `libs.versions.toml`

```toml
[versions]
navigation3 = "1.0.0-alpha01"

[libraries]
jetbrains-navigation3-ui = { module = "org.jetbrains.androidx.navigation3:navigation3-ui", version.ref = "navigation3" }
```

Instead of using a **`NavController`** with string-based routes, I will manage a **backstack** of **`Screen`** objects.

```java
fun AppNavigation() {
    val backstack = rememberSaveableMutableStateListOf<Screen>(Screen.DashBoard)

    val navEventState = rememberNavigationEventState(
        currentInfo = NavigationEventInfo.None
    )
    NavigationBackHandler(
        state = navEventState,
        isEnabled = backstack.size > 1,
        onBackCompleted = {
            backstack.removeLast()
        },
    )

    NavDisplay(
        backstack = backstack,
        onBack = { if (backstack.size > 1) backstack.removeLast() }
    ) { screen ->
        // Render the screens
    }
}
```

---

## *DI & State Management: Unified Dependency Injection with Koin*

To make ListenBrainz truly work for both Android and iOS, I will lead the migration of our Dependency Injection (DI) system to a unified KMP setup. Currently, our app uses **`koin-android`** and **`koin-androidx-compose`**, which only work on Android. This stops us from using the same logic on iOS.

By switching to **`koin-compose`**, I will share all business logic, ViewModels, networks, and repositories across both platforms via the **`sharedModule`**. My approach uses a simple **`expect/actual`** pattern: I will keep the core logic in a shared folder (**`commonMain`**) and only write platform-specific code (like audio players, HTTP engines etc) where absolutely necessary.

### Implementation Plan

#### a) `commonMain` (Shared Initialization)

I will define the **`initKoin`** function in **`commonMain`**. This is the universal entry point that both platforms will call to set up the shared repositories and ViewModels.

```java
val sharedModule = module {
    // Services
    single {
        Ktorfit.Builder()
            .httpClient(get()) // Gets the platform specific HttpClient
            .baseUrl("https://api.listenbrainz.org/1/")
            .build()
            .create<ListenService>()
    }

    // Repos
    singleOf(::ListenRepository)
    singleOf(::SocialRepository)

    // ViewModels
    viewModelOf(::ListensViewModel)
    viewModelOf(::UserViewModel)
}

// The contract for platform specific needs
expect val platformModule: Module

// Global init
fun initKoin(config: KoinAppDeclaration? = null) = startKoin {
    config?.invoke(this)
    modules(sharedModule, platformModule)
}
```

#### b) `androidMain` (The Android Shell)

On **Android**, I will provide the **OkHttp** engine and link the shared graph to the Application context.

```java
actual val platformModule = module {
    // Android specific engine
    single { HttpClient(OkHttp) }

    // Android specific services
    single { BrainzPlayerService(androidContext()) }
}

// init in Android app class
fun initAndroidKoin(context: Context) = initKoin {
    androidContext(context)
    androidLogger()
}
```

#### c) `iosMain` (The iOS Entry Point)

For **iOS**, I will provide the native **Darwin** engine and a helper for the Swift side.

```java
actual val platformModule = module {
    // iOS specific engine
    single { HttpClient(Darwin) }
}

// Swift calls this via 'KoinInitKt.doInitIosKoin()'
fun initIosKoin() = initKoin()
```

---

## *ViewModel & Lifecycle Migration: Adopting KMP Compatible Architecture*

The current ListenBrainz app uses **`androidx.lifecycle.ViewModel`** and **`androidx.lifecycle.viewModelScope`**, both of which are tightly coupled to the Android lifecycle runtime. While these work perfectly on Android, they are unavailable on iOS, making the existing ViewModels completely non-portable. To enable true **shared business logic**, I will migrate the ViewModel layer to **`org.jetbrains.androidx.lifecycle:lifecycle-viewmodel`**, the official **Kotlin Multiplatform extension of Jetpack Lifecycle** maintained by JetBrains.

### Implementation Plan

#### a) Update `libs.versions.toml`

Replace the Android-specific lifecycle artifacts with their multiplatform equivalents.

```toml
[libraries]
# KMP lifecycle replacements
lifecycle-viewmodel         = { module = "org.jetbrains.androidx.lifecycle:lifecycle-viewmodel",         version.ref = "lifecycle" }
lifecycle-viewmodel-compose = { module = "org.jetbrains.androidx.lifecycle:lifecycle-viewmodel-compose", version.ref = "lifecycle" }
lifecycle-runtime-compose   = { module = "org.jetbrains.androidx.lifecycle:lifecycle-runtime-compose",   version.ref = "lifecycle" }

# Koin KMP replacements
koin-compose                = { module = "io.insert-koin:koin-compose",           version.ref = "koin-compose" }
koin-compose-viewmodel      = { module = "io.insert-koin:koin-compose-viewmodel", version.ref = "koin-compose" }
```

A shared ViewModel looks like this:

```java
class ListensViewModel(
    private val listenRepository: ListenRepository
) : ViewModel() {

    private val _listens = MutableStateFlow<List<Listen>>(emptyList())
    val listens: StateFlow<List<Listen>> = _listens.asStateFlow()

    fun fetchListens(username: String) {
        viewModelScope.launch {
            _listens.value = listenRepository.getListens(username)
        }
    }

    override fun onCleared() {
        super.onCleared()
    }
}
```

#### b) Handling `RemoteMediaHandler` and Android-Specific Dependencies

The trickier case is **`BrainzPlayerViewModel`**. Right now it directly uses **`RemoteMediaHandler`**, an Android-only class that controls media playback through **`MediaSessionCompat`** and talks to **`BrainzPlayerService`** via **`MediaBrowserCompat`**. Since iOS has no concept of these Android classes, this ViewModel cannot simply be moved to **`commonMain`** as is.

**Pattern: Abstract the dependency behind a shared interface**

Instead of injecting `RemoteMediaHandler` directly into the ViewModel, I will define a platform-agnostic interface in **`commonMain`** that exposes only the behavioral contract: play, pause, seek, and current playback state. The Android implementation wraps the real `RemoteMediaHandler`, while the iOS implementation will back the same interface with an iOS-specific lib.

```java
// inside commonMain
interface RemoteMediaController {
    val playbackState: StateFlow<PlaybackState>
    fun play(trackId: String)
    fun pause()
    fun seekTo(positionMs: Long)
    fun skipToNext()
    fun skipToPrevious()
}

// inside commonMain
class BrainzPlayerViewModel(
    private val remoteMediaController: RemoteMediaController, // shared interface, not RemoteMediaHandler
    private val listenRepository: ListenRepository
) : ViewModel() {

    // expose playbackState from shared interface
    val playbackState = remoteMediaController.playbackState

    // all the actions to be performed by shared remote:
    // onPlayTrack -> submit listen via listenRepository
    // onPause
    // onSeek
}
```

---

## *Paging Migration: Moving to KMP-Compatible Paging*

The current app uses **`paging-runtime-ktx`** for constructing `Pager` and managing `PagingData`, and `paging-compose` for consuming paging streams in Compose via `collectAsLazyPagingItems`. Both are tied to the Android runtime only and cannot be used in `commonMain`. However, as of Feb 26, the official AndroidX Paging library now ships full KMP support across all three of its dependencies. **`paging-common`**, **`paging-compose`**, and **`paging-testing`**  covering both Android and iOS platforms. This means `PagingSource`, `Pager`, and `collectAsLazyPagingItems` all move to **`commonMain`** and work identically on both Android and iOS, with no third-party library, no manual `load()` driving on iOS as well.

---

## *Media Player Migration: Abstracting ExoPlayer Behind a Shared Interface*

The current app uses **`google-exoplayer-core`**, **`google-exoplayer-ui`**, and **`google-exoplayer-mediasession`** for all media playback. ExoPlayer is a fully Android-specific library, it depends on Android’s **context**, **`MediaSession`**, and **`AudioManager`**, and has no concept of iOS. On the iOS side, the native equivalent is **`AVPlayer`**, which is part of Apple’s **AVFoundation** framework and is equally platform-specific. Since neither can be used in **`commonMain`** directly, the solution is to define a shared `BrainzPlayer` interface in **`commonMain`** that both platforms implement independently, Android using ExoPlayer, iOS using AVPlayer.

Beyond just the player engine, the current app also has **`BrainzPlayerService`** where **`MediaBrowserServiceCompat`** manages ExoPlayer, **`MediaSessionCompat`**, the notification manager, and the queue navigator entirely within Android’s media architecture. This service cannot move to **`commonMain`**, but everything it manages, queue logic, playable state, and repositories are pure Kotlin and can be extracted to **`commonMain`** and shared across both platforms. iOS gets equivalent functionality through **`AVAudioSession`** and **`MPRemoteCommandCenter`**.

### Implementation Plan

#### a) Update `libs.versions.toml`

ExoPlayer dependencies stay exactly as-is but are now explicitly scoped to `androidMain` only.

```toml
[versions]
exoplayer = "2.19.1"
# no new dependency needed for AVPlayer

[libraries]
# These stay exactly the same but are now explicitly androidMain only
google-exoplayer-core         = { module = "com.google.android.exoplayer:exoplayer-core",         version.ref = "exoplayer" }
google-exoplayer-ui           = { module = "com.google.android.exoplayer:exoplayer-ui",           version.ref = "exoplayer" }
google-exoplayer-mediasession = { module = "com.google.android.exoplayer:extension-mediasession", version.ref = "exoplayer" }
```

#### b) Define Shared Interface and State in `commonMain`

* **`Track`** - holds the track metadata needed for playback: `id`, `title`, `artist`, `streamUrl`
* **`PlayerState`** - captures the complete playback state: `isPlaying`, `currentTrack`, `positionMs`, `durationMs`, `isBuffering`
* **`BrainzPlayer`** - the shared interface both platforms must implement

```java
// inside commonMain
interface BrainzPlayer {
    val playerState: StateFlow<PlayerState>
    fun play(track: Track)
    fun pause()
    fun resume()
    fun seekTo(positionMs: Long)
    fun skipToNext()
    fun skipToPrevious()
    fun release()
}
```

#### c) Extract Shared Queue and State Logic to `commonMain`

```java
// inside commonMain
class BrainzPlayerQueue(
    private val appPreferences: AppPreferences,
    private val songRepository: SongRepository
) {
    // expose current playable as StateFlow
    // init queue from appPreferences
    // updateCurrentPlayable and update StateFlow
}
```

#### d) Android: `BrainzPlayerService` stays, `ExoPlayerController` bridges it

I will write a **`ExoPlayerController`** class that sits on top of the `BrainzPlayerService` and bridges it to the shared **`BrainzPlayer`** interface. I will connect it to **`BrainzPlayerService`** via **`MediaBrowserCompat`** and dispatch all playback commands through **`MediaController`** transport controls, reflecting the current **`MediaSession`** state back into the shared **`PlayerState` `StateFlow`**. For queue management, I will delegate entirely to **`BrainzPlayerQueue`** which lives in **`commonMain`**.

```java
// inside androidMain
class ExoPlayerController(context, queue) : BrainzPlayer {

    // connect to BrainzPlayerService via MediaBrowserCompat
    // sync MediaSession state into _playerState StateFlow

    // actions managed by MediaController:
    // play, pause, resume, seekTo, skipToNext, skipToPrevious
    // release -> disconnect MediaBrowserCompat
}

actual val platformModule = module {
    single { BrainzPlayerQueue(get(), get()) }
    single<BrainzPlayer> { ExoPlayerController(PlatformContext(androidContext()), get()) }
}
```

#### e) iOS: `AVPlayerController` implements the same interface

On iOS there is no **`MediaBrowserServiceCompat`**. Instead, **`AVPlayer`** combined with **`AVAudioSession`** and **`MPRemoteCommandCenter`** covers the same impl: bg playback, lock screen controls, and now playing info.

```java
// inside iosMain
class AVPlayerController(queue) : BrainzPlayer {

    // init AVAudioSession with playback category
    // equivalent of MediaBrowserServiceCompat

    // register MPRemoteCommandCenter handlers
    // equivalent of MediaSessionCompat

    // actions managed by AVPlayer:
    // play -> update MPNowPlayingInfoCenter (equivalent of BrainzPlayerNotificationManager)
    // pause, resume, seekTo
    // skipToNext/Previous -> advance/rewind queue via BrainzPlayerQueue
    // release -> deactivate AVAudioSession
}

actual val platformModule = module {
    single { BrainzPlayerQueue(get(), get()) }
    single<BrainzPlayer> { AVPlayerController(get()) }
}
```

#### f) Consuming `BrainzPlayer` via `BrainzPlayerViewModel` in Shared UI

Since **`BrainzPlayerViewModel`** lives in **`commonMain`** and only depends on the **`BrainzPlayer`** interface, the player screen composable is fully shared and renders identically on both platforms.

---

## *WorkManager Migration: Platform-Specific Background Task Scheduling*

The current app uses **`androidx.work:work-runtime-ktx`** for scheduling background tasks such as syncing local music and submitting `playing_now` updates. WorkManager is a fully Android-specific library, it depends on Android’s **`JobScheduler`**, **`AlarmManager`**, and **`BroadcastReceiver`**, and has no KMP equivalent. On iOS, I will use **`BGTaskScheduler`**, which is part of Apple’s **BackgroundTasks** framework.

### Implementation Plan

#### a) Update `libs.versions.toml`

WorkManager dependency stays exactly as-is but is now explicitly scoped to `androidMain` only.

```toml
[versions]
work = "2.10.0"
# no new dependency needed for BGTaskScheduler

[libraries]
# Stays exactly the same but is now explicitly androidMain only
androidx-work-runtime-ktx = { module = "androidx.work:work-runtime-ktx", version.ref = "work" }
```

#### b) Define Shared Interface in `commonMain`

```java
// inside commonMain
sealed class BackgroundTask {
    object SyncListens : BackgroundTask()
    object SubmitPlayingNow : BackgroundTask()
    object SyncLocalMusic : BackgroundTask()
}

interface BackgroundTaskScheduler {
    fun schedule(task: BackgroundTask)
    fun cancel(task: BackgroundTask)
    fun cancelAll()
}
```

The **`BackgroundTaskScheduler`** can be injected into any ViewModel or repository in **`commonMain`** that needs to trigger background work.

#### c) Android Implementation using WorkManager in `androidMain`

```java
// inside androidMain
class WorkManagerTaskScheduler(
    private val context: Context
) : BackgroundTaskScheduler {

    // actions: schedule (SyncListens, SubmitPlayingNow, SyncLocalMusic), cancel, cancelAll
}

actual val platformModule = module {
    single<BackgroundTaskScheduler> { WorkManagerTaskScheduler(PlatformContext(androidContext())) }
}
```

#### d) iOS Implementation using `BGTaskScheduler` in `iosMain`

On iOS, I will implement the same interface using **`BGTaskScheduler`** from Apple’s **BackgroundTasks** framework. Each `BackgroundTask` maps to a registered **`BGAppRefreshTaskRequest`** or **`BGProcessingTaskRequest`**.

```java
// inside iosMain
class BGTaskSchedulerImpl : BackgroundTaskScheduler {

    // actions: schedule (SyncListens, SubmitPlayingNow, SyncLocalMusic), cancel, cancelAll
}

actual val platformModule = module {
    single<BackgroundTaskScheduler> { BGTaskSchedulerImpl() }
}
```

#### e) Consuming `BackgroundTaskScheduler` in Shared Code

Since **`BackgroundTaskScheduler`** lives in **`commonMain`** and is injected via Koin, any ViewModel or repository that needs to schedule background work simply depends on the interface.

---

## *WebView Migration*

The current **`CreateAccountWebClient`** and similar files extend Android’s **`WebViewClient`** and do more than render a URL, they manipulate the DOM, inject JavaScript, listen for captcha completion, and submit the registration form by calling **`evaluateJavascript()`** directly. Every part of this is coupled to **`android.webkit`**.

To migrate this, I will use **`compose-webview-multiplatform`** by **KevinnZou**. This library wraps **Android’s `WebView`** and **iOS’s `WKWebView`** behind a single shared Composable and exposes a common API for JS evaluation, navigation state, and page lifecycle. The three JS scripts (captcha hide, captcha listener, form submission) stay unchanged because they run inside the browser context on both platforms.

### Implementation Plan

#### a) Update `libs.versions.toml`

```toml
[versions]
webview-kmp = "1.9.40"

[libraries]
webview-multiplatform = { module = "io.github.kevinnzou:compose-webview-multiplatform", version.ref = "webview-kmp" }
```

#### b) Replace `WebViewClient` subclasses

```java
// inside commonMain
class CreateAccountWebClient(
    private val callbacks: WebViewClientInterface
) : AccompanistWebViewClient() {

    // onPageStarted, onPageFinished, onReceivedError
    // no Build.VERSION.SDK_INT check needed
    // single descriptive error message works on both platforms
}
```

#### c) Replace `evaluateJavascript`

The KMP library provides **`WebViewNavigator.evaluateJavaScript()`** in `commonMain` — a direct drop-in replacement. The JavaScript strings themselves move to `commonMain` completely unchanged.

#### d) Replace `JSONObject.quote`

Replace with **`kotlinx-serialization-json`**’s `Json.encodeToString()` — already in the project and fully KMP compatible. One line change.

#### e) Replace `toUri()`

Replace with Ktor’s **`Url`** parser — already in the project as a dependency and works in `commonMain`.

#### f) Handle `window.AndroidInterface.onCaptchaVerified()` via `expect/actual`

This is the only genuinely platform-specific part. Right now a JS interface named **`AndroidInterface`** is registered on Android’s `WebView` via **`addJavascriptInterface`**. On **iOS**, `WKWebView` does the same thing via **`WKScriptMessageHandler`**. I will keep the JS string itself in `commonMain` unchanged and only abstract the bridge registration behind `expect/actual`.

---

## *Migrating System Bar Control Away from Accompanist*

The app currently uses **`accompanist-systemuicontroller`** to control status and navigation bar colors. The migration target is **`Activity.enableEdgeToEdge()`** from `androidx.activity`.

iOS handles edge-to-edge through `ComposeUIViewController` automatically, no setup needed there.

The onboarding and create account screens already force white system icons regardless of theme. Since that behavior needs to survive the migration, I plan to use `expect/actual` functions for platform-specific impl in `commonMain`. **Android** uses **`WindowInsetsControllerCompat`**, **iOS** uses **`UIStatusBarStyle`**. Everything else, navigation bar padding, insets, system bar spacing can be moved to `commonMain` using CMP’s `WindowInsets` modifiers: `statusBarsPadding()`, `navigationBarsPadding()`, etc.

```java
// inside commonMain
expect fun setStatusBarIconColor(window: Any, useLightIcons: Boolean)

@Composable
fun SetStatusAndNavigationBarTheme(backStack: NavBackStack) {
    val isDarkTheme = isSystemInDarkTheme()
    val uiMode by collectAsState()

    LaunchedEffect(backStack.lastIndex, uiMode) {
        val useLightIcons =
            if (/* onboarding or create account screen */) {
                true
            } else {
                when (uiMode) {
                    FOLLOW_SYSTEM -> isDarkTheme
                    DARK          -> true
                    LIGHT         -> false
                }
            }
        setStatusBarIconColor(window, useLightIcons)
    }
}

// inside androidMain
actual fun setStatusBarIconColor(window: Any, useLightIcons: Boolean) {
    WindowInsetsControllerCompat(window as Window, (window as Window).decorView).apply {
        isAppearanceLightStatusBars     = !useLightIcons
        isAppearanceLightNavigationBars = !useLightIcons
    }
}

// inside iosMain
actual fun setStatusBarIconColor(window: Any, useLightIcons: Boolean) {
    UIApplication.sharedApplication.setStatusBarStyle(
        if (useLightIcons) UIStatusBarStyleLightContent
        else UIStatusBarStyleDarkContent
    )
}
```

---

## *Browser Migration: Moving to Platform-Specific URL Handling*

The current app uses **`androidx.browser`** for opening external URLs in a Custom Tab. The only usage is in **`DonateActivity`** which opens `https://metabrainz.org/donate` and immediately finishes. I will replace this with a simple `expect/actual` function in `commonMain` and delete **`DonateActivity`** entirely.

```java
// commonMain
expect fun openUrlInBrowser(url: String)

// androidMain
actual fun openUrlInBrowser(url: String) {
    // CustomTabsIntent.Builder().build().launchUrl(context, Uri.parse(url))
}

// iosMain
actual fun openUrlInBrowser(url: String) {
    // SFSafariViewController(NSURL.URLWithString(url))
}
```

---

## *Lottie Migration: Moving to Compottie*

The current app uses **`com.airbnb.android:lottie-compose`** for rendering Lottie animations. This is **Android-only** and cannot be used in **`commonMain`**. I will replace it with **`io.github.alexzhirkevich:compottie`**, a **KMP-compatible Lottie** implementation that supports both Android and iOS with the same API.

### Implementation Plan

#### a) Update `libs.versions.toml`

```toml
[libraries]
# will remove this one
lottie-compose = { module = "com.airbnb.android:lottie-compose", version.ref = "lottie" }

# will add these
compottie     = { module = "io.github.alexzhirkevich:compottie",     version.ref = "compottie" }
compottie-dot = { module = "io.github.alexzhirkevich:compottie-dot", version.ref = "compottie" }
```

#### b) Consuming Compottie in `commonMain`

I will move all animation `.json` files from `androidMain/res/raw` to `commonMain/composeResources/files` so they are accessible via the shared **`Res` API** on both platforms.

```java
val composition by rememberLottieComposition {
    LottieCompositionSpec.JsonString(Res.readBytes("files/loading.json"))
}

LottieAnimation(
    composition = composition,
    modifier = Modifier.size(200.dp)
)
```

---

## *Permissions Migration: Moving to MOKO Permissions*

The current app uses **`com.google.accompanist:accompanist-permissions`** for handling runtime permissions. This is Android-only and cannot be used in **`commonMain`**. On **iOS**, permissions are handled completely differently, declared in **`Info.plist`** and requested via platform-specific APIs. I will replace this with **`moko-permissions`**, which provides a **unified KMP API** for requesting and checking permissions across **both Android and iOS**.

### Implementation Plan

#### a) Update `libs.versions.toml`

```toml
[libraries]
# will remove this one
google-accompanist-permissions = { module = "com.google.accompanist:accompanist-permissions" }

# will add these
moko-permissions         = { module = "dev.icerock.moko:permissions",         version.ref = "moko-permissions" }
moko-permissions-compose = { module = "dev.icerock.moko:permissions-compose", version.ref = "moko-permissions" }
```

#### b) Replace Accompanist permission handling in `commonMain`

```java
// existing impl with Accompanist
val permissionState = rememberPermissionState(
    android.Manifest.permission.POST_NOTIFICATIONS
)
if (permissionState.status.isGranted) { }
else { permissionState.launchPermissionRequest() }


// impl with MOKO
val factory    = rememberPermissionsControllerFactory()
val controller = remember(factory) { factory.createPermissionsController() }
BindEffect(controller)

val scope = rememberCoroutineScope()
scope.launch {
    val isGranted = controller.isPermissionGranted(Permission.REMOTE_NOTIFICATION)
    if (!isGranted) controller.providePermission(Permission.REMOTE_NOTIFICATION)
}
```

#### c) Permission mapping

Every `android.Manifest.permission` used in the app maps directly to a MOKO Permission. For example: **`POST_NOTIFICATIONS`** (Android Manifest) → **`Permission.REMOTE_NOTIFICATION`** (MOKO works on both platforms).

---

## *Onboarding Migration*

The onboarding flow has five screens: **Introduction**, **Login & Create Account**, **Permissions** (push notifications and local storage), **Listen Submission** setup, and **third-party app selection** for notification reading.

The **first three screens** have no Android-specific code, so I’ll move them to **`commonMain`** as shared Compose Multiplatform composables. The **permissions on the third screen** map cleanly to MOKO equivalents that work on both platforms.

The **last two screens** are a different story. **Listen Submission** setup and the **third-party app selector** both depend on **`NotificationListenerService`**, which lets the app read notifications from other apps like Spotify or YouTube Music. iOS simply does not allow this and no API, no workaround. So these two screens stay in **`androidMain`** and won’t exist in the iOS build at all.

### Implementation Plan

#### a) Define shared and Android-only screens

```java
// inside commonMain
sealed class OnboardingScreen {
    object Introduction   : OnboardingScreen()
    object LoginAndCreate : OnboardingScreen()
    object Permissions    : OnboardingScreen()
}

// inside androidMain
sealed class AndroidOnboardingScreen {
    object ListenSubmission : AndroidOnboardingScreen()
    object AppSelector      : AndroidOnboardingScreen()
}
```

The onboarding graph in **`commonMain`** walks both platforms through `Introduction → LoginAndCreate → Permissions`. On **Android** it then hands off to **`androidMain`** for the final two screens. On **iOS**, the flow ends after Permissions.

---

## *Spotify App Remote*

The Spotify App Remote SDK connects to the Spotify client and controls playback directly. It’s **Android-only** Spotify has never released an iOS equivalent and there’s no third-party alternative that replicates the same functionality.

Rather than building a fake abstraction around something that can’t work on iOS, I’ll scope the entire Spotify App Remote integration to **`androidMain`** and provide a minimal stub in **`iosMain`** to keep the build green.

```java
// inside iosMain
class IOSSpotifyController : SpotifyController {
    override fun connect() {
        // Not supported on iOS.
    }
}
```

---

## *Shimmer Migration: From Android-Only to Universal UI*

Currently, the ListenBrainz **shimmer effect** relies on **`com.valentinilk.shimmer`**, which is strictly tied to the Android runtime. This creates a technical bottleneck for the iOS target.

I will lead the migration to **`kmp-shimmer-compose`**, moving the loading state logic from individual platform-specific modifiers to a **centralized**, shared environment in **`commonMain`**. This ensures that our “Skeleton UI” is 100% **consistent** and **high-performance** on **both Android and iOS**.

### Implementation Plan

#### a) Update `libs.versions.toml`

```toml
[libraries]
kmp-shimmer = { module = "io.github.suwasto:kmp-shimmer-compose", version = "1.0.5" }
```

#### b) Refactor to container-based approach in `commonMain`

```java
fun ShimmerListensItem() {
    ShimmerContainer(
        modifier = Modifier.fillMaxWidth(),
        isLoading = true
    ) {
        // Cover Art Placeholder
        // Title and Artist Card Placeholder
    }
}
```

---

## *Testing Migration*

The current app uses **JUnit** for unit tests, which is tied to the **Android runtime** and cannot be used in **`commonMain`**. To enable shared testing across platforms, I will migrate to **Kotlin Test**, the **standard KMP-compatible testing framework**. This migration has been partially completed.

**Platform-independent tests** will be moved to the **`commonTest`** source set so they can run across both Android and iOS targets. Android-specific UI tests using Espresso and Jetpack Compose UI Test cannot run in shared modules and will remain scoped to **`androidTest`**.

---

# Timeline

The GSoC coding period runs from **May 8 to August 25, 2026**. My college semester ends in late April, so I will be fully available from the start of community bonding with no competing academic commitments. I plan to commit **35–50 hours per week** throughout the project with no travel or other obligations during this period.

## Phase 1: Foundation - KMP Setup, Core Migration & Shared UI

In this phase, I will migrate the dependency injection and lifecycle systems, move all ViewModels to `commonMain`, migrate navigation to Navigation 3, and move the entire UI layer and its dependencies into the shared module. Since the KMP module structure and AppPreferences/DataStore are already in place, work begins on substantive migration from day one. The Android app must remain fully functional throughout.

|    Week    | Task | Priority | Technical Details |
|-----|----|----|----|
| **May 8 - June 1** | Community Bonding | Medium Priority | Conduct a deep audit of every remaining Android-only dependency and its multiplatform replacement, now that the scaffold and DataStore are already shipped. Finalize the migration order and module split with mentor input. Set up an iOS compile check in CI so regressions are caught immediately. Confirm Navigation 3 alpha stability with mentors and agree on the final backstack design. Identify any DataStore or AppPreferences usage that still leaks Android types into call sites and plan fixes. |
| **June 2 - June 8** | Lifecycle & DI Migration | High Priority | Replace `koin-android` / `koin-androidx-compose` with `koin-compose` / `koin-compose-viewmodel`. Replace `androidx.lifecycle` artifacts with JetBrains KMP lifecycle equivalents (`lifecycle-viewmodel`, `lifecycle-viewmodel-compose`, `lifecycle-runtime-compose`). Define shared `initKoin` and `expect val platformModule` in `commonMain`. Provide Android `actual platformModule` with OkHttp engine and iOS `actual platformModule` with Darwin engine. Verify Android build is green with the new DI wiring before moving on. |
| **June 9 - June 15** | ViewModel Migration + Shared App Entry Point | High Priority | Migrate all platform-independent ViewModels (`ListensViewModel`, `UserViewModel`, `SocialViewModel`, etc.) to `commonMain`. Define `RemoteMediaController` interface in `commonMain` and wrap the existing `RemoteMediaHandler` behind an Android actual implementation. Move `BrainzPlayerViewModel` to `commonMain` against the new shared interface. Replace `setContent {}` in `MainActivity` with the shared `App()` composable. Add `MainViewController` in `iosMain` using `ComposeUIViewController`. Validate all ViewModel-driven screens still work correctly on Android. |
| **June 16 - June 22** | Navigation 3 Migration | Critical | Migrate the navigation graph from Navigation 2.0 string routes to Navigation 3 with a user-owned `@Serializable` Screen backstack managed by `rememberSaveableMutableStateListOf`. Move the entire graph definition to `commonMain` and replace `NavController` with `NavDisplay`. Implement `NavigationBackHandler` for consistent back behavior. Validate all navigation flows, deep links, and backstack restoration on Android before proceeding. |
| **June 23 - June 29** | Shared UI Composables + UI Dependency Cleanup | High Priority | Move all screen-level composables, shared components, and theme to `commonMain` (`ui/screens`, `ui/components`, `ui/theme`). Replace `com.valentinilk.shimmer` with `kmp-shimmer-compose` and refactor all shimmer states to the container-based approach in `commonMain`. Replace `accompanist-systemuicontroller` with `expect fun setStatusBarIconColor` backed by `WindowInsetsControllerCompat` on Android and `UIStatusBarStyle` on iOS. Move all inset handling to CMP modifiers. Replace `androidx.browser` / `DonateActivity` with shared `expect fun openUrlInBrowser`. Replace `lottie-compose` with `compottie` and migrate all animation `.json` files from `androidMain/res/raw` to `commonMain/composeResources/files`. |
| **June 30 - July 6** | Stabilization + Pre-Midterm QA | High Priority | Fix any Android regressions introduced during the UI migration weeks. Validate all navigation flows, shimmer states, animations, and system bar behavior end-to-end. Ensure the iOS target compiles and the app shell renders and navigates correctly in the simulator. Prepare midterm demo notes and document all known gaps and follow-up tasks. |

### Midterm Evaluation (July 7 - July 11)

Submit midterm evaluation, incorporate mentor feedback, and address any open regressions before Phase 2 begins.

#### Phase 1 Exit Criteria (before Midterm)

* Android app builds and runs with no regressions on the new DI and lifecycle setup
* All non-platform ViewModels live in `commonMain`
* Navigation graph fully migrated to Navigation 3 in `commonMain`
* All screens, components, and theme live in `commonMain`
* Shimmer, Lottie, system bar, and browser handling fully migrated
* iOS target compiles, app shell renders, and navigation works in the simulator

## Phase 2: Platform Abstractions - Paging, WebView, Media, Background Tasks & Onboarding

This phase tackles the more complex migrations, paging, WebView, media playback, and background task scheduling , each requiring platform-specific implementations behind shared interfaces. It also covers permissions and onboarding migration.

| Week | Task | Priority | Technical Details |
|----|----|----|----|
| **July 12 - July 18** | Midterm Feedback, Fixes + Paging Migration | Critical | Apply mentor feedback and resolve any open regressions from Phase 1. Migrate paging from `paging-runtime-ktx` / `paging-compose` to the official KMP-compatible equivalents (`paging-common`, `paging-compose`, `paging-testing`). Move `PagingSource`, `Pager`, and `collectAsLazyPagingItems` to `commonMain`. Validate all paginated screens on Android and verify the iOS target still compiles. |
| **July 19 - July 25** | WebView Migration | High Priority | Replace all `WebViewClient` subclasses with the KMP `AccompanistWebViewClient` from `compose-webview-multiplatform`. Move `CreateAccountWebClient` to `commonMain`, keeping all callback logic intact. Replace `evaluateJavascript()` with `WebViewNavigator.evaluateJavaScript()`. Replace `JSONObject.quote()` with `Json.encodeToString()` (already in the project). Replace `toUri()` with Ktor’s `Url` parser (already in the project). Abstract the JS bridge (`addJavascriptInterface` on Android vs `WKScriptMessageHandler` on iOS) behind `expect/actual`. |
| **July 26 - August 1** | Media Player Abstraction | Critical | Define `Track`, `PlayerState`, and `BrainzPlayer` interface in `commonMain`. Extract queue management and song index tracking from `BrainzPlayerService` into shared `BrainzPlayerQueue` in `commonMain`, delegating to the already-shared `AppPreferences` and `SongRepository`. Implement `ExoPlayerController` in `androidMain` bridging to `BrainzPlayerService` via `MediaBrowserCompat`. Implement `AVPlayerController` in `iosMain` using `AVPlayer`, `AVAudioSession`, and `MPRemoteCommandCenter`. Wire both via Koin `platformModule`. Verify `BrainzPlayerViewModel` runs correctly against the shared interface on Android. |
| **August 2 - August 8** | WorkManager + Permissions + Onboarding Migration | High Priority | Define `BackgroundTask` sealed class and `BackgroundTaskScheduler` interface in `commonMain`. Implement `WorkManagerTaskScheduler` in `androidMain` and `BGTaskSchedulerImpl` in `iosMain`. Replace `accompanist-permissions` with `moko-permissions`, mapping all `android.Manifest.permission` usages to MOKO equivalents in `commonMain`. Migrate the first three onboarding screens (Introduction, Login & Create Account, Permissions) to `commonMain` as shared CMP composables. Scope `ListenSubmission` and `AppSelector` to `androidMain`. Stub Spotify App Remote in `iosMain` with `IOSSpotifyController`. |

## Final Evaluation - iOS Stabilization, Polish & Documentation

This phase focuses on validating the iOS target end-to-end, resolving any remaining regressions, and leaving the codebase in a clean, well-documented state that any future contributor can pick up immediately.

| Week | Task | Priority | Technical Details |
|----|----|----|----|
| **August 9 - August 15** | iOS QA + Full Regression Pass + Performance | Critical | Run all major user flows through the iOS simulator. Fix crashes and UI regressions. Remove any lingering Android-only imports from `commonMain`. Clean up compiler warnings. Profile and address startup/scroll bottlenecks. Document known iOS limitations and a prioritized follow-up task list. |
| **August 16 - August 22** | Documentation + Final Cleanup | High Priority | Write documentation covering the module structure, every `expect/actual` contract, and both platform entry points. Update the README with build instructions for Android and iOS targets. Remove all unused dependencies and dead code introduced or left behind during migration. Ensure CI is green for both Android and iOS compile checks. |
| **August 23 - August 25** | Final Submission Preparation | Critical | Prepare final evaluation deliverables: a technical report on the full migration, a clear summary of the shared vs platform-specific split, a guide for adding new screens to the multiplatform setup, and a prioritized list of remaining work for post-GSoC. Clean up code, optimize performance, and submit the final GSoC evaluation. |

# Community Affinities

### What type of music do you listen to?

My music taste spans across R&B, Punjabi hip-hop, and indie folk. Some of my favorite artists include The Weeknd, Karan Aujla, and Talwiinder.

A few of my favorite **MBIDs** are:

* `c8b03190-306c-4120-bb0b-6f2ebfc06ea9`
* `4a779683-5404-4b90-a0d7-242495158265`

### What aspects of the project interest you the most?

What draws me most to ListenBrainz is its community-driven nature. It is not just a passive data tracker, it is a platform where people actively share, review, and analyse their listening habits together. The combination of social features, listening statistics, and MusicBrainz’s underlying open music encyclopedia creates a feedback loop where the more people contribute, the richer and more meaningful the experience becomes for everyone.

# Programming Precedents

I wrote my first lines of code in class 11, starting with C++. At the start of college I picked up C properly alongside C++, and from my second semester onward I began exploring Kotlin, which quickly became my primary language. The more I worked with it, the more I appreciated how expressive and safe it is compared to what I had used before.

The turning point for me in open source was an intra-college open source challenge I participated in during a summer vacation. It introduced me to real-world app development workflows, working with Firebase for backend integration, handling async data flows, writing code that other people would read and review. That experience made me take Android development seriously and pushed me to keep building. I have been contributing to ListenBrainz since December 2025, and it is the first external open-source project I have worked on. My contributions so far include implementing the shimmer effect across the Feed and Profile screens, extending search functionality for playlists, artists, albums and tracks, and a number of bug fixes. My PRs and commits are linked in the My Contributions section above.

Beyond the Android ecosystem, I actively participate in competitive programming, which has sharpened how I approach algorithmic problems and think about efficiency. I am also part of the Programming Club at IIITDMJ, where we guide juniors who are just starting their coding journey.

# Practical Requirements

### What computer(s) do you have available for working on your SoC project?

* **Device:** Lenovo LOQ 15IRX9
* **Processor:** 13th Gen Intel Core i7-13650HX (14 Cores, 20 Threads, 2.6 GHz)
* **RAM:** 16 GB
* **OS:** Windows 11 Home

I can commit **35 to 50 hours per week** to this project. During the community bonding period I plan to spend the bulk of that time doing the dependency audit and project structure work described in the timeline above, so that the first day of coding is productive rather than exploratory.

# Post-GSoC Plan

After GSoC, I’ll keep contributing to ListenBrainz. My immediate priority will be anything left unfinished from the project scope. Once that’s done, I want to work on **playlist sorting** by name, date, or last updated, continue improving search across artists, albums, releases, and playlists, and keep chipping away at bugs that accumulate over time.

The **Spotify iOS gap** is also something I want to properly address. Right now the plan is a stub that does nothing, which isn’t a real solution. I’d like to research what’s actually possible on iOS, whether through the **Web API**, community workarounds, or **future SDKs**, and find something that works reasonably well on both platforms.

Metabrainz is a community I want to stay part of well past this summer.
