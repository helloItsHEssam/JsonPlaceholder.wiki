//[app](index)/[com.iamhessam.jsonplaceholder.data.local.db.room.dao](app__com.iamhessam.jsonplaceholder.data.local.db.room.dao__index)/[IDao](app__com.iamhessam.jsonplaceholder.data.local.db.room.dao__-i-dao__index)

# IDao

[androidJvm]\
interface [IDao](app__com.iamhessam.jsonplaceholder.data.local.db.room.dao__-i-dao__index)&lt;[T](app__com.iamhessam.jsonplaceholder.data.local.db.room.dao__-i-dao__index) : [IEntity](app__com.iamhessam.jsonplaceholder.data.local.db.room.entity__-i-entity__index)&gt;

## Functions

| Name | Summary |
|---|---|
| [delete](app__com.iamhessam.jsonplaceholder.data.local.db.room.dao__-i-dao__delete) | [androidJvm]<br>abstract suspend fun [delete](app__com.iamhessam.jsonplaceholder.data.local.db.room.dao__-i-dao__delete)(entity: [T](app__com.iamhessam.jsonplaceholder.data.local.db.room.dao__-i-dao__index))<br>abstract suspend fun [delete](app__com.iamhessam.jsonplaceholder.data.local.db.room.dao__-i-dao__delete)(entities: [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[T](app__com.iamhessam.jsonplaceholder.data.local.db.room.dao__-i-dao__index)&gt;) |
| [save](app__com.iamhessam.jsonplaceholder.data.local.db.room.dao__-i-dao__save) | [androidJvm]<br>abstract suspend fun [save](app__com.iamhessam.jsonplaceholder.data.local.db.room.dao__-i-dao__save)(entity: [T](app__com.iamhessam.jsonplaceholder.data.local.db.room.dao__-i-dao__index)): [Long](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)<br>abstract suspend fun [save](app__com.iamhessam.jsonplaceholder.data.local.db.room.dao__-i-dao__save)(entities: [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[T](app__com.iamhessam.jsonplaceholder.data.local.db.room.dao__-i-dao__index)&gt;): [LongArray](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long-array/index.html) |
| [update](app__com.iamhessam.jsonplaceholder.data.local.db.room.dao__-i-dao__update) | [androidJvm]<br>abstract suspend fun [update](app__com.iamhessam.jsonplaceholder.data.local.db.room.dao__-i-dao__update)(entity: [T](app__com.iamhessam.jsonplaceholder.data.local.db.room.dao__-i-dao__index))<br>abstract suspend fun [update](app__com.iamhessam.jsonplaceholder.data.local.db.room.dao__-i-dao__update)(entities: [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)&lt;[T](app__com.iamhessam.jsonplaceholder.data.local.db.room.dao__-i-dao__index)&gt;) |

## Inheritors

| Name |
|---|
| [CommentDao](app__com.iamhessam.jsonplaceholder.data.local.db.room.dao__-comment-dao__index) |
