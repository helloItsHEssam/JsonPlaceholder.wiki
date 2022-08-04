//[app](index)/[com.iamhessam.jsonplaceholder.data.local.datastore.preferences](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__index)/[PrefsStore](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store__index)

# PrefsStore

[androidJvm]\
interface [PrefsStore](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store__index)

## Functions

| Name | Summary |
|---|---|
| [clearAllPreference](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store__clear-all-preference) | [androidJvm]<br>abstract suspend fun [clearAllPreference](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store__clear-all-preference)() |
| [getPreference](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store__get-preference) | [androidJvm]<br>abstract suspend fun &lt;[T](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store__get-preference)&gt; [getPreference](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store__get-preference)(key: [Preferences.Key](https://developer.android.com/reference/kotlin/androidx/datastore/preferences/core/Preferences.Key.html)&lt;[T](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store__get-preference)&gt;, defaultValue: [T](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store__get-preference)): Flow&lt;[T](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store__get-preference)&gt; |
| [putPreference](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store__put-preference) | [androidJvm]<br>abstract suspend fun &lt;[T](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store__put-preference)&gt; [putPreference](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store__put-preference)(key: [Preferences.Key](https://developer.android.com/reference/kotlin/androidx/datastore/preferences/core/Preferences.Key.html)&lt;[T](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store__put-preference)&gt;, value: [T](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store__put-preference)) |
| [removePreference](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store__remove-preference) | [androidJvm]<br>abstract suspend fun &lt;[T](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store__remove-preference)&gt; [removePreference](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store__remove-preference)(key: [Preferences.Key](https://developer.android.com/reference/kotlin/androidx/datastore/preferences/core/Preferences.Key.html)&lt;[T](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store__remove-preference)&gt;) |

## Inheritors

| Name |
|---|
| [PrefsStoreImpl](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store-impl__index) |
