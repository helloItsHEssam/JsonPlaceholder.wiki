//[app](index)/[com.iamhessam.jsonplaceholder.di](app__com.iamhessam.jsonplaceholder.di__index)/[RepositoryModule](app__com.iamhessam.jsonplaceholder.di__-repository-module__index)/[RemoteProvideModule](app__com.iamhessam.jsonplaceholder.di__-repository-module__-remote-provide-module__index)

# RemoteProvideModule

[androidJvm]\
@Module(includes = [[RepositoryModule::class](app__com.iamhessam.jsonplaceholder.di__-repository-module__index)])

interface [RemoteProvideModule](app__com.iamhessam.jsonplaceholder.di__-repository-module__-remote-provide-module__index)

## Functions

| Name | Summary |
|---|---|
| [bindRemoteRepository](app__com.iamhessam.jsonplaceholder.di__-repository-module__-remote-provide-module__bind-remote-repository) | [androidJvm]<br>@Binds<br>@Singleton<br>abstract fun [bindRemoteRepository](app__com.iamhessam.jsonplaceholder.di__-repository-module__-remote-provide-module__bind-remote-repository)(remoteRepository: [RemoteRepositoryImpl](app__com.iamhessam.jsonplaceholder.data.remote__-remote-repository-impl__index)): [RemoteRepository](app__com.iamhessam.jsonplaceholder.data.remote__-remote-repository__index) |
