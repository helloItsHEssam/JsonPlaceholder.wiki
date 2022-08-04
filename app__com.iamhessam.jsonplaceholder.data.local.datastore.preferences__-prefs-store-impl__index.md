//[app](index)/[com.iamhessam.jsonplaceholder.data.local.datastore.preferences](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__index)/[PrefsStoreImpl](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store-impl__index)

# PrefsStoreImpl

[androidJvm]\
class [PrefsStoreImpl](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store-impl__index)@Injectconstructor(dataStore: [DataStore](https://developer.android.com/reference/kotlin/androidx/datastore/core/DataStore.html)&lt;[Preferences](https://developer.android.com/reference/kotlin/androidx/datastore/preferences/core/Preferences.html)&gt;) : [PrefsStore](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store__index)

## Constructors

| | |
|---|---|
| [PrefsStoreImpl](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store-impl__-prefs-store-impl) | [androidJvm]<br>@Inject<br>fun [PrefsStoreImpl](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store-impl__-prefs-store-impl)(dataStore: [DataStore](https://developer.android.com/reference/kotlin/androidx/datastore/core/DataStore.html)&lt;[Preferences](https://developer.android.com/reference/kotlin/androidx/datastore/preferences/core/Preferences.html)&gt;) |

## Functions

| Name | Summary |
|---|---|
| [clearAllPreference](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store-impl__clear-all-preference) | [androidJvm]<br>open suspend override fun [clearAllPreference](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store-impl__clear-all-preference)() |
| [getPreference](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store-impl__get-preference) | [androidJvm]<br>open suspend override fun &lt;[T](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store-impl__get-preference)&gt; [getPreference](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store-impl__get-preference)(key: [Preferences.Key](https://developer.android.com/reference/kotlin/androidx/datastore/preferences/core/Preferences.Key.html)&lt;[T](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store-impl__get-preference)&gt;, defaultValue: [T](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store-impl__get-preference)): Flow&lt;[T](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store-impl__get-preference)&gt; |
| [putPreference](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store-impl__put-preference) | [androidJvm]<br>open suspend override fun &lt;[T](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store-impl__put-preference)&gt; [putPreference](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store-impl__put-preference)(key: [Preferences.Key](https://developer.android.com/reference/kotlin/androidx/datastore/preferences/core/Preferences.Key.html)&lt;[T](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store-impl__put-preference)&gt;, value: [T](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store-impl__put-preference)) |
| [removePreference](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store-impl__remove-preference) | [androidJvm]<br>open suspend override fun &lt;[T](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store-impl__remove-preference)&gt; [removePreference](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store-impl__remove-preference)(key: [Preferences.Key](https://developer.android.com/reference/kotlin/androidx/datastore/preferences/core/Preferences.Key.html)&lt;[T](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store-impl__remove-preference)&gt;) |
