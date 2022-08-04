//[app](index)/[com.iamhessam.jsonplaceholder.utils.extra](app__com.iamhessam.jsonplaceholder.utils.extra__index)/[Mapper](app__com.iamhessam.jsonplaceholder.utils.extra__-mapper__index)

# Mapper

[androidJvm]\
interface [Mapper](app__com.iamhessam.jsonplaceholder.utils.extra__-mapper__index)&lt;[E](app__com.iamhessam.jsonplaceholder.utils.extra__-mapper__index), [D](app__com.iamhessam.jsonplaceholder.utils.extra__-mapper__index)&gt;

## Functions

| Name | Summary |
|---|---|
| [mapDomainListToEntityList](app__com.iamhessam.jsonplaceholder.utils.extra__-mapper__map-domain-list-to-entity-list) | [androidJvm]<br>open fun [mapDomainListToEntityList](app__com.iamhessam.jsonplaceholder.utils.extra__-mapper__map-domain-list-to-entity-list)(inputs: [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[D](app__com.iamhessam.jsonplaceholder.utils.extra__-mapper__index)&gt;): [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[E](app__com.iamhessam.jsonplaceholder.utils.extra__-mapper__index)&gt; |
| [mapDomainToEntity](app__com.iamhessam.jsonplaceholder.utils.extra__-mapper__map-domain-to-entity) | [androidJvm]<br>abstract fun [mapDomainToEntity](app__com.iamhessam.jsonplaceholder.utils.extra__-mapper__map-domain-to-entity)(input: [D](app__com.iamhessam.jsonplaceholder.utils.extra__-mapper__index)): [E](app__com.iamhessam.jsonplaceholder.utils.extra__-mapper__index) |
| [mapEntityListToDomainList](app__com.iamhessam.jsonplaceholder.utils.extra__-mapper__map-entity-list-to-domain-list) | [androidJvm]<br>open fun [mapEntityListToDomainList](app__com.iamhessam.jsonplaceholder.utils.extra__-mapper__map-entity-list-to-domain-list)(inputs: [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[E](app__com.iamhessam.jsonplaceholder.utils.extra__-mapper__index)&gt;): [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[D](app__com.iamhessam.jsonplaceholder.utils.extra__-mapper__index)&gt; |
| [mapEntityToDomain](app__com.iamhessam.jsonplaceholder.utils.extra__-mapper__map-entity-to-domain) | [androidJvm]<br>abstract fun [mapEntityToDomain](app__com.iamhessam.jsonplaceholder.utils.extra__-mapper__map-entity-to-domain)(input: [E](app__com.iamhessam.jsonplaceholder.utils.extra__-mapper__index)): [D](app__com.iamhessam.jsonplaceholder.utils.extra__-mapper__index) |
