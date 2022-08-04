//[app](index)/[com.iamhessam.jsonplaceholder.ui.screen.main.home.models](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__index)/[HomeIntent](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-intent__index)

# HomeIntent

[androidJvm]\
sealed class [HomeIntent](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-intent__index) : [MviIntent](app__com.iamhessam.jsonplaceholder.mvi__-mvi-intent__index)&lt;[HomeResult](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-result__index), [HomeProcessorType](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-processor-type__index), [HomeProcessor](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-processor__index), [HomeAction](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-action__index)&gt;

## Types

| Name | Summary |
|---|---|
| [Cancel](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-intent__-cancel__index) | [androidJvm]<br>object [Cancel](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-intent__-cancel__index) : [HomeIntent](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-intent__index) |
| [Initial](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-intent__-initial__index) | [androidJvm]<br>object [Initial](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-intent__-initial__index) : [HomeIntent](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-intent__index) |
| [LoadComment](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-intent__-load-comment__index) | [androidJvm]<br>data class [LoadComment](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-intent__-load-comment__index)(val commentId: [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)) : [HomeIntent](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-intent__index) |
| [PullToRefresh](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-intent__-pull-to-refresh__index) | [androidJvm]<br>object [PullToRefresh](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-intent__-pull-to-refresh__index) : [HomeIntent](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-intent__index) |

## Functions

| Name | Summary |
|---|---|
| [equals](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-intent__equals) | [androidJvm]<br>open operator override fun [equals](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-intent__equals)(other: [Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) |
| [hashCode](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-intent__hash-code) | [androidJvm]<br>open override fun [hashCode](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-intent__hash-code)(): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [mapToAction](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-intent__map-to-action) | [androidJvm]<br>open override fun [mapToAction](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-intent__map-to-action)(): [HomeAction](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-action__index) |

## Properties

| Name | Summary |
|---|---|
| [uniqueId](app__com.iamhessam.jsonplaceholder.mvi__-mvi-intent__unique-id) | [androidJvm]<br>open val [uniqueId](app__com.iamhessam.jsonplaceholder.mvi__-mvi-intent__unique-id): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |

## Inheritors

| Name |
|---|
| [Initial](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-intent__-initial__index) |
| [PullToRefresh](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-intent__-pull-to-refresh__index) |
| [LoadComment](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-intent__-load-comment__index) |
| [Cancel](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-intent__-cancel__index) |
