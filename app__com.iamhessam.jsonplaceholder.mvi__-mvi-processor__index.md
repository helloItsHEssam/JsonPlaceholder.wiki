//[app](index)/[com.iamhessam.jsonplaceholder.mvi](app__com.iamhessam.jsonplaceholder.mvi__index)/[MviProcessor](app__com.iamhessam.jsonplaceholder.mvi__-mvi-processor__index)

# MviProcessor

[androidJvm]\
interface [MviProcessor](app__com.iamhessam.jsonplaceholder.mvi__-mvi-processor__index)&lt;out [R](app__com.iamhessam.jsonplaceholder.mvi__-mvi-processor__index) : [MviResult](app__com.iamhessam.jsonplaceholder.mvi__-mvi-result__index), [T](app__com.iamhessam.jsonplaceholder.mvi__-mvi-processor__index) : [MviProcessorType](app__com.iamhessam.jsonplaceholder.mvi__-mvi-processor-type__index)&gt;

## Functions

| Name | Summary |
|---|---|
| [injectRepository](app__com.iamhessam.jsonplaceholder.mvi__-mvi-processor__inject-repository) | [androidJvm]<br>abstract fun [injectRepository](app__com.iamhessam.jsonplaceholder.mvi__-mvi-processor__inject-repository)(repository: [Repository](app__com.iamhessam.jsonplaceholder.data__-repository__index)) |
| [mapToResult](app__com.iamhessam.jsonplaceholder.mvi__-mvi-processor__map-to-result) | [androidJvm]<br>abstract suspend fun [mapToResult](app__com.iamhessam.jsonplaceholder.mvi__-mvi-processor__map-to-result)(): Flow&lt;[R](app__com.iamhessam.jsonplaceholder.mvi__-mvi-processor__index)&gt; |

## Properties

| Name | Summary |
|---|---|
| [processorType](app__com.iamhessam.jsonplaceholder.mvi__-mvi-processor__processor-type) | [androidJvm]<br>abstract var [processorType](app__com.iamhessam.jsonplaceholder.mvi__-mvi-processor__processor-type): [T](app__com.iamhessam.jsonplaceholder.mvi__-mvi-processor__index) |

## Inheritors

| Name |
|---|
| [HomeProcessor](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-processor__index) |
| [SplashProcessor](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-processor__index) |
