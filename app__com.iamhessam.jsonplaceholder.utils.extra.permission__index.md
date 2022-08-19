//[app](index)/[com.iamhessam.jsonplaceholder.utils.extra.permission](app__com.iamhessam.jsonplaceholder.utils.extra.permission__index)

# Package com.iamhessam.jsonplaceholder.utils.extra.permission

## Types

| Name | Summary |
|---|---|
| [RequestPermissionState](app__com.iamhessam.jsonplaceholder.utils.extra.permission__-request-permission-state__index) | [androidJvm]<br>class [RequestPermissionState](app__com.iamhessam.jsonplaceholder.utils.extra.permission__-request-permission-state__index)(initRequest: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html), val permission: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)) |

## Functions

| Name | Summary |
|---|---|
| [rememberRequestPermissionsState](app__com.iamhessam.jsonplaceholder.utils.extra.permission__remember-request-permissions-state) | [androidJvm]<br>@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)<br>fun [rememberRequestPermissionsState](app__com.iamhessam.jsonplaceholder.utils.extra.permission__remember-request-permissions-state)(initRequest: [Boolean](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html) = true, permissions: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)): [RequestPermissionState](app__com.iamhessam.jsonplaceholder.utils.extra.permission__-request-permission-state__index) |
| [RequestPermission](app__com.iamhessam.jsonplaceholder.utils.extra.permission__-request-permission) | [androidJvm]<br>@[Composable](https://developer.android.com/reference/kotlin/androidx/compose/runtime/Composable.html)<br>fun [RequestPermission](app__com.iamhessam.jsonplaceholder.utils.extra.permission__-request-permission)(context: [Context](https://developer.android.com/reference/kotlin/android/content/Context.html), requestPermission: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), granted: [CallBack](app__com.iamhessam.jsonplaceholder.utils.constant__index#1334924766%2FClasslikes%2F-912451524)? = null, showRational: [CallBack](app__com.iamhessam.jsonplaceholder.utils.constant__index#1334924766%2FClasslikes%2F-912451524)? = null, permanentlyDenied: [CallBack](app__com.iamhessam.jsonplaceholder.utils.constant__index#1334924766%2FClasslikes%2F-912451524)? = null, chooseState: [CallBackData](app__com.iamhessam.jsonplaceholder.utils.constant__index#67128020%2FClasslikes%2F-912451524)&lt;PermissionStatus&gt;? = null) |
