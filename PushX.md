# PushX

Основной класс для взаимодействия приложения и библиотеки. 

Не требует инициализации, она происходит автоматически при запуске приложения. 

Но если в приложении реализован собственный `Configuration.Provider`, для корректной работы библиотеки требуется дополнительные действия. [[Подробнее|Configuration.Provider]]

Методы класса

<table>
<tr><td>
<b>.login</b>
</td></tr>
<tr><td>

  ```kotlin
        fun login(
            subscriberId: String,
            subscriberIdType: SubscriberIdType
        )
  ```
</td></tr>
<tr><td>

Метод автоматической регистрации получателей в сервисе edna. Должен быть вызван после авторизации пользователя в приложении
</td></tr>
<tr><td>

Параметры:
- `subscriberId` – идентификатор получателя
- `subscriberIdType` – тип идентификатора получателя, задаётся перечислением `com.edna.android.push_x.auth.SubscriberIdType`
</td></tr>
</table>
<table>
<tr><td>
<b>.logout</b>
</td></tr>
<tr><td>

```kotlin
        fun logout()
```
</td></tr>
<tr><td>

Метод отмены автоматической регистрации получателя в сервисе edna. Должен быть вызван при деавторизации пользователя в приложении
</td></tr>
</table>
<table>
<tr><td>
<b>.addEventHandler</b>
</td></tr>
<tr><td>

```kotlin
        fun addEventHandler(
        eventHandler: PushXEventHandler
        )
```
</td></tr>
<tr><td>

Метод для передачи собственного `eventHandler`, позволяющего использовать дополнительные возможности предоставляемые библиотекой
</td></tr>
<tr><td>

Параметры:
- `eventHandler` – объект класса-наследника [[PushXEventHandler]]
</td></tr>
</table>