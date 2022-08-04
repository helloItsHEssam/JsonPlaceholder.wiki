//[app](index)/[com.iamhessam.jsonplaceholder.utils.settings.theme](app__com.iamhessam.jsonplaceholder.utils.settings.theme__index)/[UISettingsImpl](app__com.iamhessam.jsonplaceholder.utils.settings.theme__-u-i-settings-impl__index)

# UISettingsImpl

[androidJvm]\
class [UISettingsImpl](app__com.iamhessam.jsonplaceholder.utils.settings.theme__-u-i-settings-impl__index)@Injectconstructor(prefsStore: [PrefsStore](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store__index)) : [UISettings](app__com.iamhessam.jsonplaceholder.utils.settings.theme__-u-i-settings__index)

## Constructors

| | |
|---|---|
| [UISettingsImpl](app__com.iamhessam.jsonplaceholder.utils.settings.theme__-u-i-settings-impl__-u-i-settings-impl) | [androidJvm]<br>@Inject<br>fun [UISettingsImpl](app__com.iamhessam.jsonplaceholder.utils.settings.theme__-u-i-settings-impl__-u-i-settings-impl)(prefsStore: [PrefsStore](app__com.iamhessam.jsonplaceholder.data.local.datastore.preferences__-prefs-store__index)) |

## Types

| Name | Summary |
|---|---|
| [UISettingsDelegate](app__com.iamhessam.jsonplaceholder.utils.settings.theme__-u-i-settings-impl__-u-i-settings-delegate__index) | [androidJvm]<br>inner class [UISettingsDelegate](app__com.iamhessam.jsonplaceholder.utils.settings.theme__-u-i-settings-impl__-u-i-settings-delegate__index) : [ReadWriteProperty](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.properties/-read-write-property/index.html)&lt;[Any](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)?, [ActiveColor](app__com.iamhessam.jsonplaceholder.utils.settings.theme__-active-color__index)&gt; |

## Functions

| Name | Summary |
|---|---|
| [updateTheme](app__com.iamhessam.jsonplaceholder.utils.settings.theme__-u-i-settings-impl__update-theme) | [androidJvm]<br>open override fun [updateTheme](app__com.iamhessam.jsonplaceholder.utils.settings.theme__-u-i-settings-impl__update-theme)(activeColor: [ActiveColor](app__com.iamhessam.jsonplaceholder.utils.settings.theme__-active-color__index)) |

## Properties

| Name | Summary |
|---|---|
| [activeColor](app__com.iamhessam.jsonplaceholder.utils.settings.theme__-u-i-settings-impl__active-color) | [androidJvm]<br>open override val [activeColor](app__com.iamhessam.jsonplaceholder.utils.settings.theme__-u-i-settings-impl__active-color): MutableStateFlow&lt;[ActiveColor](app__com.iamhessam.jsonplaceholder.utils.settings.theme__-active-color__index)&gt; |
| [shape](app__com.iamhessam.jsonplaceholder.utils.settings.theme__-u-i-settings-impl__shape) | [androidJvm]<br>open override val [shape](app__com.iamhessam.jsonplaceholder.utils.settings.theme__-u-i-settings-impl__shape): [Shape](app__com.iamhessam.jsonplaceholder.utils.settings.theme__-shape__index) |
| [typography](app__com.iamhessam.jsonplaceholder.utils.settings.theme__-u-i-settings-impl__typography) | [androidJvm]<br>open override val [typography](app__com.iamhessam.jsonplaceholder.utils.settings.theme__-u-i-settings-impl__typography): [Typography](app__com.iamhessam.jsonplaceholder.utils.settings.theme__-typography__index) |
