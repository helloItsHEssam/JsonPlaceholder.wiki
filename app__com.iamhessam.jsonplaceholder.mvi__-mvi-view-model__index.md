//[app](index)/[com.iamhessam.jsonplaceholder.mvi](app__com.iamhessam.jsonplaceholder.mvi__index)/[MviViewModel](app__com.iamhessam.jsonplaceholder.mvi__-mvi-view-model__index)

# MviViewModel

[androidJvm]\
interface [MviViewModel](app__com.iamhessam.jsonplaceholder.mvi__-mvi-view-model__index)&lt;[R](app__com.iamhessam.jsonplaceholder.mvi__-mvi-view-model__index) : [MviResult](app__com.iamhessam.jsonplaceholder.mvi__-mvi-result__index), [T](app__com.iamhessam.jsonplaceholder.mvi__-mvi-view-model__index) : [MviProcessorType](app__com.iamhessam.jsonplaceholder.mvi__-mvi-processor-type__index), [P](app__com.iamhessam.jsonplaceholder.mvi__-mvi-view-model__index) : [MviProcessor](app__com.iamhessam.jsonplaceholder.mvi__-mvi-processor__index)&lt;[R](app__com.iamhessam.jsonplaceholder.mvi__-mvi-view-model__index), [T](app__com.iamhessam.jsonplaceholder.mvi__-mvi-view-model__index)&gt;, [A](app__com.iamhessam.jsonplaceholder.mvi__-mvi-view-model__index) : [MviAction](app__com.iamhessam.jsonplaceholder.mvi__-mvi-action__index)&lt;[R](app__com.iamhessam.jsonplaceholder.mvi__-mvi-view-model__index), [T](app__com.iamhessam.jsonplaceholder.mvi__-mvi-view-model__index), [P](app__com.iamhessam.jsonplaceholder.mvi__-mvi-view-model__index)&gt;, [I](app__com.iamhessam.jsonplaceholder.mvi__-mvi-view-model__index) : [MviIntent](app__com.iamhessam.jsonplaceholder.mvi__-mvi-intent__index)&lt;[R](app__com.iamhessam.jsonplaceholder.mvi__-mvi-view-model__index), [T](app__com.iamhessam.jsonplaceholder.mvi__-mvi-view-model__index), [P](app__com.iamhessam.jsonplaceholder.mvi__-mvi-view-model__index), [A](app__com.iamhessam.jsonplaceholder.mvi__-mvi-view-model__index)&gt;, [S](app__com.iamhessam.jsonplaceholder.mvi__-mvi-view-model__index) : [MviViewState](app__com.iamhessam.jsonplaceholder.mvi__-mvi-view-state__index)&gt;

## Functions

| Name | Summary |
|---|---|
| [cancelIntent](app__com.iamhessam.jsonplaceholder.mvi__-mvi-view-model__cancel-intent) | [androidJvm]<br>abstract fun [cancelIntent](app__com.iamhessam.jsonplaceholder.mvi__-mvi-view-model__cancel-intent)(intent: [I](app__com.iamhessam.jsonplaceholder.mvi__-mvi-view-model__index)) |
| [processorIntent](app__com.iamhessam.jsonplaceholder.mvi__-mvi-view-model__processor-intent) | [androidJvm]<br>abstract fun [processorIntent](app__com.iamhessam.jsonplaceholder.mvi__-mvi-view-model__processor-intent)(intent: [I](app__com.iamhessam.jsonplaceholder.mvi__-mvi-view-model__index)) |

## Inheritors

| Name |
|---|
| [BaseViewModel](app__com.iamhessam.jsonplaceholder.mvi__-base-view-model__index) |
