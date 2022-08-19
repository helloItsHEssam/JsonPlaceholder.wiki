//[app](index)/[com.iamhessam.jsonplaceholder.di](app__com.iamhessam.jsonplaceholder.di__index)/[AppModule](app__com.iamhessam.jsonplaceholder.di__-app-module__index)

# AppModule

[androidJvm]\
@Module

class [AppModule](app__com.iamhessam.jsonplaceholder.di__-app-module__index)

## Constructors

| | |
|---|---|
| [AppModule](app__com.iamhessam.jsonplaceholder.di__-app-module__-app-module) | [androidJvm]<br>fun [AppModule](app__com.iamhessam.jsonplaceholder.di__-app-module__-app-module)() |

## Functions

| Name | Summary |
|---|---|
| [provideAppDataStore](app__com.iamhessam.jsonplaceholder.di__-app-module__provide-app-data-store) | [androidJvm]<br>@Provides<br>@Singleton<br>fun [provideAppDataStore](app__com.iamhessam.jsonplaceholder.di__-app-module__provide-app-data-store)(appContext: [Context](https://developer.android.com/reference/kotlin/android/content/Context.html)): [DataStore](https://developer.android.com/reference/kotlin/androidx/datastore/core/DataStore.html)&lt;[Preferences](https://developer.android.com/reference/kotlin/androidx/datastore/preferences/core/Preferences.html)&gt; |
| [provideAppDB](app__com.iamhessam.jsonplaceholder.di__-app-module__provide-app-d-b) | [androidJvm]<br>@Singleton<br>@Provides<br>fun [provideAppDB](app__com.iamhessam.jsonplaceholder.di__-app-module__provide-app-d-b)(appContext: [Context](https://developer.android.com/reference/kotlin/android/content/Context.html)): [AppDB](app__com.iamhessam.jsonplaceholder.data.local.db.room__-app-d-b__index) |
| [provideKtorClient](app__com.iamhessam.jsonplaceholder.di__-app-module__provide-ktor-client) | [androidJvm]<br>@Provides<br>@Singleton<br>fun [provideKtorClient](app__com.iamhessam.jsonplaceholder.di__-app-module__provide-ktor-client)(): [KtorClient](app__com.iamhessam.jsonplaceholder.data.remote.http.ktor.engine__-ktor-client__index) |
