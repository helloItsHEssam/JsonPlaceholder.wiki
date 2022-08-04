//[app](index)/[com.iamhessam.jsonplaceholder.ui.screen.splash.models](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__index)/[SplashAction](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-action__index)

# SplashAction

[androidJvm]\
sealed class [SplashAction](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-action__index) : [MviAction](app__com.iamhessam.jsonplaceholder.mvi__-mvi-action__index)&lt;[SplashResult](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-result__index), [SplashProcessorType](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-processor-type__index), [SplashProcessor](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-processor__index)&gt;

## Types

| Name | Summary |
|---|---|
| [ReadingTheme](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-action__-reading-theme__index) | [androidJvm]<br>object [ReadingTheme](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-action__-reading-theme__index) : [SplashAction](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-action__index) |
| [UpdateTheme](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-action__-update-theme__index) | [androidJvm]<br>data class [UpdateTheme](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-action__-update-theme__index)(val activeColor: [ActiveColor](app__com.iamhessam.jsonplaceholder.utils.settings.theme__-active-color__index)) : [SplashAction](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-action__index) |

## Functions

| Name | Summary |
|---|---|
| [mapToProcessor](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-action__map-to-processor) | [androidJvm]<br>open override fun [mapToProcessor](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-action__map-to-processor)(): [SplashProcessor](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-processor__index) |

## Inheritors

| Name |
|---|
| [ReadingTheme](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-action__-reading-theme__index) |
| [UpdateTheme](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-action__-update-theme__index) |
