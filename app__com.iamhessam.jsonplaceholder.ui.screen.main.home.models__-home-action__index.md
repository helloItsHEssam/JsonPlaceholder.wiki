//[app](index)/[com.iamhessam.jsonplaceholder.ui.screen.main.home.models](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__index)/[HomeAction](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-action__index)

# HomeAction

[androidJvm]\
sealed class [HomeAction](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-action__index) : [MviAction](app__com.iamhessam.jsonplaceholder.mvi__-mvi-action__index)&lt;[HomeResult](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-result__index), [HomeProcessorType](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-processor-type__index), [HomeProcessor](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-processor__index)&gt;

## Types

| Name | Summary |
|---|---|
| [Cancel](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-action__-cancel__index) | [androidJvm]<br>object [Cancel](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-action__-cancel__index) : [HomeAction](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-action__index) |
| [Init](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-action__-init__index) | [androidJvm]<br>object [Init](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-action__-init__index) : [HomeAction](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-action__index) |
| [LoadComment](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-action__-load-comment__index) | [androidJvm]<br>data class [LoadComment](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-action__-load-comment__index)(val commentId: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)) : [HomeAction](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-action__index) |
| [Refresh](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-action__-refresh__index) | [androidJvm]<br>object [Refresh](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-action__-refresh__index) : [HomeAction](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-action__index) |

## Functions

| Name | Summary |
|---|---|
| [mapToProcessor](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-action__map-to-processor) | [androidJvm]<br>open override fun [mapToProcessor](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-action__map-to-processor)(): [HomeProcessor](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-processor__index) |

## Inheritors

| Name |
|---|
| [Refresh](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-action__-refresh__index) |
| [Init](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-action__-init__index) |
| [LoadComment](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-action__-load-comment__index) |
| [Cancel](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-action__-cancel__index) |
