//[app](index)/[com.iamhessam.jsonplaceholder.ui.screen.main.home.models](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__index)/[HomeViewState](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-view-state__index)

# HomeViewState

[androidJvm]\
data class [HomeViewState](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-view-state__index)(val refreshing: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) = true, val data: [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[CommentEntity](app__com.iamhessam.jsonplaceholder.data.local.db.room.entity__-comment-entity__index)&gt;? = null, val error: [ArashniaException](app__com.iamhessam.jsonplaceholder.utils.exception__-arashnia-exception__index)? = null) : [MviViewState](app__com.iamhessam.jsonplaceholder.mvi__-mvi-view-state__index)

## Constructors

| | |
|---|---|
| [HomeViewState](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-view-state__-home-view-state) | [androidJvm]<br>fun [HomeViewState](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-view-state__-home-view-state)(refreshing: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) = true, data: [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[CommentEntity](app__com.iamhessam.jsonplaceholder.data.local.db.room.entity__-comment-entity__index)&gt;? = null, error: [ArashniaException](app__com.iamhessam.jsonplaceholder.utils.exception__-arashnia-exception__index)? = null) |

## Types

| Name | Summary |
|---|---|
| [Companion](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-view-state__-companion__index) | [androidJvm]<br>object [Companion](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-view-state__-companion__index) |

## Properties

| Name | Summary |
|---|---|
| [data](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-view-state__data) | [androidJvm]<br>val [data](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-view-state__data): [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[CommentEntity](app__com.iamhessam.jsonplaceholder.data.local.db.room.entity__-comment-entity__index)&gt;? = null |
| [error](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-view-state__error) | [androidJvm]<br>val [error](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-view-state__error): [ArashniaException](app__com.iamhessam.jsonplaceholder.utils.exception__-arashnia-exception__index)? = null |
| [refreshing](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-view-state__refreshing) | [androidJvm]<br>val [refreshing](app__com.iamhessam.jsonplaceholder.ui.screen.main.home.models__-home-view-state__refreshing): [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) = true |
