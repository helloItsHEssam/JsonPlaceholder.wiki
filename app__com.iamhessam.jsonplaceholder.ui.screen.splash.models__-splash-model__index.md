//[app](index)/[com.iamhessam.jsonplaceholder.ui.screen.splash.models](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__index)/[SplashModel](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-model__index)

# SplashModel

[androidJvm]\
class [SplashModel](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-model__index)@Injectconstructor(repo: [Repository](app__com.iamhessam.jsonplaceholder.data__-repository__index)) : [BaseViewModel](app__com.iamhessam.jsonplaceholder.mvi__-base-view-model__index)&lt;[SplashResult](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-result__index), [SplashProcessorType](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-processor-type__index), [SplashProcessor](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-processor__index), [SplashAction](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-action__index), [SplashIntent](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-intent__index), [SplashViewState](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-view-state__index)&gt;

## Constructors

| | |
|---|---|
| [SplashModel](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-model__-splash-model) | [androidJvm]<br>@Inject<br>fun [SplashModel](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-model__-splash-model)(repo: [Repository](app__com.iamhessam.jsonplaceholder.data__-repository__index)) |

## Functions

| Name | Summary |
|---|---|
| [addCloseable](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-model__index#264516373%2FFunctions%2F-912451524) | [androidJvm]<br>open fun [addCloseable](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-model__index#264516373%2FFunctions%2F-912451524)(@[NonNull](https://developer.android.com/reference/kotlin/androidx/annotation/NonNull.html)p0: [Closeable](https://developer.android.com/reference/kotlin/java/io/Closeable.html)) |
| [cancelIntent](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-model__index#-1276255692%2FFunctions%2F-912451524) | [androidJvm]<br>open override fun [cancelIntent](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-model__index#-1276255692%2FFunctions%2F-912451524)(intent: [SplashIntent](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-intent__index)) |
| [processorIntent](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-model__index#-1189256302%2FFunctions%2F-912451524) | [androidJvm]<br>open override fun [processorIntent](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-model__index#-1189256302%2FFunctions%2F-912451524)(intent: [SplashIntent](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-intent__index)) |
| [states](app__com.iamhessam.jsonplaceholder.mvi__-base-view-model__states) | [androidJvm]<br>fun [states](app__com.iamhessam.jsonplaceholder.mvi__-base-view-model__states)(): Flow&lt;[SplashViewState](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-view-state__index)&gt; |
