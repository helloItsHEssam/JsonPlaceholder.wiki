//[app](index)/[com.iamhessam.jsonplaceholder.ui.screen.main.home.models](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__index)/[HomeModel](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-model__index)

# HomeModel

[androidJvm]\
class [HomeModel](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-model__index)@Injectconstructor(repo: [Repository](app__com.iamhessam.jsonplaceholder.data__-repository__index)) : [BaseViewModel](app__com.iamhessam.jsonplaceholder.mvi__-base-view-model__index)&lt;[HomeResult](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-result__index), [HomeProcessorType](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-processor-type__index), [HomeProcessor](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-processor__index), [HomeAction](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-action__index), [HomeIntent](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-intent__index), [HomeViewState](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-view-state__index)&gt;

## Constructors

| | |
|---|---|
| [HomeModel](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-model__-home-model) | [androidJvm]<br>@Inject<br>fun [HomeModel](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-model__-home-model)(repo: [Repository](app__com.iamhessam.jsonplaceholder.data__-repository__index)) |

## Functions

| Name | Summary |
|---|---|
| [addCloseable](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-model__index#264516373%2FFunctions%2F-912451524) | [androidJvm]<br>open fun [addCloseable](app__com.iamhessam.jsonplaceholder.ui.screen.splash.models__-splash-model__index#264516373%2FFunctions%2F-912451524)(@[NonNull](https://developer.android.com/reference/kotlin/androidx/annotation/NonNull.html)p0: [Closeable](https://developer.android.com/reference/kotlin/java/io/Closeable.html)) |
| [cancelIntent](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-model__index#1725428393%2FFunctions%2F-912451524) | [androidJvm]<br>open override fun [cancelIntent](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-model__index#1725428393%2FFunctions%2F-912451524)(intent: [HomeIntent](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-intent__index)) |
| [processorIntent](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-model__index#127442187%2FFunctions%2F-912451524) | [androidJvm]<br>open override fun [processorIntent](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-model__index#127442187%2FFunctions%2F-912451524)(intent: [HomeIntent](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-intent__index)) |
| [states](app__com.iamhessam.jsonplaceholder.mvi__-base-view-model__states) | [androidJvm]<br>fun [states](app__com.iamhessam.jsonplaceholder.mvi__-base-view-model__states)(): Flow&lt;[HomeViewState](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-view-state__index)&gt; |
