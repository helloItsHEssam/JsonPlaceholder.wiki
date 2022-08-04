//[app](index)/[com.iamhessam.jsonplaceholder.ui.screen.splash.models](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__index)/[SplashIntent](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-intent__index)

# SplashIntent

[androidJvm]\
sealed class [SplashIntent](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-intent__index) : [MviIntent](app__com.iamhessam.jsonplaceholder.mvi__-mvi-intent__index)&lt;[SplashResult](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-result__index), [SplashProcessorType](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-processor-type__index), [SplashProcessor](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-processor__index), [SplashAction](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-action__index)&gt;

## Types

| Name | Summary |
|---|---|
| [ReadingTheme](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-intent__-reading-theme__index) | [androidJvm]<br>object [ReadingTheme](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-intent__-reading-theme__index) : [SplashIntent](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-intent__index) |
| [UpdateTheme](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-intent__-update-theme__index) | [androidJvm]<br>data class [UpdateTheme](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-intent__-update-theme__index)(val activeColor: [ActiveColor](app__com.iamhessam.jsonplaceholder.utils.settings.theme__-active-color__index)) : [SplashIntent](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-intent__index) |

## Functions

| Name | Summary |
|---|---|
| [equals](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-intent__equals) | [androidJvm]<br>open operator override fun [equals](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-intent__equals)(other: [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [hashCode](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-intent__hash-code) | [androidJvm]<br>open override fun [hashCode](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-intent__hash-code)(): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [mapToAction](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-intent__map-to-action) | [androidJvm]<br>open override fun [mapToAction](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-intent__map-to-action)(): [SplashAction](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-action__index) |

## Properties

| Name | Summary |
|---|---|
| [uniqueId](app__com.iamhessam.jsonplaceholder.mvi__-mvi-intent__unique-id) | [androidJvm]<br>open val [uniqueId](app__com.iamhessam.jsonplaceholder.mvi__-mvi-intent__unique-id): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |

## Inheritors

| Name |
|---|
| [ReadingTheme](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-intent__-reading-theme__index) |
| [UpdateTheme](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-intent__-update-theme__index) |
