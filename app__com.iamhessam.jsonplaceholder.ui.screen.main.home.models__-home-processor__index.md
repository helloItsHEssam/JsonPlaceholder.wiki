//[app](index)/[com.iamhessam.jsonplaceholder.ui.screen.main.home.models](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__index)/[HomeProcessor](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-processor__index)

# HomeProcessor

[androidJvm]\
class [HomeProcessor](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-processor__index)(var processorType: [HomeProcessorType](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-processor-type__index)) : [MviProcessor](app__com.iamhessam.jsonplaceholder.mvi__-mvi-processor__index)&lt;[HomeResult](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-result__index), [HomeProcessorType](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-processor-type__index)&gt;

## Constructors

| | |
|---|---|
| [HomeProcessor](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-processor__-home-processor) | [androidJvm]<br>fun [HomeProcessor](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-processor__-home-processor)(processorType: [HomeProcessorType](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-processor-type__index)) |

## Functions

| Name | Summary |
|---|---|
| [injectRepository](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-processor__inject-repository) | [androidJvm]<br>open override fun [injectRepository](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-processor__inject-repository)(repository: [Repository](app__com.iamhessam.jsonplaceholder.data__-repository__index)) |
| [mapToResult](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-processor__map-to-result) | [androidJvm]<br>open suspend override fun [mapToResult](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-processor__map-to-result)(): Flow&lt;[HomeResult](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-result__index)&gt; |

## Properties

| Name | Summary |
|---|---|
| [processorType](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-processor__processor-type) | [androidJvm]<br>open override var [processorType](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-processor__processor-type): [HomeProcessorType](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-processor-type__index) |
