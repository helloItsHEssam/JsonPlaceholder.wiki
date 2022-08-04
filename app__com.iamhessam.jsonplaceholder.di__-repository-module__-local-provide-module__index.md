//[app](index)/[com.iamhessam.jsonplaceholder.di](app__com.iamhessam.jsonplaceholder.di__index)/[RepositoryModule](app__com.iamhessam.jsonplaceholder.di__-repository-module__index)/[LocalProvideModule](app__com.iamhessam.jsonplaceholder.di__-repository-module__-local-provide-module__index)

# LocalProvideModule

[androidJvm]\
@Module(includes = [[RepositoryModule::class](app__com.iamhessam.jsonplaceholder.di__-repository-module__index)])

interface [LocalProvideModule](app__com.iamhessam.jsonplaceholder.di__-repository-module__-local-provide-module__index)

## Functions

| Name | Summary |
|---|---|
| [bindLocalRepository](app__com.iamhessam.jsonplaceholder.di__-repository-module__-local-provide-module__bind-local-repository) | [androidJvm]<br>@Binds<br>@Singleton<br>abstract fun [bindLocalRepository](app__com.iamhessam.jsonplaceholder.di__-repository-module__-local-provide-module__bind-local-repository)(localRepository: [LocalRepositoryImpl](app__com.iamhessam.jsonplaceholder.data.local__-local-repository-impl__index)): [LocalRepository](app__com.iamhessam.jsonplaceholder.data.local__-local-repository__index) |
| [bindPrefsStore](app__com.iamhessam.jsonplaceholder.di__-repository-module__-local-provide-module__bind-prefs-store) | [androidJvm]<br>@Binds<br>@Singleton<br>abstract fun [bindPrefsStore](app__com.iamhessam.jsonplaceholder.di__-repository-module__-local-provide-module__bind-prefs-store)(prefsStore: [PrefsStoreImpl](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store-impl__index)): [PrefsStore](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store__index) |
