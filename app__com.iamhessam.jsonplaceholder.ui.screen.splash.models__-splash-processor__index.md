//[app](index)/[com.iamhessam.jsonplaceholder.ui.screen.splash.models](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__index)/[SplashProcessor](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-processor__index)

# SplashProcessor

[androidJvm]\
class [SplashProcessor](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-processor__index)(var processorType: [SplashProcessorType](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-processor-type__index)) : [MviProcessor](app__com.iamhessam.jsonplaceholder.mvi__-mvi-processor__index)&lt;[SplashResult](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-result__index), [SplashProcessorType](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-processor-type__index)&gt;

## Constructors

| | |
|---|---|
| [SplashProcessor](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-processor__-splash-processor) | [androidJvm]<br>fun [SplashProcessor](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-processor__-splash-processor)(processorType: [SplashProcessorType](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-processor-type__index)) |

## Functions

| Name | Summary |
|---|---|
| [injectRepository](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-processor__inject-repository) | [androidJvm]<br>open override fun [injectRepository](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-processor__inject-repository)(repository: [Repository](app__com.iamhessam.jsonplaceholder.data__-repository__index)) |
| [mapToResult](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-processor__map-to-result) | [androidJvm]<br>open suspend override fun [mapToResult](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-processor__map-to-result)(): Flow&lt;[SplashResult](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-result__index)&gt; |

## Properties

| Name | Summary |
|---|---|
| [processorType](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-processor__processor-type) | [androidJvm]<br>open override var [processorType](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-processor__processor-type): [SplashProcessorType](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-processor-type__index) |
