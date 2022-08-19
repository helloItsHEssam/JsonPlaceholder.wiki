//[app](index)/[com.iamhessam.jsonplaceholder.di](app__com.iamhessam.jsonplaceholder.di__index)/[RepositoryModule](app__com.iamhessam.jsonplaceholder.di__-repository-module__index)

# RepositoryModule

[androidJvm]\
@Module

abstract class [RepositoryModule](app__com.iamhessam.jsonplaceholder.di__-repository-module__index)

## Constructors

| | |
|---|---|
| [RepositoryModule](app__com.iamhessam.jsonplaceholder.di__-repository-module__-repository-module) | [androidJvm]<br>fun [RepositoryModule](app__com.iamhessam.jsonplaceholder.di__-repository-module__-repository-module)() |

## Types

| Name | Summary |
|---|---|
| [LocalProvideModule](app__com.iamhessam.jsonplaceholder.di__-repository-module__-local-provide-module__index) | [androidJvm]<br>@Module(includes = [[RepositoryModule::class](app__com.iamhessam.jsonplaceholder.di__-repository-module__index)])<br>interface [LocalProvideModule](app__com.iamhessam.jsonplaceholder.di__-repository-module__-local-provide-module__index) |
| [RemoteProvideModule](app__com.iamhessam.jsonplaceholder.di__-repository-module__-remote-provide-module__index) | [androidJvm]<br>@Module(includes = [[RepositoryModule::class](app__com.iamhessam.jsonplaceholder.di__-repository-module__index)])<br>interface [RemoteProvideModule](app__com.iamhessam.jsonplaceholder.di__-repository-module__-remote-provide-module__index) |

## Functions

| Name | Summary |
|---|---|
| [bindRepository](app__com.iamhessam.jsonplaceholder.di__-repository-module__bind-repository) | [androidJvm]<br>@Binds<br>@Singleton<br>abstract fun [bindRepository](app__com.iamhessam.jsonplaceholder.di__-repository-module__bind-repository)(repositoryImpl: [RepositoryImpl](app__com.iamhessam.jsonplaceholder.data__-repository-impl__index)): [Repository](app__com.iamhessam.jsonplaceholder.data__-repository__index) |
