//[app](index)/[com.iamhessam.jsonplaceholder.utils.extra.mapper](app__com.iamhessam.jsonplaceholder.utils.extra.mapper__index)/[CommentMapper](app__com.iamhessam.jsonplaceholder.utils.extra.mapper__-comment-mapper__index)

# CommentMapper

[androidJvm]\
class [CommentMapper](app__com.iamhessam.jsonplaceholder.utils.extra.mapper__-comment-mapper__index) : [Mapper](app__com.iamhessam.jsonplaceholder.utils.extra.mapper__-mapper__index)&lt;[CommentEntity](app__com.iamhessam.jsonplaceholder.data.local.db.room.entity__-comment-entity__index), [CommentDTO](app__com.iamhessam.jsonplaceholder.data.remote.http.ktor.dto__-comment-d-t-o__index)&gt;

## Constructors

| | |
|---|---|
| [CommentMapper](app__com.iamhessam.jsonplaceholder.utils.extra.mapper__-comment-mapper__-comment-mapper) | [androidJvm]<br>fun [CommentMapper](app__com.iamhessam.jsonplaceholder.utils.extra.mapper__-comment-mapper__-comment-mapper)() |

## Functions

| Name | Summary |
|---|---|
| [mapDtoListToEntityList](app__com.iamhessam.jsonplaceholder.utils.extra.mapper__-comment-mapper__index#-588467962%2FFunctions%2F-912451524) | [androidJvm]<br>open fun [mapDtoListToEntityList](app__com.iamhessam.jsonplaceholder.utils.extra.mapper__-comment-mapper__index#-588467962%2FFunctions%2F-912451524)(inputs: [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[CommentDTO](app__com.iamhessam.jsonplaceholder.data.remote.http.ktor.dto__-comment-d-t-o__index)&gt;): [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[CommentEntity](app__com.iamhessam.jsonplaceholder.data.local.db.room.entity__-comment-entity__index)&gt; |
| [mapDtoToEntity](app__com.iamhessam.jsonplaceholder.utils.extra.mapper__-comment-mapper__map-dto-to-entity) | [androidJvm]<br>open override fun [mapDtoToEntity](app__com.iamhessam.jsonplaceholder.utils.extra.mapper__-comment-mapper__map-dto-to-entity)(input: [CommentDTO](app__com.iamhessam.jsonplaceholder.data.remote.http.ktor.dto__-comment-d-t-o__index)): [CommentEntity](app__com.iamhessam.jsonplaceholder.data.local.db.room.entity__-comment-entity__index) |
| [mapEntityListToDtoList](app__com.iamhessam.jsonplaceholder.utils.extra.mapper__-comment-mapper__index#-182613750%2FFunctions%2F-912451524) | [androidJvm]<br>open fun [mapEntityListToDtoList](app__com.iamhessam.jsonplaceholder.utils.extra.mapper__-comment-mapper__index#-182613750%2FFunctions%2F-912451524)(inputs: [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[CommentEntity](app__com.iamhessam.jsonplaceholder.data.local.db.room.entity__-comment-entity__index)&gt;): [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[CommentDTO](app__com.iamhessam.jsonplaceholder.data.remote.http.ktor.dto__-comment-d-t-o__index)&gt; |
| [mapEntityToDto](app__com.iamhessam.jsonplaceholder.utils.extra.mapper__-comment-mapper__map-entity-to-dto) | [androidJvm]<br>open override fun [mapEntityToDto](app__com.iamhessam.jsonplaceholder.utils.extra.mapper__-comment-mapper__map-entity-to-dto)(input: [CommentEntity](app__com.iamhessam.jsonplaceholder.data.local.db.room.entity__-comment-entity__index)): [CommentDTO](app__com.iamhessam.jsonplaceholder.data.remote.http.ktor.dto__-comment-d-t-o__index) |
