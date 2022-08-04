//[app](index)/[com.iamhessam.jsonplaceholder.mvi](app__com.iamhessam.jsonplaceholder.mvi__index)/[MviIntent](app__com.iamhessam.jsonplaceholder.mvi__-mvi-intent__index)

# MviIntent

[androidJvm]\
interface [MviIntent](app__com.iamhessam.jsonplaceholder.mvi__-mvi-intent__index)&lt;out [R](app__com.iamhessam.jsonplaceholder.mvi__-mvi-intent__index) : [MviResult](app__com.iamhessam.jsonplaceholder.mvi__-mvi-result__index), [T](app__com.iamhessam.jsonplaceholder.mvi__-mvi-intent__index) : [MviProcessorType](app__com.iamhessam.jsonplaceholder.mvi__-mvi-processor-type__index), out [P](app__com.iamhessam.jsonplaceholder.mvi__-mvi-intent__index) : [MviProcessor](app__com.iamhessam.jsonplaceholder.mvi__-mvi-processor__index)&lt;[R](app__com.iamhessam.jsonplaceholder.mvi__-mvi-intent__index), [T](app__com.iamhessam.jsonplaceholder.mvi__-mvi-intent__index)&gt;, out [A](app__com.iamhessam.jsonplaceholder.mvi__-mvi-intent__index) : [MviAction](app__com.iamhessam.jsonplaceholder.mvi__-mvi-action__index)&lt;[R](app__com.iamhessam.jsonplaceholder.mvi__-mvi-intent__index), [T](app__com.iamhessam.jsonplaceholder.mvi__-mvi-intent__index), [P](app__com.iamhessam.jsonplaceholder.mvi__-mvi-intent__index)&gt;&gt;

## Functions

| Name | Summary |
|---|---|
| [hashCode](app__com.iamhessam.jsonplaceholder.mvi__-mvi-intent__hash-code) | [androidJvm]<br>abstract override fun [hashCode](app__com.iamhessam.jsonplaceholder.mvi__-mvi-intent__hash-code)(): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |
| [mapToAction](app__com.iamhessam.jsonplaceholder.mvi__-mvi-intent__map-to-action) | [androidJvm]<br>abstract fun [mapToAction](app__com.iamhessam.jsonplaceholder.mvi__-mvi-intent__map-to-action)(): [A](app__com.iamhessam.jsonplaceholder.mvi__-mvi-intent__index) |

## Properties

| Name | Summary |
|---|---|
| [uniqueId](app__com.iamhessam.jsonplaceholder.mvi__-mvi-intent__unique-id) | [androidJvm]<br>open val [uniqueId](app__com.iamhessam.jsonplaceholder.mvi__-mvi-intent__unique-id): [Int](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html) |

## Inheritors

| Name |
|---|
| [HomeIntent](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-intent__index) |
| [SplashIntent](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-intent__index) |
