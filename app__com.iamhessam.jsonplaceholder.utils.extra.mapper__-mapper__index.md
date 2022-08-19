//[app](index)/[com.iamhessam.jsonplaceholder.utils.extra.mapper](app__com.iamhessam.jsonplaceholder.utils.extra.mapper__index)/[Mapper](app__com.iamhessam.jsonplaceholder.utils.extra.mapper__-mapper__index)

# Mapper

[androidJvm]\
interface [Mapper](app__com.iamhessam.jsonplaceholder.utils.extra.mapper__-mapper__index)&lt;[E](app__com.iamhessam.jsonplaceholder.utils.extra.mapper__-mapper__index), [D](app__com.iamhessam.jsonplaceholder.utils.extra.mapper__-mapper__index)&gt;

## Functions

| Name | Summary |
|---|---|
| [mapDtoListToEntityList](app__com.iamhessam.jsonplaceholder.utils.extra.mapper__-mapper__map-dto-list-to-entity-list) | [androidJvm]<br>open fun [mapDtoListToEntityList](app__com.iamhessam.jsonplaceholder.utils.extra.mapper__-mapper__map-dto-list-to-entity-list)(inputs: [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[D](app__com.iamhessam.jsonplaceholder.utils.extra.mapper__-mapper__index)&gt;): [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[E](app__com.iamhessam.jsonplaceholder.utils.extra.mapper__-mapper__index)&gt; |
| [mapDtoToEntity](app__com.iamhessam.jsonplaceholder.utils.extra.mapper__-mapper__map-dto-to-entity) | [androidJvm]<br>abstract fun [mapDtoToEntity](app__com.iamhessam.jsonplaceholder.utils.extra.mapper__-mapper__map-dto-to-entity)(input: [D](app__com.iamhessam.jsonplaceholder.utils.extra.mapper__-mapper__index)): [E](app__com.iamhessam.jsonplaceholder.utils.extra.mapper__-mapper__index) |
| [mapEntityListToDtoList](app__com.iamhessam.jsonplaceholder.utils.extra.mapper__-mapper__map-entity-list-to-dto-list) | [androidJvm]<br>open fun [mapEntityListToDtoList](app__com.iamhessam.jsonplaceholder.utils.extra.mapper__-mapper__map-entity-list-to-dto-list)(inputs: [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[E](app__com.iamhessam.jsonplaceholder.utils.extra.mapper__-mapper__index)&gt;): [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[D](app__com.iamhessam.jsonplaceholder.utils.extra.mapper__-mapper__index)&gt; |
| [mapEntityToDto](app__com.iamhessam.jsonplaceholder.utils.extra.mapper__-mapper__map-entity-to-dto) | [androidJvm]<br>abstract fun [mapEntityToDto](app__com.iamhessam.jsonplaceholder.utils.extra.mapper__-mapper__map-entity-to-dto)(input: [E](app__com.iamhessam.jsonplaceholder.utils.extra.mapper__-mapper__index)): [D](app__com.iamhessam.jsonplaceholder.utils.extra.mapper__-mapper__index) |

## Inheritors

| Name |
|---|
| [CommentMapper](app__com.iamhessam.jsonplaceholder.utils.extra.mapper__-comment-mapper__index) |
