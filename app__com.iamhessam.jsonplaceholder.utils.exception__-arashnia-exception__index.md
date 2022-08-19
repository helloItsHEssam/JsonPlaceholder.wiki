//[app](index)/[com.iamhessam.jsonplaceholder.utils.exception](app__com.iamhessam.jsonplaceholder.utils.exception__index)/[ArashniaException](app__com.iamhessam.jsonplaceholder.utils.exception__-arashnia-exception__index)

# ArashniaException

[androidJvm]\
sealed class [ArashniaException](app__com.iamhessam.jsonplaceholder.utils.exception__-arashnia-exception__index) : [Exception](https://developer.android.com/reference/kotlin/java/lang/Exception.html)

## Types

| Name | Summary |
|---|---|
| [AuthException](app__com.iamhessam.jsonplaceholder.utils.exception__-arashnia-exception__-auth-exception__index) | [androidJvm]<br>data class [AuthException](app__com.iamhessam.jsonplaceholder.utils.exception__-arashnia-exception__-auth-exception__index)(val _message: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)) : [ArashniaException](app__com.iamhessam.jsonplaceholder.utils.exception__-arashnia-exception__index) |
| [NotFoundException](app__com.iamhessam.jsonplaceholder.utils.exception__-arashnia-exception__-not-found-exception__index) | [androidJvm]<br>data class [NotFoundException](app__com.iamhessam.jsonplaceholder.utils.exception__-arashnia-exception__-not-found-exception__index)(val _message: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)) : [ArashniaException](app__com.iamhessam.jsonplaceholder.utils.exception__-arashnia-exception__index) |

## Functions

| Name | Summary |
|---|---|
| [addSuppressed](app__com.iamhessam.jsonplaceholder.utils.exception__-arashnia-exception__-not-found-exception__index#282858770%2FFunctions%2F-912451524) | [androidJvm]<br>fun [addSuppressed](app__com.iamhessam.jsonplaceholder.utils.exception__-arashnia-exception__-not-found-exception__index#282858770%2FFunctions%2F-912451524)(p0: [Throwable](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-throwable/index.html)) |
| [fillInStackTrace](app__com.iamhessam.jsonplaceholder.utils.exception__-arashnia-exception__-not-found-exception__index#-1102069925%2FFunctions%2F-912451524) | [androidJvm]<br>open fun [fillInStackTrace](app__com.iamhessam.jsonplaceholder.utils.exception__-arashnia-exception__-not-found-exception__index#-1102069925%2FFunctions%2F-912451524)(): [Throwable](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-throwable/index.html) |
| [getLocalizedMessage](app__com.iamhessam.jsonplaceholder.utils.exception__-arashnia-exception__-not-found-exception__index#1043865560%2FFunctions%2F-912451524) | [androidJvm]<br>open fun [getLocalizedMessage](app__com.iamhessam.jsonplaceholder.utils.exception__-arashnia-exception__-not-found-exception__index#1043865560%2FFunctions%2F-912451524)(): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| [getStackTrace](app__com.iamhessam.jsonplaceholder.utils.exception__-arashnia-exception__-not-found-exception__index#2050903719%2FFunctions%2F-912451524) | [androidJvm]<br>open fun [getStackTrace](app__com.iamhessam.jsonplaceholder.utils.exception__-arashnia-exception__-not-found-exception__index#2050903719%2FFunctions%2F-912451524)(): [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;[StackTraceElement](https://developer.android.com/reference/kotlin/java/lang/StackTraceElement.html)&gt; |
| [getSuppressed](app__com.iamhessam.jsonplaceholder.utils.exception__-arashnia-exception__-not-found-exception__index#672492560%2FFunctions%2F-912451524) | [androidJvm]<br>fun [getSuppressed](app__com.iamhessam.jsonplaceholder.utils.exception__-arashnia-exception__-not-found-exception__index#672492560%2FFunctions%2F-912451524)(): [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;[Throwable](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-throwable/index.html)&gt; |
| [initCause](app__com.iamhessam.jsonplaceholder.utils.exception__-arashnia-exception__-not-found-exception__index#-418225042%2FFunctions%2F-912451524) | [androidJvm]<br>open fun [initCause](app__com.iamhessam.jsonplaceholder.utils.exception__-arashnia-exception__-not-found-exception__index#-418225042%2FFunctions%2F-912451524)(p0: [Throwable](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-throwable/index.html)): [Throwable](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-throwable/index.html) |
| [printStackTrace](app__com.iamhessam.jsonplaceholder.utils.exception__-arashnia-exception__-not-found-exception__index#-1769529168%2FFunctions%2F-912451524) | [androidJvm]<br>open fun [printStackTrace](app__com.iamhessam.jsonplaceholder.utils.exception__-arashnia-exception__-not-found-exception__index#-1769529168%2FFunctions%2F-912451524)()<br>open fun [printStackTrace](app__com.iamhessam.jsonplaceholder.utils.exception__-arashnia-exception__-not-found-exception__index#1841853697%2FFunctions%2F-912451524)(p0: [PrintStream](https://developer.android.com/reference/kotlin/java/io/PrintStream.html))<br>open fun [printStackTrace](app__com.iamhessam.jsonplaceholder.utils.exception__-arashnia-exception__-not-found-exception__index#1175535278%2FFunctions%2F-912451524)(p0: [PrintWriter](https://developer.android.com/reference/kotlin/java/io/PrintWriter.html)) |
| [setStackTrace](app__com.iamhessam.jsonplaceholder.utils.exception__-arashnia-exception__-not-found-exception__index#2135801318%2FFunctions%2F-912451524) | [androidJvm]<br>open fun [setStackTrace](app__com.iamhessam.jsonplaceholder.utils.exception__-arashnia-exception__-not-found-exception__index#2135801318%2FFunctions%2F-912451524)(p0: [Array](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)&lt;[StackTraceElement](https://developer.android.com/reference/kotlin/java/lang/StackTraceElement.html)&gt;) |

## Properties

| Name | Summary |
|---|---|
| [cause](app__com.iamhessam.jsonplaceholder.utils.exception__-arashnia-exception__-not-found-exception__index#-654012527%2FProperties%2F-912451524) | [androidJvm]<br>open val [cause](app__com.iamhessam.jsonplaceholder.utils.exception__-arashnia-exception__-not-found-exception__index#-654012527%2FProperties%2F-912451524): [Throwable](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-throwable/index.html)? |
| [message](app__com.iamhessam.jsonplaceholder.utils.exception__-arashnia-exception__message) | [androidJvm]<br>open override val [message](app__com.iamhessam.jsonplaceholder.utils.exception__-arashnia-exception__message): [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| [showType](app__com.iamhessam.jsonplaceholder.utils.exception__-arashnia-exception__show-type) | [androidJvm]<br>val [showType](app__com.iamhessam.jsonplaceholder.utils.exception__-arashnia-exception__show-type): [ExceptionShowType](app__com.iamhessam.jsonplaceholder.utils.exception__-exception-show-type__index) |

## Inheritors

| Name |
|---|
| [AuthException](app__com.iamhessam.jsonplaceholder.utils.exception__-arashnia-exception__-auth-exception__index) |
| [NotFoundException](app__com.iamhessam.jsonplaceholder.utils.exception__-arashnia-exception__-not-found-exception__index) |
