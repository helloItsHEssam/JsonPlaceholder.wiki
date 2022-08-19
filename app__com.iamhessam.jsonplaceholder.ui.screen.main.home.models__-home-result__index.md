//[app](index)/[com.iamhessam.jsonplaceholder.ui.screen.main.home.models](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__index)/[HomeResult](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-result__index)

# HomeResult

[androidJvm]\
sealed class [HomeResult](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-result__index) : [MviResult](app__com.iamhessam.jsonplaceholder.mvi__-mvi-result__index)

## Types

| Name | Summary |
|---|---|
| [Error](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-result__-error__index) | [androidJvm]<br>data class [Error](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-result__-error__index)(val error: [ArashniaException](app__com.iamhessam.jsonplaceholder.utils.exception__-arashnia-exception__index)) : [HomeResult](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-result__index) |
| [Loading](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-result__-loading__index) | [androidJvm]<br>object [Loading](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-result__-loading__index) : [HomeResult](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-result__index) |
| [Success](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-result__-success__index) | [androidJvm]<br>data class [Success](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-result__-success__index)(val response: [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[CommentEntity](app__com.iamhessam.jsonplaceholder.data.local.db.room.entity__-comment-entity__index)&gt;) : [HomeResult](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-result__index) |

## Inheritors

| Name |
|---|
| [Loading](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-result__-loading__index) |
| [Error](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-result__-error__index) |
| [Success](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-result__-success__index) |
