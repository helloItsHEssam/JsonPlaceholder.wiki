//[app](index)/[com.iamhessam.jsonplaceholder.ui.screen.main.home.models](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__index)/[HomeResult](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-result__index)

# HomeResult

[androidJvm]\
sealed class [HomeResult](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-result__index) : [MviResult](app__com.iamhessam.jsonplaceholder.mvi__-mvi-result__index)

## Types

| Name | Summary |
|---|---|
| [Error](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-result__-error__index) | [androidJvm]<br>data class [Error](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-result__-error__index)(val message: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)) : [HomeResult](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-result__index) |
| [Loading](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-result__-loading__index) | [androidJvm]<br>object [Loading](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-result__-loading__index) : [HomeResult](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-result__index) |
| [Success](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-result__-success__index) | [androidJvm]<br>data class [Success](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-result__-success__index)(val response: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)) : [HomeResult](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-result__index) |

## Inheritors

| Name |
|---|
| [Loading](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-result__-loading__index) |
| [Error](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-result__-error__index) |
| [Success](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-result__-success__index) |
